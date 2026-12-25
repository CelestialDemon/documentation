# Authorization Models Supported by CASL.js (v7)

CASL is a flexible authorization library primarily based on **Attribute-Based Access Control (ABAC)**. Its permission rules can also express claims-based, action/resource-based, role-based, and relationship-based authorization. ACL and policy-based approaches can be implemented using CASL, although they are not standalone built-in modes.

## Quick comparison

| Model | Core idea | Example | CASL support |
|---|---|---|---|
| **Claims-based** | Assign individual capabilities | User can `publish` | Native |
| **Action/Resource-based** | Grant actions on resource types | Can `read` `Article` | Native |
| **RBAC** (Role-Based Access Control) | Grant permissions through roles | Admin can delete users | Role-to-rule mapping |
| **ABAC** (Attribute-Based Access Control) | Evaluate attributes and conditions | Edit articles authored by the user | Core conditional-rule model |
| **ReBAC** (Relationship-Based Access Control) | Grant access based on relationships | Workspace members can read projects | Expressible using relationship attributes; more complex relations need integration logic |
| **ACL** (Access Control Lists) | Assign specific users permissions on individual resources | Alice can edit document 123 | Implementable with resource-specific rules and app-managed permission data |
| **PBAC** (Policy-Based Access Control) | Authorize based on declarative policies | Block deleting locked documents | Rule engine supports policy-like rules; no full centralized policy-management system |

## 1. Claims-based authorization

Individual permissions represent capabilities, without necessarily tying each capability to a resource type.

```javascript
can('publish');
can('export');
can('viewDashboard');
```

- **Good for:** Feature permissions and simple application capabilities.
- **Strength:** Simple to implement.
- **Limitation:** Not ideal for record-specific or contextual access.

## 2. Action/Resource-based authorization

Permissions define which actions are permitted on particular resource types.

```javascript
can('read', 'Article');
can('update', 'Project');
cannot('delete', 'User');
```

- **Good for:** CRUD applications and API operations.
- **Strength:** Clear mapping from operations to resources.
- **Limitation:** Broad unless combined with conditions.

## 3. RBAC — Role-Based Access Control

Roles determine which permission rules users receive.

```javascript
if (user.role === 'admin') {
  can('manage', 'all');
}
if (user.role === 'editor') {
  can('read', 'Article');
  can('update', 'Article');
}
```

- **Good for:** Admin/editor/viewer workflows and enterprise applications.
- **Strength:** Straightforward to understand and audit.
- **Limitation:** Many special cases can lead to *role explosion*.

CASL provides rule primitives; your application maps roles to the rules.

## 4. ABAC — Attribute-Based Access Control

Access decisions depend on attributes of the user, resource, and available context.

```javascript
can('update', 'Article', { authorId: user.id });
can('read', 'Document', { tenantId: user.tenantId });
```

- **Good for:** Ownership rules, multi-tenant applications, and fine-grained permissions.
- **Strength:** Flexible conditional access; supports field-level permissions.
- **Limitation:** Conditions can become complex to maintain and test.

**ABAC is the primary underlying model of CASL's conditional rules.**

## 5. ReBAC — Relationship-Based Access Control

Access depends on relationships, such as membership in a workspace or project.

```javascript
can('read', 'Project', {
  memberIds: { $in: [user.id] }
});
```

- **Good for:** Collaboration, sharing, teams, and organizations.
- **Strength:** Represents permissions based on membership or relationships.
- **Limitation:** Relationship data must be supplied to checks, and complex relationship graphs may need external querying or a specialized system.

CASL can express relationship-based conditions, but is not itself a full relationship-graph authorization engine.

## 6. ACL — Access Control Lists

An ACL assigns users or groups permissions to specific resource instances.

```javascript
can('update', 'Document', { id: 123 });
```

- **Good for:** Sharing individual files or documents.
- **Caveat:** The application must manage and load the underlying ACL assignments; CASL evaluates the generated rules.

## 7. PBAC — Policy-Based Access Control

Policy-like rules describe access declaratively.

```javascript
can('read', 'Document', { classification: 'public' });
cannot('delete', 'Document', { locked: true });
```

- **Good for:** Context-sensitive rules and centrally defined authorization logic.
- **Caveat:** CASL supplies a rules engine, not a complete policy administration and distribution platform.

## Combining RBAC, ABAC, and ReBAC

CASL lets you mix models in one ability definition:

```javascript
import { AbilityBuilder, createMongoAbility } from '@casl/ability';

function defineAbilityFor(user) {
  const { can, build } = new AbilityBuilder(createMongoAbility);

  // RBAC
  if (user.role === 'admin') {
    can('manage', 'all');
  }

  // ABAC
  if (user.role === 'editor') {
    can('read', 'Article');
    can('update', 'Article', { authorId: user.id });
  }

  // ReBAC
  can('read', 'Project', { memberIds: { $in: [user.id] } });

  return build();
}
```

## Choosing a model

| Scenario | Suggested model(s) |
|---|---|
| Simple application capabilities | Claims-based |
| Basic CRUD controls | Action/Resource-based |
| Admin/editor/viewer roles | RBAC |
| Users can edit only their own items | ABAC |
| Multi-tenant SaaS | RBAC + ABAC |
| Workspace or project memberships | ReBAC + ABAC |
| Individual resource sharing | ACL + ABAC |
| Complex organizational policies | RBAC + ABAC with additional policy-management infrastructure as needed |

## Key takeaway

**RBAC + ABAC is often a practical default:** roles determine broadly *what* users may do, and attributes determine *which specific resources* they may access. Add ReBAC for collaboration or membership relationships.

## References

- [CASL v7 — Introduction](https://casl.js.org/v7/en/guide/intro/)
- [CASL official website](https://casl.js.org/)
- [Claim-based authorization](https://casl.js.org/v7/en/cookbook/claim-authorization/)
- [Roles with static permissions](https://casl.js.org/v7/en/cookbook/roles-with-static-permissions/)
- [Roles with persisted permissions](https://casl.js.org/v7/en/cookbook/roles-with-persisted-permissions/)
- [Conditions in depth](https://casl.js.org/v7/en/guide/conditions-in-depth/)
