# Whistleblowing Platform — API Architecture & Authorization Guide

## Executive summary

Build a **modular backend API behind a reverse proxy**. The proxy handles TLS, routing, rate limiting, and network protections; the backend authenticates callers, authorizes each action, applies business rules, retrieves data, and returns appropriately filtered responses.

For staff access, use **CASL (`@casl/ability`)** to express role- and attribute-based permissions (**RBAC + ABAC**), supplemented by explicit tenant isolation and case-specific policies. For anonymous whistleblowers, use a **separate, narrowly scoped report-access mechanism**, not ordinary staff roles.

**Recommended initial design:** build a CASL ability once per authenticated staff request from trusted, current authorization context. Do not trust abilities, roles, or permissions supplied by the frontend. Optimize only after measuring bottlenecks.zå

## 1. System architecture

```text
Web client / API client
        |
        v
Reverse proxy (Nginx / Caddy / Traefik)
  - HTTPS/TLS termination
  - routing, request-size limits, rate limits
  - optional WAF / upstream security controls
        |
        v
Private backend API (modular monolith)
  - authentication / session validation
  - organization and membership resolution
  - CASL ability creation
  - resource authorization and domain policies
  - validation, business logic, audit, serialization
        |
        +----> PostgreSQL (tenant-scoped queries; optional RLS)
        |
        +----> Private encrypted object storage
```

Only the gateway should be internet-facing. The API and data stores should use private network access. A gateway can perform token pre-validation, but it does **not** replace backend resource-level authorization.

### Responsibility matrix

| Component | Responsibility |
|---|---|
| Reverse proxy | TLS, routing, rate limiting, request size limits, edge protections |
| Authentication middleware | Validate session/token, identify caller |
| Tenant/membership resolver | Verify active membership and selected organization |
| CASL ability factory | Create permission rules for the trusted caller/context |
| Domain authorization policy | Check assignments, restrictions, conflicts, and other contextual constraints |
| Service/repository | Validate operations, scope database queries, perform business logic |
| Response serializer | Return only permitted fields and safe errors |
| Database/storage | Enforce integrity, encryption and additional isolation safeguards |

## 2. Authentication vs. authorization

- **Authentication:** Who is making the request? Validate a server-side session or access token; require MFA for staff where appropriate.
- **Authorization:** What may this caller do to **this particular resource**? Check the organization, permission, assignment, restrictions, and permitted fields.
- **Data processing:** Fetch only authorized records, validate changes, apply domain rules, and serialize a minimal response.

A valid login is never sufficient evidence that a user may view a case. An organization administrator or platform administrator should **not automatically** have access to confidential case content.

## 3. Authorization model: RBAC + ABAC + case policies

**RBAC:** permissions by role, such as investigator, compliance manager, organization administrator, and platform administrator.

**ABAC:** conditions such as matching `organizationId`, assignment, case status, or restricted classification.

**Domain policy:** extra checks that may require database lookups or workflow logic, such as conflict of interest, explicit clearance for a sensitive case, or attachment-specific access.

Apply **default deny**. Use explicit permission names, for example:

```typescript
type Action =
  | 'create' | 'read' | 'update' | 'delete'
  | 'assign' | 'close' | 'export' | 'manage';

type Resource = 'Case' | 'User' | 'Organization' | 'Attachment' | 'all';
```

Avoid `can('manage', 'all')` for staff or platform administrators. It is too broad for confidential investigations.

### Example role policy (illustrative, not universal)

| Role | Default scope |
|---|---|
| Platform administrator | Platform operations, not report contents |
| Organization administrator | Organization user administration, not automatic case reading |
| Compliance manager | Explicitly authorized oversight/assignment operations |
| Investigator | Cases explicitly assigned to them |
| Anonymous reporter | Only the report conversation authorized by their access secret |

## 4. Per-request lifecycle

For a staff request such as `GET /api/v1/cases/123`:

