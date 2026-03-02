---
title: Split Contexts by Update Frequency
impact: MEDIUM-HIGH
impactDescription: avoids unnecessary re-renders across consumers
tags: rerender, context, splitting, performance
---

## Split Contexts by Update Frequency

Separate React contexts by how frequently their values change. A single context with mixed-frequency values re-renders all consumers on any change, even if a consumer only uses the stable values.

**Incorrect (single context re-renders all consumers):**

```tsx
const AppContext = createContext<{
  user: User
  theme: Theme
  notifications: Notification[]
}>()

function App() {
  const [user] = useState(currentUser)
  const [theme] = useState('light')
  const [notifications, setNotifications] = useState<Notification[]>([])

  // Every new notification re-renders ALL consumers,
  // including those that only read user or theme
  return (
    <AppContext.Provider value={{ user, theme, notifications }}>
      <Sidebar />   {/* only uses theme */}
      <Header />    {/* only uses user */}
      <NotificationBell /> {/* only uses notifications */}
    </AppContext.Provider>
  )
}
```

**Correct (separate contexts by frequency):**

```tsx
const UserContext = createContext<User>()
const ThemeContext = createContext<Theme>()
const NotificationContext = createContext<Notification[]>()

function App() {
  const [user] = useState(currentUser)
  const [theme] = useState('light')
  const [notifications, setNotifications] = useState<Notification[]>([])

  return (
    <UserContext.Provider value={user}>
      <ThemeContext.Provider value={theme}>
        <NotificationContext.Provider value={notifications}>
          <Sidebar />
          <Header />
          <NotificationBell />
        </NotificationContext.Provider>
      </ThemeContext.Provider>
    </UserContext.Provider>
  )
}

// Only re-renders when notifications change
function NotificationBell() {
  const notifications = useContext(NotificationContext)
  return <span>{notifications.length}</span>
}
```

**Rule of thumb:** If two values in a context change at different rates (e.g., user profile vs. real-time notifications), split them into separate contexts. Static or rarely-changing values (theme, locale, user) should never share a context with frequently-updating values.
