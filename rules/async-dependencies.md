---
title: Dependency-Based Parallelization
impact: CRITICAL
impactDescription: 2-10x improvement
tags: async, parallelization, dependencies, promise-chaining
---

## Dependency-Based Parallelization

For operations with partial dependencies, create all promises eagerly and chain dependent ones, then await them all together with `Promise.all()`. This starts each task at the earliest possible moment.

**Incorrect (profile waits for config unnecessarily):**

```typescript
const [user, config] = await Promise.all([
  fetchUser(),
  fetchConfig()
])
const profile = await fetchProfile(user.id)
```

**Correct (config and profile run in parallel via promise chaining):**

```typescript
const userPromise = fetchUser()
const profilePromise = userPromise.then(user => fetchProfile(user.id))

const [user, config, profile] = await Promise.all([
  userPromise,
  fetchConfig(),
  profilePromise
])
```

By creating `profilePromise` immediately (chained from `userPromise`), it starts as soon as `fetchUser` resolves — without waiting for `fetchConfig`. All three results are collected in a single `Promise.all()`.
