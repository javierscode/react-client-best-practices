---
title: Prefer Uncontrolled Inputs When Possible
impact: LOW-MEDIUM
impactDescription: eliminates per-keystroke re-renders
tags: rendering, forms, uncontrolled, performance
---

## Prefer Uncontrolled Inputs When Possible

Use uncontrolled inputs with `useRef` or `FormData` when you don't need real-time validation or live UI updates based on input values. This avoids re-rendering the component on every keystroke.

**Incorrect (controlled input re-renders on every keystroke):**

```tsx
function ContactForm() {
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')
  const [message, setMessage] = useState('')

  // Component re-renders 3 times per character typed
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault()
    submitForm({ name, email, message })
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <textarea value={message} onChange={e => setMessage(e.target.value)} />
      <button type="submit">Send</button>
    </form>
  )
}
```

**Correct (uncontrolled — zero re-renders until submit):**

```tsx
function ContactForm() {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault()
    const formData = new FormData(e.currentTarget)
    submitForm({
      name: formData.get('name') as string,
      email: formData.get('email') as string,
      message: formData.get('message') as string,
    })
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" />
      <input name="email" type="email" />
      <textarea name="message" />
      <button type="submit">Send</button>
    </form>
  )
}
```

**When to use controlled inputs:**
- Real-time validation (e.g., password strength meter)
- Input masking or formatting (e.g., phone number)
- Dependent fields (e.g., state dropdown updates based on country)
- Character count display

**When to use uncontrolled inputs:**
- Simple forms submitted on button click
- Search forms that submit on Enter
- Forms where no live UI depends on input values
