---
title: Debounce and Throttle High-Frequency Handlers
impact: MEDIUM
impactDescription: reduces unnecessary work from rapid events
tags: client, debounce, throttle, performance, events
---

## Debounce and Throttle High-Frequency Handlers

Debounce or throttle event handlers that fire rapidly (search input, scroll, resize, mousemove) to reduce unnecessary re-renders, API calls, and DOM computations.

**Incorrect (fires on every keystroke):**

```tsx
function SearchInput() {
  const [query, setQuery] = useState('')

  useEffect(() => {
    fetchResults(query) // fires on every keystroke
  }, [query])

  return <input value={query} onChange={e => setQuery(e.target.value)} />
}
```

**Correct (debounced with useRef + setTimeout):**

```tsx
function SearchInput() {
  const [query, setQuery] = useState('')
  const [debouncedQuery, setDebouncedQuery] = useState('')
  const timerRef = useRef<ReturnType<typeof setTimeout>>()

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value
    setQuery(value)

    clearTimeout(timerRef.current)
    timerRef.current = setTimeout(() => {
      setDebouncedQuery(value)
    }, 300)
  }

  useEffect(() => {
    return () => clearTimeout(timerRef.current)
  }, [])

  useEffect(() => {
    if (debouncedQuery) fetchResults(debouncedQuery)
  }, [debouncedQuery])

  return <input value={query} onChange={handleChange} />
}
```

**Reusable hook pattern:**

```tsx
function useDebouncedValue<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay)
    return () => clearTimeout(timer)
  }, [value, delay])

  return debounced
}

// Usage
function SearchInput() {
  const [query, setQuery] = useState('')
  const debouncedQuery = useDebouncedValue(query, 300)

  useEffect(() => {
    if (debouncedQuery) fetchResults(debouncedQuery)
  }, [debouncedQuery])

  return <input value={query} onChange={e => setQuery(e.target.value)} />
}
```

**When to debounce vs throttle:**
- **Debounce** (delay until idle): search input, form validation, save drafts
- **Throttle** (at most once per interval): scroll handlers, resize handlers, mousemove tracking
