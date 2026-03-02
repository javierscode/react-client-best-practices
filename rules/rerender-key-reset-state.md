---
title: Reset Component State with Key Prop
impact: MEDIUM-HIGH
impactDescription: prevents stale state and avoids complex effect chains
tags: rerender, key, state-reset, props
---

## Reset Component State with Key Prop

Use the `key` prop to reset all internal state of a component when a prop changes. This avoids complex `useEffect` chains to sync state with props and prevents stale state bugs.

**Incorrect (manual state reset with useEffect):**

```tsx
function ProfileEditor({ userId }: { userId: string }) {
  const [name, setName] = useState("");
  const [bio, setBio] = useState("");

  // Complex: must reset every piece of state manually
  useEffect(() => {
    setName("");
    setBio("");
    // Easy to forget fields as component grows
  }, [userId]);

  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <textarea value={bio} onChange={(e) => setBio(e.target.value)} />
    </form>
  );
}

function App() {
  const [userId, setUserId] = useState("1");
  return <ProfileEditor userId={userId} />;
}
```

**Correct (key prop resets all state automatically):**

```tsx
function ProfileEditor() {
  const [name, setName] = useState("");
  const [bio, setBio] = useState("");

  // No effect needed - state resets when key changes
  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <textarea value={bio} onChange={(e) => setBio(e.target.value)} />
    </form>
  );
}

function App() {
  const [userId, setUserId] = useState("1");
  // Key change unmounts old instance, mounts fresh one
  return <ProfileEditor key={userId} />;
}
```

**When to use this pattern:**

- Resetting form state when editing a different entity
- Clearing local state when navigating between list items
- Restarting animations or timers for a new context

**When NOT to use:**

- When you need to preserve some state across changes (use controlled state or refs)
- In performance-critical paths where remounting is expensive (prefer targeted state reset)
