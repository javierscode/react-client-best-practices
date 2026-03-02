---
title: Subscribe to External Stores with useSyncExternalStore
impact: MEDIUM-HIGH
impactDescription: ensures consistent reads and correct SSR handling
tags: client, useSyncExternalStore, external-store, subscription
---

## Subscribe to External Stores with useSyncExternalStore

Use `useSyncExternalStore` to subscribe to external data sources (browser APIs, third-party stores) instead of manual `useEffect` subscriptions. It handles edge cases like SSR, tearing, and initial state that manual implementations often miss.

**Incorrect (manual subscription with useEffect):**

```tsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener("online", handleOnline);
    window.addEventListener("offline", handleOffline);
    return () => {
      window.removeEventListener("online", handleOnline);
      window.removeEventListener("offline", handleOffline);
    };
  }, []);

  return isOnline;
}
```

**Correct (useSyncExternalStore handles all edge cases):**

```tsx
import { useSyncExternalStore } from "react";

function subscribe(callback: () => void) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function getSnapshot() {
  return navigator.onLine;
}

function getServerSnapshot() {
  return true; // Assume online during SSR
}

function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

**Common use cases:**

```tsx
// Media query subscription
function useMediaQuery(query: string) {
  const subscribe = useCallback(
    (callback: () => void) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", callback);
      return () => mql.removeEventListener("change", callback);
    },
    [query],
  );

  const getSnapshot = () => window.matchMedia(query).matches;
  const getServerSnapshot = () => false;

  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}

// Third-party store subscription
function useTodoStore() {
  return useSyncExternalStore(
    todoStore.subscribe,
    todoStore.getSnapshot,
    todoStore.getServerSnapshot,
  );
}
```

**Why useSyncExternalStore:**

- Prevents "tearing" (inconsistent reads during concurrent rendering)
- Provides SSR support via `getServerSnapshot`
- Triggers re-render only when snapshot actually changes
- Handles subscription cleanup correctly
