---
title: Defer Expensive Re-renders with useDeferredValue
impact: HIGH
impactDescription: keeps UI responsive during heavy updates
tags: rerender, useDeferredValue, performance, concurrent
---

## Defer Expensive Re-renders with useDeferredValue

Use `useDeferredValue` to defer rendering of expensive components (large lists, charts) while keeping inputs responsive. The deferred value lags behind during updates, allowing urgent updates to render first.

**Incorrect (blocks typing while filtering large list):**

```tsx
function SearchResults({ query }: { query: string }) {
  const results = filterLargeDataset(query); // expensive

  return (
    <ul>
      {results.map((item) => (
        <ResultItem key={item.id} item={item} />
      ))}
    </ul>
  );
}

function App() {
  const [query, setQuery] = useState("");

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <SearchResults query={query} />
    </>
  );
}
```

**Correct (input stays responsive, list updates with delay):**

```tsx
import { useDeferredValue, memo } from "react";

const SearchResults = memo(function SearchResults({
  query,
}: {
  query: string;
}) {
  const results = filterLargeDataset(query);

  return (
    <ul>
      {results.map((item) => (
        <ResultItem key={item.id} item={item} />
      ))}
    </ul>
  );
});

function App() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <SearchResults query={deferredQuery} />
    </>
  );
}
```

**Show loading indicator during deferred update:**

```tsx
function App() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <div style={{ opacity: isStale ? 0.5 : 1 }}>
        <SearchResults query={deferredQuery} />
      </div>
    </>
  );
}
```

Note: Wrap the child component in `memo` to benefit from deferred updates. Without memoization, the component re-renders immediately anyway.
