---
title: Use Portals for Modals and Tooltips
impact: LOW-MEDIUM
impactDescription: escapes overflow/z-index stacking
tags: rendering, portal, modal, tooltip, z-index
---

## Use Portals for Modals and Tooltips

Use `ReactDOM.createPortal` for UI elements (modals, tooltips, dropdowns) that need to escape their parent's CSS stacking context. Portals render DOM nodes outside the parent hierarchy while preserving the React event bubbling tree.

**Incorrect (modal clipped by parent overflow):**

```tsx
function Card() {
  const [showTooltip, setShowTooltip] = useState(false)

  return (
    <div style={{ overflow: 'hidden', position: 'relative' }}>
      <button onMouseEnter={() => setShowTooltip(true)}>
        Hover me
      </button>
      {showTooltip && (
        // Tooltip gets clipped by overflow: hidden
        <div className="tooltip">Details here</div>
      )}
    </div>
  )
}
```

**Correct (portal escapes stacking context):**

```tsx
import { createPortal } from 'react-dom'

function Card() {
  const [showTooltip, setShowTooltip] = useState(false)

  return (
    <div style={{ overflow: 'hidden', position: 'relative' }}>
      <button onMouseEnter={() => setShowTooltip(true)}>
        Hover me
      </button>
      {showTooltip && createPortal(
        <div className="tooltip">Details here</div>,
        document.body
      )}
    </div>
  )
}
```

**Modal pattern with portal:**

```tsx
function Modal({ isOpen, onClose, children }: ModalProps) {
  if (!isOpen) return null

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.body
  )
}
```

**Key behaviors of portals:**
- DOM node renders outside parent, but React events still bubble up through the React tree
- Context providers above the portal source are still accessible
- Use for: modals, tooltips, dropdown menus, toast notifications, fullscreen overlays
