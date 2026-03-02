---
title: Use Children Prop to Avoid Re-renders
impact: MEDIUM
impactDescription: children skip parent re-renders
tags: rerender, children, composition, performance
---

## Use Children Prop to Avoid Re-renders

Pass components as `children` (or other JSX props) to prevent them from re-rendering when the parent's state changes. Elements passed as props are already created before the parent renders, so React skips re-rendering them.

**Incorrect (children re-render on every scroll):**

```tsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0)

  useEffect(() => {
    const handler = () => setScrollY(window.scrollY)
    window.addEventListener('scroll', handler, { passive: true })
    return () => window.removeEventListener('scroll', handler)
  }, [])

  return (
    <div>
      <ScrollIndicator y={scrollY} />
      <ExpensiveContent />  {/* re-renders on every scroll */}
    </div>
  )
}
```

**Correct (children prop isolates state):**

```tsx
function ScrollTracker({ children }: { children: React.ReactNode }) {
  const [scrollY, setScrollY] = useState(0)

  useEffect(() => {
    const handler = () => setScrollY(window.scrollY)
    window.addEventListener('scroll', handler, { passive: true })
    return () => window.removeEventListener('scroll', handler)
  }, [])

  return (
    <div>
      <ScrollIndicator y={scrollY} />
      {children}  {/* does NOT re-render on scroll */}
    </div>
  )
}

// Usage
function Page() {
  return (
    <ScrollTracker>
      <ExpensiveContent />
    </ScrollTracker>
  )
}
```

`<ExpensiveContent />` is created in `Page` (which doesn't re-render), then passed to `ScrollTracker` as a prop. When `scrollY` changes, React sees the same `children` reference and skips re-rendering it.

**This pattern applies to any JSX prop**, not just `children`:

```tsx
<Layout
  sidebar={<Sidebar />}
  header={<Header />}
>
  <MainContent />
</Layout>
```
