# Views for a tech design

Pick the few that make a decision clear. Use the codebase's own language for types and code.

**In the document**, use Mermaid and code blocks. **On a card**, Mermaid does not render: draw the same flow as inline SVG, and put code, trees and diffs in `<pre>`. A concept too dense for one diagram becomes a figure on the card that asks about it.

## System design

**Sequence or flow diagram**, for control flow, data flow and interactions:

```mermaid
sequenceDiagram
    participant Client
    participant Service
    participant Store
    Client->>Service: request
    Service->>Store: read/write
    Store-->>Service: result
    Service-->>Client: response
```

**Contract signature**, for a boundary between components:

```text
createResource(input: CreateResourceInput) -> Resource
```

**Endpoint or message shape**, in whatever transport the project uses:

```text
PUT /api/resources/:slug
  request:  { destination: string }
  response: { resource: Resource }
```

**Data contract**, when a schema is part of the agreement. Use the project's schema library where that reads better than SQL:

```sql
CREATE TABLE artifact_sync_status (
  artifact_id     UUID PRIMARY KEY REFERENCES artifacts(id),
  content_hash    TEXT NOT NULL,
  cloud_permalink TEXT
);
```

## Program design

Use `diff` only to highlight what is added, changed or removed. When most of it is new, plain `text` is clearer.

**Call-stack tree**, for services, workers, command lines and orchestration. Show the calls that matter, not every frame:

```diff
 entrypoint
   runCommand
+    handleCreateResource
+      ResourceClient.create(input)
-    legacyCreateFlow
```

**Component tree**, for screens: components, their state and their package:

```diff
 <ResourcePage> (apps/example/src/routes/resource.tsx)
   useResourceActions()
+  useOptimisticResourceState()
   <ResourceToolbar>
+    <CreateResourceDialog> (packages/ui)
```

**File-tree diff**, when which file owns what is a decision:

```diff
 src
 └── resource
+    ├── resource-client.ts    # new: wraps the API contract
~    └── resource-route.ts     # changed: wires the create action
```

**Dependency map**, for the seams that matter. Say what each dependency allows:

```text
createResourceWorkflow
  receives resourceStore   -> persists resources
  receives eventPublisher  -> emits resource-created events after commit
  receives clock           -> makes timestamps deterministic
```

**Internal signature**, for a key new function the system design does not show:

```text
resolveTarget(items: Item[], cursor: Cursor) -> ItemId | null
```

**Pseudocode**, for a complex rule, in plain words:

```text
on(artifactSave)
  if artifact.unchanged(oldHash)
    return cached permalink
  else
    objectStore.upload(artifact.content)
    update local cache with new hash and permalink
    return fresh permalink
```

When a document shows Markdown that itself holds a code block, fence the outer block with four backticks.
