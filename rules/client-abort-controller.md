---
title: Cancel Fetch on Unmount with AbortController
impact: MEDIUM-HIGH
impactDescription: prevents memory leaks and stale updates
tags: client, abort-controller, fetch, cleanup, memory-leak
---

## Cancel Fetch on Unmount with AbortController

Use `AbortController` in `useEffect` to cancel in-flight requests when a component unmounts or dependencies change. This prevents memory leaks and state updates on unmounted components.

**Incorrect (no cancellation, potential memory leak):**

```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null)

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(r => r.json())
      .then(setUser) // may run after unmount
  }, [userId])

  return user ? <Profile user={user} /> : <Loading />
}
```

**Correct (AbortController cancels on cleanup):**

```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null)

  useEffect(() => {
    const controller = new AbortController()

    fetch(`/api/users/${userId}`, { signal: controller.signal })
      .then(r => r.json())
      .then(setUser)
      .catch(err => {
        if (err.name !== 'AbortError') throw err
      })

    return () => controller.abort()
  }, [userId])

  return user ? <Profile user={user} /> : <Loading />
}
```

The cleanup function calls `controller.abort()`, which cancels the fetch and prevents `setUser` from being called after unmount or when `userId` changes. The `AbortError` is caught and ignored since it's expected behavior.

**Also works with:** `XMLHttpRequest`, Web Sockets wrappers, and any API that accepts an `AbortSignal`.