1. Client sends the request with a secure session cookie or access token.
2. Reverse proxy applies edge controls and forwards the request to the private API.
3. Authentication middleware validates the credential and resolves the user identity.
4. Backend resolves **active** organization membership and role from trusted data.
5. Backend constructs a CASL ability **once for this request**.
6. Controller/service retrieves the case with a tenant-scoped query and evaluates the ability against the **actual case object**.
7. Domain policy verifies assignment, restrictions, and any additional controls.
8. Backend performs the action, records appropriate audit events, and returns only authorized fields.

Repeat on subsequent requests. **CASL `build()` is typically cheap**: database lookups for membership or policy context are often the bigger cost. Do not cache full user abilities until needed; cache stable role definitions carefully and design prompt invalidation for access changes.

The frontend may use a CASL ability to hide or disable controls, but **the server is the authority**. Never accept a frontend-provided role or ability as proof of access.

## 5. CASL TypeScript example

These examples use the **CASL v6-style API**. Pin and verify the package version before use.

```bash
npm install @casl/ability@^6
```

```typescript
import {
  AbilityBuilder,
  createMongoAbility,
  subject,
  type MongoAbility
} from '@casl/ability';

type Action = 'read' | 'update' | 'assign' | 'manage';
type Resource = 'Case' | 'User' | 'all';
type AppAbility = MongoAbility<[Action, Resource]>;

type StaffUser = {
  id: string;
  organizationId: string;
  role: 'investigator' | 'organization_admin';
};

function defineAbilityFor(user: StaffUser): AppAbility {
  const { can, build } = new AbilityBuilder<AppAbility>(createMongoAbility);

  if (user.role === 'investigator') {
    can('read', 'Case', {
      organizationId: user.organizationId,
      assignedInvestigatorId: user.id
    });
    can('update', 'Case', {
      organizationId: user.organizationId,
      assignedInvestigatorId: user.id
    });
  }

  if (user.role === 'organization_admin') {
    can('manage', 'User', { organizationId: user.organizationId });
  }

  return build();
}

const user: StaffUser = {
  id: 'u-1', organizationId: 'org-A', role: 'investigator'
};
const ability = defineAbilityFor(user);
const caseRecord = {
  id: 'case-123', organizationId: 'org-A', assignedInvestigatorId: 'u-1'
};

const allowed = ability.can('read', subject('Case', caseRecord)); // true
```

**Important:** `ability.can('read', 'Case')` is a subject-type check, not proof of access to a specific case. Use `subject('Case', caseRecord)` for object-level checks. This simple `assignedInvestigatorId` model is illustrative; a real system may have a many-to-many `case_assignments` table, in which case verify assignment through a policy/query rather than assuming a single field.

### Backend integration sketch

```typescript
// Authentication has already set req.user.
// resolveActiveMembership must verify membership for the trusted tenant context.
async function authorizationMiddleware(req, res, next) {
  try {
    const membership = await resolveActiveMembership(
      req.user.id,
      req.organizationId
    );
    if (!membership) return res.sendStatus(403);

    req.ability = defineAbilityFor({
      id: req.user.id,
      organizationId: membership.organizationId,
      role: membership.role
    });
    next();
  } catch (error) {
    next(error);
  }
}

// Controller/service pseudocode:
const caseRecord = await caseRepository.findWithinOrganization(
  req.params.id, req.organizationId
);
if (!caseRecord) return res.sendStatus(404);
if (!req.ability.can('read', subject('Case', caseRecord))) {
  return res.sendStatus(404); // deliberate existence-hiding policy
}
await caseAccessPolicy.assertCanRead(req.user, caseRecord);
return res.json(await caseService.getAuthorizedView(req.user, caseRecord));
```

`resolveActiveMembership`, `caseRepository`, `caseAccessPolicy`, and `caseService` are application-defined components, not CASL APIs. In production, validate inputs, handle errors centrally, and ensure the service itself cannot bypass authorization when called from another entry point.

## 6. Field-level permissions and safe responses

CASL supports field-specific checks such as:

```typescript
ability.can('update', subject('Case', caseRecord), 'status');
```

