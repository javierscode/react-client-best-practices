---
title: Use requestAnimationFrame for Imperative Animations
impact: LOW
impactDescription: smooth 60fps animations
tags: js, animation, requestAnimationFrame, performance
---

## Use requestAnimationFrame for Imperative Animations

Use `requestAnimationFrame` (rAF) instead of `setTimeout`/`setInterval` for imperative animations. rAF synchronizes with the browser's paint cycle, producing smooth 60fps animations and automatically pausing in background tabs.

**Incorrect (setTimeout causes janky animation):**

```tsx
function AnimatedCounter({ target }: { target: number }) {
  const [count, setCount] = useState(0)

  useEffect(() => {
    let current = 0
    const tick = () => {
      current += 1
      setCount(current)
      if (current < target) {
        // Not synced with paint cycle — may skip frames or overdraw
        setTimeout(tick, 16)
      }
    }
    tick()
  }, [target])

  return <span>{count}</span>
}
```

**Correct (requestAnimationFrame for smooth animation):**

```tsx
function AnimatedCounter({ target }: { target: number }) {
  const [count, setCount] = useState(0)

  useEffect(() => {
    let current = 0
    let rafId: number

    const tick = () => {
      current += 1
      setCount(current)
      if (current < target) {
        rafId = requestAnimationFrame(tick)
      }
    }
    rafId = requestAnimationFrame(tick)

    return () => cancelAnimationFrame(rafId)
  }, [target])

  return <span>{count}</span>
}
```

**Time-based animation (frame-rate independent):**

```tsx
function useAnimatedValue(from: number, to: number, duration: number) {
  const [value, setValue] = useState(from)

  useEffect(() => {
    let rafId: number
    const start = performance.now()

    const tick = (now: number) => {
      const elapsed = now - start
      const progress = Math.min(elapsed / duration, 1)
      setValue(from + (to - from) * progress)

      if (progress < 1) {
        rafId = requestAnimationFrame(tick)
      }
    }
    rafId = requestAnimationFrame(tick)

    return () => cancelAnimationFrame(rafId)
  }, [from, to, duration])

  return value
}
```

**When to use rAF vs CSS animations:**
- **CSS transitions/animations:** preferred for simple property changes (opacity, transform) — GPU-accelerated, no JS needed
- **rAF:** complex multi-step animations, physics-based motion, canvas/WebGL rendering, animations that depend on runtime state
