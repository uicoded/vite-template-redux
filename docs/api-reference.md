# API Reference

Complete reference documentation for all Redux utilities, hooks, and helpers provided by the Vite Redux Template.

## Table of Contents
- [Store Configuration](#store-configuration)
- [Hooks](#hooks)
- [Slice Creation](#slice-creation)
- [Type Definitions](#type-definitions)
- [Testing Utilities](#testing-utilities)
- [RTK Query](#rtk-query)

## Store Configuration

### `makeStore(preloadedState?)`
Factory function for creating Redux store instances.

**Location**: `src/app/store.ts:15`

**Parameters**:
- `preloadedState` (optional): `Partial<RootState>` - Initial state for the store

**Returns**: Configured Redux store instance

**Example**:
```typescript
const store = makeStore({
  counter: { value: 10, status: "idle" }
})
```

**Features**:
- Automatically combines reducers using `combineSlices`
- Includes RTK Query middleware
- Configures listeners for `refetchOnFocus` and `refetchOnReconnect`

### `store`
The default store instance for the application.

**Location**: `src/app/store.ts:31`

**Type**: `AppStore`

**Usage**:
```typescript
import { store } from "./app/store"

// In main.tsx
<Provider store={store}>
  <App />
</Provider>
```

## Hooks

### `useAppDispatch()`
Type-safe version of `useDispatch` hook.

**Location**: `src/app/hooks.ts:11`

**Returns**: `AppDispatch` - Typed dispatch function

**Example**:
```typescript
const dispatch = useAppDispatch()
dispatch(increment())
dispatch(incrementAsync(5))
```

### `useAppSelector(selector)`
Type-safe version of `useSelector` hook.

**Location**: `src/app/hooks.ts:12`

**Parameters**:
- `selector`: Function that extracts data from Redux state

**Returns**: Selected state value with proper typing

**Example**:
```typescript
const count = useAppSelector(selectCount)
const status = useAppSelector(state => state.counter.status)
```

## Slice Creation

### `createAppSlice(config)`
Enhanced slice creator with async thunk support.

**Location**: `src/app/createAppSlice.ts:4`

**Parameters**:
```typescript
interface SliceConfig {
  name: string
  initialState: State
  reducers: (create) => {
    // Regular reducers
    actionName: create.reducer((state, action) => void)
    // Async thunks
    asyncAction: create.asyncThunk(
      async (arg) => Result,
      {
        pending?: (state) => void
        fulfilled?: (state, action) => void
        rejected?: (state, action) => void
      }
    )
  }
  selectors?: {
    selectorName: (state) => Value
  }
}
```

**Returns**: Redux Toolkit slice with actions and selectors

**Example**:
```typescript
export const mySlice = createAppSlice({
  name: "myFeature",
  initialState: { value: 0, loading: false },
  reducers: create => ({
    increment: create.reducer(state => {
      state.value += 1
    }),
    fetchData: create.asyncThunk(
      async (id: string) => {
        const response = await api.get(id)
        return response.data
      },
      {
        pending: state => { state.loading = true },
        fulfilled: (state, action) => {
          state.loading = false
          state.value = action.payload
        },
        rejected: state => { state.loading = false }
      }
    )
  }),
  selectors: {
    selectValue: state => state.value,
    selectLoading: state => state.loading
  }
})
```

## Type Definitions

### `RootState`
Type representing the complete Redux state tree.

**Location**: `src/app/store.ts:11`

**Definition**:
```typescript
type RootState = ReturnType<typeof rootReducer>
```

**Usage**:
```typescript
const selectCount = (state: RootState) => state.counter.value
```

### `AppStore`
Type of the Redux store instance.

**Location**: `src/app/store.ts:34`

**Definition**:
```typescript
type AppStore = typeof store
```

### `AppDispatch`
Type of the dispatch function.

**Location**: `src/app/store.ts:36`

**Definition**:
```typescript
type AppDispatch = AppStore["dispatch"]
```

### `AppThunk<ReturnType>`
Type for thunk actions.

**Location**: `src/app/store.ts:37`

**Type Parameters**:
- `ReturnType` (default: `void`) - Return type of the thunk

**Definition**:
```typescript
type AppThunk<ThunkReturnType = void> = ThunkAction<
  ThunkReturnType,
  RootState,
  unknown,
  Action
>
```

**Example**:
```typescript
export const customThunk = (): AppThunk => (dispatch, getState) => {
  const state = getState()
  if (state.counter.value > 0) {
    dispatch(decrement())
  }
}
```

## Testing Utilities

### `renderWithProviders(ui, options?)`
Renders a React component with Redux Provider and testing utilities.

**Location**: `src/utils/test-utils.tsx:44`

**Parameters**:
- `ui`: React element to render
- `options` (optional): Extended render options
  - `preloadedState`: Initial Redux state
  - `store`: Custom store instance
  - Other React Testing Library render options

**Returns**:
```typescript
{
  store: AppStore
  user: UserEvent
  ...queries // All RTL query functions
}
```

**Example**:
```typescript
import { renderWithProviders } from "../../utils/test-utils"

test("counter increments", async () => {
  const { getByRole, user, store } = renderWithProviders(
    <Counter />,
    { preloadedState: { counter: { value: 5, status: "idle" } } }
  )
  
  const button = getByRole("button", { name: /increment/i })
  await user.click(button)
  
  expect(store.getState().counter.value).toBe(6)
})
```

## RTK Query

### `createApi(config)`
Creates an RTK Query API slice.

**Import**:
```typescript
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react"
```

### `fetchBaseQuery(config)`
Standard fetch-based query function.

**Common Configuration**:
```typescript
fetchBaseQuery({
  baseUrl: "https://api.example.com",
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token
    if (token) {
      headers.set("authorization", `Bearer ${token}`)
    }
    return headers
  }
})
```

### Generated Hooks

RTK Query automatically generates React hooks for each endpoint:

**Query Hooks**:
```typescript
const { data, error, isLoading } = useGetResourceQuery(arg)
```

**Mutation Hooks**:
```typescript
const [trigger, result] = useCreateResourceMutation()
```

**Example API Slice**:
```typescript
// src/features/api/apiSlice.ts
export const apiSlice = createApi({
  reducerPath: "api",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Post", "User"],
  endpoints: build => ({
    getPosts: build.query<Post[], void>({
      query: () => "posts",
      providesTags: ["Post"]
    }),
    getPost: build.query<Post, string>({
      query: id => `posts/${id}`,
      providesTags: (_result, _error, id) => [{ type: "Post", id }]
    }),
    createPost: build.mutation<Post, Partial<Post>>({
      query: post => ({
        url: "posts",
        method: "POST",
        body: post
      }),
      invalidatesTags: ["Post"]
    })
  })
})

export const {
  useGetPostsQuery,
  useGetPostQuery,
  useCreatePostMutation
} = apiSlice
```

## Counter Slice API

### Actions
- `increment()` - Increment counter by 1
- `decrement()` - Decrement counter by 1  
- `incrementByAmount(amount: number)` - Add specific amount
- `incrementAsync(amount: number)` - Async increment with delay
- `incrementIfOdd(amount: number)` - Conditional increment

**Location**: `src/features/counter/counterSlice.ts:73`

### Selectors
- `selectCount(state: RootState)` - Get current counter value
- `selectStatus(state: RootState)` - Get loading status

**Location**: `src/features/counter/counterSlice.ts:77`

## Quotes API Slice

### Endpoints
- `getQuotes(limit: number)` - Fetch quotes from API

**Location**: `src/features/quotes/quotesApiSlice.ts:27`

### Generated Hooks
- `useGetQuotesQuery(limit)` - React hook for fetching quotes

**Location**: `src/features/quotes/quotesApiSlice.ts:38`

## Advanced Patterns

### Custom Middleware
```typescript
const customMiddleware: Middleware = store => next => action => {
  console.log("Dispatching:", action)
  const result = next(action)
  console.log("Next state:", store.getState())
  return result
}

// Add to store configuration
configureStore({
  middleware: getDefaultMiddleware =>
    getDefaultMiddleware().concat(customMiddleware)
})
```

### Typed Selectors with Reselect
```typescript
import { createSelector } from "@reduxjs/toolkit"

const selectBase = (state: RootState) => state.feature
const selectDerived = createSelector(
  selectBase,
  base => base.value * 2
)
```

### Optimistic Updates with RTK Query
```typescript
updatePost: build.mutation({
  query: ({ id, ...patch }) => ({
    url: `posts/${id}`,
    method: "PATCH",
    body: patch
  }),
  async onQueryStarted({ id, ...patch }, { dispatch, queryFulfilled }) {
    const patchResult = dispatch(
      apiSlice.util.updateQueryData("getPost", id, draft => {
        Object.assign(draft, patch)
      })
    )
    try {
      await queryFulfilled
    } catch {
      patchResult.undo()
    }
  }
})
```

## Best Practices

1. **Use the provided typed hooks** - Always use `useAppDispatch` and `useAppSelector`
2. **Leverage createAppSlice** - It provides async thunk support out of the box
3. **Co-locate selectors** - Define selectors in the slice file
4. **Use RTK Query for server state** - Don't store server data in regular slices
5. **Test with renderWithProviders** - Ensures proper Redux context in tests