But **CASL does not automatically sanitize your request body or JSON response**. Validate allowed input fields, reject unauthorized changes (especially `organizationId`, reporter identity, and ownership), and explicitly serialize output fields appropriate to the caller. Do not pass arbitrary request bodies to ORM update operations.

## 7. Data access and tenant isolation

Prefer scoped queries rather than loading all cases and filtering afterward:

```typescript
const cases = await prisma.case.findMany({
  where: {
    organizationId: user.organizationId,
    assignedInvestigators: { some: { userId: user.id } },
    restricted: false
  }
});
```

This query reflects **one specific policy** (assigned investigator, non-restricted cases), not a general conversion of all CASL abilities. Use a compatible CASL database integration when appropriate, or maintain explicitly tested filters. PostgreSQL Row-Level Security can add defense in depth but requires careful tenant-context handling and testing.

### Suggested core tables

```text
users(id, email, status)
organizations(id, name)
organization_memberships(user_id, organization_id, role_id, status)
roles(id, organization_id, name)
permissions(id, action, resource)
role_permissions(role_id, permission_id)
cases(id, organization_id, status, restricted, ...)
case_assignments(case_id, user_id, organization_id)
case_access_restrictions(case_id, user_id, restriction_type)
audit_events(id, organization_id, actor_id, action, resource_id, ...)
```

Use trusted code to translate database-backed role permissions into CASL rules. Avoid allowing tenant admins to submit arbitrary CASL JSON conditions without strict validation and review.

## 8. Anonymous whistleblower access

Anonymous reporters should **not** require a normal staff account. On submission, issue a cryptographically strong, unguessable report access secret (or equivalent recovery credential). Validate it on the backend and create a narrowly scoped report session for follow-up actions. Do not put access secrets in URLs, analytics, or logs; protect stored verifiers and limit attempts.

Example endpoints:

```text
POST /api/v1/public/reports
POST /api/v1/public/report-access
GET  /api/v1/public/reports/me
POST /api/v1/public/reports/me/messages
```

Protect anonymous endpoints with abuse controls while minimizing IP retention, tracking, and identity-linking telemetry. Staff and reporter authorization must remain separate.

## 9. Security checklist

- [ ] Private backend/database/storage behind a TLS-terminating reverse proxy
- [ ] Secure staff sessions, MFA, logout/revocation, and CSRF protection for cookie-based state-changing requests
- [ ] Active tenant membership verified for each protected request
- [ ] Default-deny RBAC + ABAC and explicit case assignment policies
- [ ] Cross-tenant access denied at service/query level; consider PostgreSQL RLS
- [ ] Sensitive cases require explicit clearance and conflict-of-interest checks
- [ ] Request fields and response fields both authorized
- [ ] Attachment download permissions, private storage, malware scanning, and metadata controls
- [ ] Audit access and changes without recording secrets or unnecessary sensitive content
- [ ] Rate limits on login, receipt verification, submissions, and uploads
- [ ] Fast revocation after role/assignment changes; avoid stale permission caches
- [ ] Tests for cross-tenant access, revoked membership, unassigned cases, restricted cases, and field tampering

## 10. Recommended implementation order

1. Define user, organization, membership, case, and assignment data models.
2. Implement authentication and trusted organization resolution.
3. Define explicit actions/resources and fixed role permissions in code.
4. Build a per-request CASL ability factory.
5. Enforce case-specific policies in services and tenant-scoped queries.
6. Implement separate anonymous report access.
7. Add field-level checks, safe serialization, audit, and security tests.
8. Measure performance; cache only stable permission data if necessary.
9. Add configurable organization roles only when product requirements justify the complexity.

## Final recommendation

**Reverse proxy → authentication → active membership → per-request CASL ability → case-specific policy → scoped data access → safe response.**

Keep the design as a modular monolith initially. CASL is a useful authorization rules engine, but it does **not** replace authentication, tenant isolation, case-level policies, database controls, or safe data serialization.

## References

- CASL documentation: https://casl.js.org/
- CASL package: https://www.npmjs.com/package/@casl/ability
