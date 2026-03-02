---
title: Generate Unique IDs with useId
impact: MEDIUM
impactDescription: ensures accessibility and SSR hydration correctness
tags: rendering, useId, accessibility, a11y, ssr
---

## Generate Unique IDs with useId

Use `useId` to generate unique IDs for accessibility attributes (`aria-describedby`, `htmlFor`, etc.) instead of hardcoding or using counters. It ensures uniqueness across multiple component instances and works correctly with SSR hydration.

**Incorrect (hardcoded ID causes conflicts):**

```tsx
function PasswordField() {
  return (
    <>
      <label htmlFor="password">Password</label>
      <input id="password" type="password" aria-describedby="password-hint" />
      <p id="password-hint">Must be 8+ characters</p>
    </>
  );
}

// Using this twice causes duplicate IDs - accessibility violation
function App() {
  return (
    <>
      <PasswordField />
      <PasswordField />
    </>
  );
}
```

**Correct (useId generates unique IDs):**

```tsx
import { useId } from "react";

function PasswordField() {
  const id = useId();

  return (
    <>
      <label htmlFor={`${id}-password`}>Password</label>
      <input
        id={`${id}-password`}
        type="password"
        aria-describedby={`${id}-hint`}
      />
      <p id={`${id}-hint`}>Must be 8+ characters</p>
    </>
  );
}

// Each instance gets unique IDs
function App() {
  return (
    <>
      <PasswordField /> {/* IDs: :r0:-password, :r0:-hint */}
      <PasswordField /> {/* IDs: :r1:-password, :r1:-hint */}
    </>
  );
}
```

**Multiple related elements:**

```tsx
function FormField({ label, hint }: { label: string; hint?: string }) {
  const id = useId();
  const inputId = `${id}-input`;
  const hintId = `${id}-hint`;

  return (
    <div>
      <label htmlFor={inputId}>{label}</label>
      <input id={inputId} aria-describedby={hint ? hintId : undefined} />
      {hint && <p id={hintId}>{hint}</p>}
    </div>
  );
}
```

**When to use useId:**

- `htmlFor` and `id` pairs on labels and inputs
- `aria-describedby`, `aria-labelledby` relationships
- Any DOM attribute requiring unique identifiers

**When NOT to use:**

- List keys (use data IDs instead)
- CSS selectors or query selectors (use refs)
