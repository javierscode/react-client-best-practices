---
title: Colocate State with Its Consumers
impact: MEDIUM
impactDescription: reduces re-render blast radius
tags: rerender, state, colocation, composition
---

## Colocate State with Its Consumers

Move state as close as possible to where it's used. State held high in the tree re-renders the entire subtree on every update, even when only one leaf component needs it.

**Incorrect (state too high, re-renders entire page):**

```tsx
function Page() {
  const [searchQuery, setSearchQuery] = useState('')

  return (
    <div>
      <Header />  {/* re-renders on every keystroke */}
      <Sidebar /> {/* re-renders on every keystroke */}
      <SearchInput value={searchQuery} onChange={setSearchQuery} />
      <SearchResults query={searchQuery} />
    </div>
  )
}
```

**Correct (state colocated with consumers):**

```tsx
function Page() {
  return (
    <div>
      <Header />
      <Sidebar />
      <SearchSection />
    </div>
  )
}

function SearchSection() {
  const [searchQuery, setSearchQuery] = useState('')

  return (
    <>
      <SearchInput value={searchQuery} onChange={setSearchQuery} />
      <SearchResults query={searchQuery} />
    </>
  )
}
```

Now `Header` and `Sidebar` are unaffected by search state changes. Only `SearchSection` and its children re-render on keystrokes.

**When to lift state:** Only move state up when multiple sibling subtrees genuinely need it. If only a subset of children use the state, extract those children into their own component.
