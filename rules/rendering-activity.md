---
title: Use Activity Component for Show/Hide
impact: MEDIUM
impactDescription: preserves state/DOM
tags: rendering, activity, visibility, state-preservation, experimental
---

## Use Activity Component for Show/Hide

Use React's `<Activity>` to preserve state/DOM for expensive components that frequently toggle visibility. Avoids expensive re-renders and state loss.


**Using Activity:**

```tsx
import { Activity } from 'react'

function Dropdown({ isOpen }: Props) {
  return (
    <Activity mode={isOpen ? 'visible' : 'hidden'}>
      <ExpensiveMenu />
    </Activity>
  )
}
```

**Stable fallback (CSS display + state preservation):**

```tsx
function Dropdown({ isOpen }: Props) {
  const [hasOpened, setHasOpened] = useState(false)

  useEffect(() => {
    if (isOpen) setHasOpened(true)
  }, [isOpen])

  if (!hasOpened) return null

  return (
    <div style={{ display: isOpen ? 'block' : 'none' }}>
      <ExpensiveMenu />
    </div>
  )
}
```

The CSS fallback keeps the component mounted (preserving state) but hides it visually. The `hasOpened` guard avoids rendering expensive content until the first time it's needed.

