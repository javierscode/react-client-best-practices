---
title: Always Clean Up Subscriptions and Timers
impact: MEDIUM
impactDescription: prevents memory leaks in SPAs
tags: client, cleanup, useEffect, memory-leak, subscriptions
---

## Always Clean Up Subscriptions and Timers

Every `useEffect` that creates a subscription, timer, or event listener must return a cleanup function. In SPAs, components mount and unmount frequently — uncleaned resources accumulate and cause memory leaks.

**Incorrect (no cleanup, leaks on every mount/unmount cycle):**

```tsx
function LivePrice({ symbol }: { symbol: string }) {
  const [price, setPrice] = useState(0)

  useEffect(() => {
    const ws = new WebSocket(`wss://api.example.com/prices/${symbol}`)
    ws.onmessage = (e) => setPrice(JSON.parse(e.data).price)
    // No cleanup — WebSocket stays open after unmount
  }, [symbol])

  useEffect(() => {
    const id = setInterval(() => {
      console.log('heartbeat')
    }, 5000)
    // No cleanup — interval keeps running after unmount
  }, [])

  return <span>{price}</span>
}
```

**Correct (cleanup closes resources):**

```tsx
function LivePrice({ symbol }: { symbol: string }) {
  const [price, setPrice] = useState(0)

  useEffect(() => {
    const ws = new WebSocket(`wss://api.example.com/prices/${symbol}`)
    ws.onmessage = (e) => setPrice(JSON.parse(e.data).price)

    return () => ws.close()
  }, [symbol])

  useEffect(() => {
    const id = setInterval(() => {
      console.log('heartbeat')
    }, 5000)

    return () => clearInterval(id)
  }, [])

  return <span>{price}</span>
}
```

**Common resources that need cleanup:**
- `addEventListener` → `removeEventListener`
- `setInterval` / `setTimeout` → `clearInterval` / `clearTimeout`
- `WebSocket` → `.close()`
- `IntersectionObserver` / `MutationObserver` / `ResizeObserver` → `.disconnect()`
- `AbortController` → `.abort()`
- Custom subscriptions → unsubscribe function
