---
title: Write Effects Resilient to Strict Mode
impact: LOW
impactDescription: prevents bugs from double-mounting
tags: advanced, strict-mode, effects, idempotent
---

## Write Effects Resilient to Strict Mode

React Strict Mode double-invokes effects in development to surface bugs. Effects must be idempotent — running setup and cleanup twice should produce the same result as running them once.

**Incorrect (double-mount breaks state):**

```tsx
function Chat() {
  const [messages, setMessages] = useState<Message[]>([])

  useEffect(() => {
    const ws = new WebSocket('wss://chat.example.com')
    ws.onmessage = (e) => {
      // In Strict Mode, two WebSockets open — messages appear twice
      setMessages(prev => [...prev, JSON.parse(e.data)])
    }
    return () => ws.close()
  }, [])

  return <MessageList messages={messages} />
}
```

The code above looks correct (it has cleanup), but the issue is subtle: between the first cleanup and second setup, the component state persists. With two WebSocket connections during Strict Mode's double-mount, messages can duplicate.

**Correct (idempotent effect):**

```tsx
function Chat() {
  const [messages, setMessages] = useState<Message[]>([])

  useEffect(() => {
    let active = true
    const ws = new WebSocket('wss://chat.example.com')
    ws.onmessage = (e) => {
      if (active) {
        setMessages(prev => [...prev, JSON.parse(e.data)])
      }
    }
    return () => {
      active = false
      ws.close()
    }
  }, [])

  return <MessageList messages={messages} />
}
```

**Common Strict Mode pitfalls and fixes:**

| Pattern | Problem | Fix |
|---------|---------|-----|
| Fetch without guard | Double fetch, possible double state update | Use `active` flag or `AbortController` |
| Global event listener | Double registration | Cleanup removes first, second is clean |
| `document.title =` | No issue (idempotent assignment) | No fix needed |
| Append to array in setup | Doubled entries | Reset in cleanup or guard with flag |

**Key principle:** If `setup → cleanup → setup` produces a different result than a single `setup`, the effect has a bug — not just in Strict Mode, but in production when dependencies change.
