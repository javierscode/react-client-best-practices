---
title: Offload Heavy Computation to Web Workers
impact: MEDIUM
impactDescription: unblocks main thread for UI
tags: js, web-worker, performance, main-thread
---

## Offload Heavy Computation to Web Workers

Move CPU-intensive operations (large JSON parsing, data transformations, image processing, complex calculations) to Web Workers so they don't block the main thread and cause UI jank.

**Incorrect (blocks main thread, UI freezes):**

```tsx
function DataProcessor({ rawData }: { rawData: string }) {
  const processed = useMemo(() => {
    // Blocks main thread for 500ms+
    const parsed = JSON.parse(rawData)
    return parsed.items
      .filter(item => complexValidation(item))
      .map(item => expensiveTransform(item))
      .sort((a, b) => a.score - b.score)
  }, [rawData])

  return <DataTable data={processed} />
}
```

**Correct (Web Worker keeps UI responsive):**

```typescript
// worker.ts
self.onmessage = (e: MessageEvent<string>) => {
  const parsed = JSON.parse(e.data)
  const result = parsed.items
    .filter(item => complexValidation(item))
    .map(item => expensiveTransform(item))
    .sort((a, b) => a.score - b.score)
  self.postMessage(result)
}
```

```tsx
// useWorker.ts
function useWorkerProcessor(rawData: string) {
  const [result, setResult] = useState<Item[]>([])
  const workerRef = useRef<Worker>()

  useEffect(() => {
    workerRef.current = new Worker(
      new URL('./worker.ts', import.meta.url)
    )
    workerRef.current.onmessage = (e) => setResult(e.data)

    return () => workerRef.current?.terminate()
  }, [])

  useEffect(() => {
    workerRef.current?.postMessage(rawData)
  }, [rawData])

  return result
}

// Component stays responsive
function DataProcessor({ rawData }: { rawData: string }) {
  const processed = useWorkerProcessor(rawData)
  return <DataTable data={processed} />
}
```

**When to use Web Workers:**
- JSON parsing/serialization of large payloads (>100KB)
- Data sorting/filtering of 1000+ items with complex comparisons
- Image/canvas processing
- Crypto operations (hashing, encryption)
- Any computation that takes >50ms (one frame budget at 16ms)

**When NOT to use Web Workers:**
- Simple calculations that complete in <16ms
- Operations that need direct DOM access (Workers cannot access the DOM)
