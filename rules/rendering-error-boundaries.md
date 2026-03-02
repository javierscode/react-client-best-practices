---
title: Isolate Failures with Error Boundaries
impact: MEDIUM-HIGH
impactDescription: prevents cascading crashes
tags: rendering, error-boundary, resilience, fallback
---

## Isolate Failures with Error Boundaries

Use Error Boundaries to prevent a single component failure from crashing the entire application. Wrap independent sections of the UI so failures are contained with a fallback.

**Incorrect (one error crashes the whole app):**

```tsx
function App() {
  return (
    <div>
      <Header />
      <Sidebar />
      <Dashboard />  {/* if this throws, entire app crashes */}
      <Footer />
    </div>
  )
}
```

**Correct (error boundary isolates the failure):**

```tsx
class ErrorBoundary extends React.Component<
  { fallback: React.ReactNode; children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('ErrorBoundary caught:', error, info)
  }

  render() {
    if (this.state.hasError) return this.props.fallback
    return this.props.children
  }
}

function App() {
  return (
    <div>
      <Header />
      <Sidebar />
      <ErrorBoundary fallback={<p>Dashboard failed to load.</p>}>
        <Dashboard />
      </ErrorBoundary>
      <Footer />
    </div>
  )
}
```

**With retry capability:**

```tsx
class ErrorBoundary extends React.Component<
  { fallback: (retry: () => void) => React.ReactNode; children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true }
  }

  retry = () => this.setState({ hasError: false })

  render() {
    if (this.state.hasError) return this.props.fallback(this.retry)
    return this.props.children
  }
}

// Usage
<ErrorBoundary fallback={(retry) => (
  <div>
    <p>Something went wrong.</p>
    <button onClick={retry}>Try again</button>
  </div>
)}>
  <Dashboard />
</ErrorBoundary>
```

**Placement guidelines:**
- Wrap each independent page section (sidebar, main content, widgets)
- Wrap route-level components in SPAs
- Wrap components that depend on external data or third-party libraries
- Do NOT wrap every single component — that adds unnecessary overhead
