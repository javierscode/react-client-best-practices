---
title: Use Correct Keys in Lists
impact: MEDIUM
impactDescription: prevents DOM corruption and wasted reconciliation
tags: rendering, key, lists, reconciliation
---

## Use Correct Keys in Lists

Use stable, unique identifiers as `key` props in lists. Incorrect keys cause React to reuse the wrong DOM nodes, leading to visual bugs and wasted work. Keys can also be used to intentionally reset component state.

**Incorrect (index as key with reorderable list):**

```tsx
function TodoList({ todos }: { todos: Todo[] }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        // If items are reordered, filtered, or inserted,
        // React reuses DOM nodes incorrectly
        <li key={index}>
          <input type="checkbox" />
          {todo.text}
        </li>
      ))}
    </ul>
  )
}
```

**Correct (stable unique ID as key):**

```tsx
function TodoList({ todos }: { todos: Todo[] }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          <input type="checkbox" />
          {todo.text}
        </li>
      ))}
    </ul>
  )
}
```

**Key as state reset mechanism:**

```tsx
// Changing key forces React to unmount and remount,
// resetting all internal state
function EditPanel({ itemId }: { itemId: string }) {
  return <ItemEditor key={itemId} itemId={itemId} />
}

function ItemEditor({ itemId }: { itemId: string }) {
  // This state resets when itemId changes because key changes
  const [draft, setDraft] = useState('')
  // ...
}
```

**When index keys are acceptable:**
- Static lists that never reorder, filter, or insert items
- Lists with no component state or uncontrolled inputs
- Pure display lists (no interactive children)

In all other cases, use a stable unique identifier (database ID, UUID, or content-derived key).
