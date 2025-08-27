# Architecture Guide

This guide explains the architectural decisions, patterns, and best practices used in the Vite Redux Template.

## Table of Contents
- [Overview](#overview)
- [Core Principles](#core-principles)
- [Redux Architecture](#redux-architecture)
- [File Structure](#file-structure)
- [State Management Patterns](#state-management-patterns)
- [Data Flow](#data-flow)
- [Best Practices](#best-practices)

## Overview

This template implements a modern Redux architecture using Redux Toolkit (RTK), which provides:
- Simplified Redux logic with less boilerplate
- Built-in best practices and good defaults
- Powerful features like RTK Query for data fetching
- Excellent TypeScript support

## Core Principles

### 1. Feature-Based Organization
Code is organized by feature rather than by type, keeping related logic together:
```
features/
├── counter/
│   ├── Counter.tsx           # UI Component
│   ├── Counter.module.css    # Styles
│   ├── counterSlice.ts       # Redux logic
│   ├── counterSlice.test.ts  # Tests
│   └── counterAPI.ts         # API functions
```

### 2. Type Safety First
TypeScript is used throughout with:
- Strict mode enabled
- Type inference wherever possible
- Pre-typed hooks for Redux usage
- No `any` types

### 3. Modern Patterns
- Functional components with hooks
- Immer for immutable updates
- CSS Modules for styling
- RTK Query for server state

## Redux Architecture

### Store Configuration

The store setup (`src/app/store.ts`) uses modern Redux Toolkit patterns:

```typescript
// Automatic reducer combination
const rootReducer = combineSlices(counterSlice, quotesApiSlice)

// Store factory for testing
export const makeStore = (preloadedState?: Partial<RootState>) => {
  const store = configureStore({
    reducer: rootReducer,
    middleware: getDefaultMiddleware => 
      getDefaultMiddleware().concat(quotesApiSlice.middleware),
    preloadedState,
  })
  setupListeners(store.dispatch)
  return store
}
```

**Key Features**:
- `combineSlices` automatically combines reducers
- Middleware setup includes RTK Query
- `setupListeners` enables refetch behaviors
- Factory pattern allows test isolation

### Slice Creation Pattern

The template provides `createAppSlice` (`src/app/createAppSlice.ts:4`) which enhances the standard `createSlice`:

```typescript
export const createAppSlice = buildCreateSlice({
  creators: { asyncThunk: asyncThunkCreator },
})
```

This enables async thunks within the slice definition:

```typescript
export const counterSlice = createAppSlice({
  name: "counter",
  initialState,
  reducers: create => ({
    // Synchronous reducer
    increment: create.reducer(state => {
      state.value += 1
    }),
    
    // Async thunk with lifecycle reducers
    incrementAsync: create.asyncThunk(
      async (amount: number) => {
        const response = await fetchCount(amount)
        return response.data
      },
      {
        pending: state => { state.status = "loading" },
        fulfilled: (state, action) => {
          state.status = "idle"
          state.value += action.payload
        },
        rejected: state => { state.status = "failed" }
      }
    )
  })
})
```

### Type-Safe Hooks

Custom hooks (`src/app/hooks.ts`) provide type safety:

```typescript
export const useAppDispatch = useDispatch.withTypes<AppDispatch>()
export const useAppSelector = useSelector.withTypes<RootState>()
```

Benefits:
- No need to type `useSelector` state parameter
- Dispatch knows about all action types
- Auto-completion in IDEs

## File Structure

### Project Layout
```
src/
├── app/                    # Redux configuration
│   ├── store.ts           # Store setup
│   ├── hooks.ts           # Typed hooks
│   └── createAppSlice.ts  # Slice factory
├── features/              # Feature modules
│   ├── [feature]/         # Feature directory
│   │   ├── [Feature].tsx  # React component
│   │   ├── [feature]Slice.ts # Redux slice
│   │   ├── [feature]API.ts   # API layer
│   │   └── [Feature].module.css # Styles
├── utils/                 # Shared utilities
├── App.tsx               # Root component
├── main.tsx              # Entry point
└── index.css             # Global styles
```

### Naming Conventions
- **Components**: PascalCase (`Counter.tsx`)
- **Slices**: camelCase with "Slice" suffix (`counterSlice.ts`)
- **API slices**: camelCase with "ApiSlice" suffix (`quotesApiSlice.ts`)
- **Styles**: PascalCase with ".module.css" (`Counter.module.css`)
- **Tests**: Same name with ".test" suffix (`counterSlice.test.ts`)

## State Management Patterns

### Local vs Global State

**Local State** (component state):
- UI-only state (form inputs, toggles)
- Temporary state that doesn't need persistence
- State that doesn't need to be shared

```typescript
const [incrementAmount, setIncrementAmount] = useState("2")
```

**Global State** (Redux):
- Shared between multiple components
- Needs to persist across navigation
- Complex state with business logic

```typescript
const count = useAppSelector(selectCount)
```

### Server State with RTK Query

RTK Query manages server state separately from client state:

```typescript
export const quotesApiSlice = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: "https://api.example.com" }),
  tagTypes: ["Quotes"],
  endpoints: build => ({
    getQuotes: build.query<QuotesResponse, number>({
      query: (limit) => `?limit=${limit}`,
      providesTags: ["Quotes"]
    })
  })
})
```

**Benefits**:
- Automatic caching
- Request deduplication  
- Optimistic updates
- Automatic refetching

### Normalized State

For complex relational data, normalize the state:

```typescript
interface NormalizedState {
  entities: {
    users: Record<string, User>
    posts: Record<string, Post>
  }
  ids: {
    users: string[]
    posts: string[]
  }
}
```

## Data Flow

### Unidirectional Data Flow

1. **User Interaction** → Component dispatches action
2. **Action** → Processed by reducer
3. **State Update** → Store notifies subscribers
4. **Re-render** → Components receive new state via selectors

```typescript
// 1. User clicks button
<button onClick={() => dispatch(increment())}>

// 2. Action dispatched
dispatch(increment())

// 3. Reducer updates state
increment: create.reducer(state => {
  state.value += 1
})

// 4. Component re-renders with new state
const count = useAppSelector(selectCount)
```

### Async Data Flow

For async operations, the flow extends:

1. **Dispatch async thunk** → Pending action
2. **Async operation** → API call
3. **Success/Failure** → Fulfilled/Rejected action
4. **State update** → Based on result

```typescript
// Component
dispatch(incrementAsync(5))

// Slice
incrementAsync: create.asyncThunk(
  async (amount: number) => {
    const response = await fetchCount(amount)
    return response.data
  },
  {
    pending: state => { state.status = "loading" },
    fulfilled: (state, action) => {
      state.status = "idle"
      state.value += action.payload
    }
  }
)
```

## Best Practices

### 1. Slice Organization

Keep slices focused and cohesive:
```typescript
// Good: Single responsibility
const authSlice = createAppSlice({
  name: "auth",
  initialState: { user: null, token: null },
  reducers: { /* auth-related only */ }
})

// Avoid: Mixed concerns
const appSlice = createAppSlice({
  name: "app",
  initialState: { user: null, products: [], cart: [] },
  reducers: { /* too many responsibilities */ }
})
```

### 2. Selector Patterns

Define selectors with slices:
```typescript
export const counterSlice = createAppSlice({
  // ...
  selectors: {
    selectCount: counter => counter.value,
    selectStatus: counter => counter.status,
    // Derived state
    selectIsLoading: counter => counter.status === "loading"
  }
})
```

### 3. Action Naming

Use descriptive action names:
```typescript
// Good: Clear intent
"counter/increment"
"auth/loginSuccess"
"todos/toggleCompleted"

// Avoid: Vague names
"counter/update"
"auth/set"
"todos/change"
```

### 4. Testing Strategy

Test Redux logic separately:
```typescript
// Test reducers
test("should handle increment", () => {
  const actual = counterSlice.reducer(initialState, increment())
  expect(actual.value).toEqual(1)
})

// Test async thunks
test("should handle incrementAsync", async () => {
  const action = await incrementAsync(5)(dispatch, getState, undefined)
  expect(fetchCount).toHaveBeenCalledWith(5)
})
```

### 5. Performance Optimization

Use memoized selectors for expensive computations:
```typescript
import { createSelector } from "@reduxjs/toolkit"

const selectTodos = state => state.todos
const selectFilter = state => state.filter

export const selectFilteredTodos = createSelector(
  [selectTodos, selectFilter],
  (todos, filter) => {
    // Expensive filtering only runs when inputs change
    return todos.filter(todo => todo.status === filter)
  }
)
```

### 6. Middleware Usage

Add custom middleware for cross-cutting concerns:
```typescript
const loggerMiddleware: Middleware = store => next => action => {
  console.group(action.type)
  console.info("dispatching", action)
  const result = next(action)
  console.log("next state", store.getState())
  console.groupEnd()
  return result
}
```

## Migration Guide

### From Plain Redux

1. Replace `createStore` with `configureStore`
2. Convert reducers to slices
3. Use Immer syntax for updates
4. Replace thunks with `createAsyncThunk`

### From Context API

1. Identify shared state
2. Create slices for each domain
3. Replace Context Providers with Redux Provider
4. Convert useContext to useAppSelector

### From Other State Libraries

1. Map state structure to slices
2. Convert actions to slice reducers
3. Migrate side effects to thunks or RTK Query
4. Update components to use typed hooks

## Common Patterns

### Optimistic Updates
```typescript
const updateTodo = create.reducer((state, action) => {
  // Optimistically update
  const todo = state.todos[action.payload.id]
  todo.completed = action.payload.completed
  
  // Trigger async validation
  validateTodo(action.payload).catch(() => {
    // Revert on failure
    dispatch(revertTodo(action.payload.id))
  })
})
```

### Request Status Management
```typescript
interface RequestState {
  status: "idle" | "loading" | "succeeded" | "failed"
  error: string | null
}

const handleRequest = {
  pending: state => {
    state.status = "loading"
    state.error = null
  },
  fulfilled: state => {
    state.status = "succeeded"
  },
  rejected: (state, action) => {
    state.status = "failed"
    state.error = action.error.message
  }
}
```

### Entity Adapters
```typescript
import { createEntityAdapter } from "@reduxjs/toolkit"

const todosAdapter = createEntityAdapter<Todo>()

const todosSlice = createAppSlice({
  name: "todos",
  initialState: todosAdapter.getInitialState(),
  reducers: {
    addTodo: todosAdapter.addOne,
    updateTodo: todosAdapter.updateOne,
    removeTodo: todosAdapter.removeOne
  }
})
```

## Troubleshooting

### Common Issues

1. **State not updating**: Ensure you're not mutating state directly outside of Immer
2. **TypeScript errors**: Check that hooks are properly typed
3. **Middleware conflicts**: Order matters - some middleware must run before others
4. **Performance issues**: Use React DevTools Profiler and Redux DevTools

### Debugging Tips

1. Enable Redux DevTools in development
2. Use `console.log` in reducers (they're pure functions)
3. Check action payload shapes
4. Verify selector logic with unit tests
5. Use RTK Query DevTools for API debugging

## Further Reading

- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [Redux Style Guide](https://redux.js.org/style-guide/)
- [Immer Documentation](https://immerjs.github.io/immer/)
- [RTK Query Documentation](https://redux-toolkit.js.org/rtk-query/overview)