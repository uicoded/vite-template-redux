# Counter Feature Documentation

The Counter feature demonstrates core Redux Toolkit patterns including synchronous actions, async thunks, selectors, and conditional logic.

## Table of Contents
- [Overview](#overview)
- [Implementation](#implementation)
- [State Structure](#state-structure)
- [Actions](#actions)
- [Async Thunks](#async-thunks)
- [Selectors](#selectors)
- [Component Integration](#component-integration)
- [Testing](#testing)
- [Best Practices](#best-practices)

## Overview

The Counter feature showcases:
- Basic Redux state management
- Synchronous and asynchronous actions
- Loading states for async operations
- Custom thunk logic
- TypeScript integration
- Component testing patterns

**Files**:
- `src/features/counter/Counter.tsx` - React component
- `src/features/counter/counterSlice.ts` - Redux logic
- `src/features/counter/counterAPI.ts` - Mock API
- `src/features/counter/Counter.module.css` - Styles
- `src/features/counter/counterSlice.test.ts` - Tests

## Implementation

### State Structure

The counter slice manages a simple numeric value with loading status:

```typescript
// src/features/counter/counterSlice.ts:6
export type CounterSliceState = {
  value: number
  status: "idle" | "loading" | "failed"
}

const initialState: CounterSliceState = {
  value: 0,
  status: "idle",
}
```

### Slice Definition

Using `createAppSlice` for enhanced functionality:

```typescript
// src/features/counter/counterSlice.ts:17
export const counterSlice = createAppSlice({
  name: "counter",
  initialState,
  reducers: create => ({
    // Synchronous reducers
    increment: create.reducer(state => {
      state.value += 1
    }),
    decrement: create.reducer(state => {
      state.value -= 1
    }),
    incrementByAmount: create.reducer(
      (state, action: PayloadAction<number>) => {
        state.value += action.payload
      }
    ),
    // Async thunk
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
  }),
  selectors: {
    selectCount: counter => counter.value,
    selectStatus: counter => counter.status,
  }
})
```

## Actions

### Synchronous Actions

Simple state updates that happen immediately:

#### `increment()`
Increases counter value by 1.

```typescript
dispatch(increment())
// State: { value: 0 } → { value: 1 }
```

#### `decrement()`
Decreases counter value by 1.

```typescript
dispatch(decrement())
// State: { value: 5 } → { value: 4 }
```

#### `incrementByAmount(amount: number)`
Adds a specific amount to counter.

```typescript
dispatch(incrementByAmount(5))
// State: { value: 3 } → { value: 8 }
```

## Async Thunks

### `incrementAsync(amount: number)`

Demonstrates async operations with loading states:

```typescript
// src/features/counter/counterSlice.ts:44
incrementAsync: create.asyncThunk(
  async (amount: number) => {
    const response = await fetchCount(amount)
    return response.data
  },
  {
    pending: state => {
      state.status = "loading"
    },
    fulfilled: (state, action) => {
      state.status = "idle"
      state.value += action.payload
    },
    rejected: state => {
      state.status = "failed"
    }
  }
)
```

**Lifecycle**:
1. **Pending**: Sets status to "loading"
2. **Fulfilled**: Updates value and resets status
3. **Rejected**: Sets status to "failed"

### Mock API

The feature includes a mock API for demonstration:

```typescript
// src/features/counter/counterAPI.ts
export const fetchCount = (amount = 1) => {
  return new Promise<{ data: number }>((resolve) =>
    setTimeout(() => resolve({ data: amount }), 500)
  )
}
```

## Custom Thunks

### `incrementIfOdd(amount: number)`

Example of conditional logic using hand-written thunk:

```typescript
// src/features/counter/counterSlice.ts:81
export const incrementIfOdd =
  (amount: number): AppThunk =>
  (dispatch, getState) => {
    const currentValue = selectCount(getState())
    
    if (currentValue % 2 === 1 || currentValue % 2 === -1) {
      dispatch(incrementByAmount(amount))
    }
  }
```

This demonstrates:
- Accessing current state
- Conditional dispatching
- Composing actions

## Selectors

Selectors provide efficient state access:

```typescript
// src/features/counter/counterSlice.ts:66
selectors: {
  selectCount: counter => counter.value,
  selectStatus: counter => counter.status,
}
```

**Usage in components**:
```typescript
const count = useAppSelector(selectCount)
const status = useAppSelector(selectStatus)
```

## Component Integration

### Counter Component

The React component (`src/features/counter/Counter.tsx`) demonstrates:

```typescript
export const Counter = (): JSX.Element => {
  const dispatch = useAppDispatch()
  const count = useAppSelector(selectCount)
  const status = useAppSelector(selectStatus)
  const [incrementAmount, setIncrementAmount] = useState("2")

  const incrementValue = Number(incrementAmount) || 0

  return (
    <div>
      <div className={styles.row}>
        <button onClick={() => dispatch(decrement())}>-</button>
        <label className={styles.value}>{count}</label>
        <button onClick={() => dispatch(increment())}>+</button>
      </div>
      
      <div className={styles.row}>
        <input
          value={incrementAmount}
          onChange={e => setIncrementAmount(e.target.value)}
        />
        <button onClick={() => dispatch(incrementByAmount(incrementValue))}>
          Add Amount
        </button>
        <button
          disabled={status !== "idle"}
          onClick={() => dispatch(incrementAsync(incrementValue))}
        >
          Add Async
        </button>
        <button onClick={() => dispatch(incrementIfOdd(incrementValue))}>
          Add If Odd
        </button>
      </div>
    </div>
  )
}
```

### Key Patterns

1. **Type-safe hooks**: Using `useAppDispatch` and `useAppSelector`
2. **Local state**: Input value managed with `useState`
3. **Disabled state**: Async button disabled during loading
4. **Action dispatching**: Different dispatch patterns

## Testing

### Testing the Slice

Unit tests for reducers and selectors:

```typescript
// src/features/counter/counterSlice.test.ts
import { counterSlice, increment, decrement } from "./counterSlice"

describe("counter reducer", () => {
  const initialState = {
    value: 3,
    status: "idle" as const,
  }

  it("should handle increment", () => {
    const actual = counterSlice.reducer(initialState, increment())
    expect(actual.value).toEqual(4)
  })

  it("should handle decrement", () => {
    const actual = counterSlice.reducer(initialState, decrement())
    expect(actual.value).toEqual(2)
  })
})
```

### Testing Components

Using the test utilities:

```typescript
import { renderWithProviders } from "../../utils/test-utils"
import { Counter } from "./Counter"

test("renders counter with initial value", () => {
  const { getByText } = renderWithProviders(<Counter />, {
    preloadedState: {
      counter: { value: 10, status: "idle" }
    }
  })
  
  expect(getByText("10")).toBeInTheDocument()
})

test("increments when button clicked", async () => {
  const { getByRole, user } = renderWithProviders(<Counter />)
  
  const incrementButton = getByRole("button", { name: /increment/i })
  await user.click(incrementButton)
  
  expect(getByText("1")).toBeInTheDocument()
})
```

### Testing Async Thunks

```typescript
test("should handle incrementAsync", async () => {
  const dispatch = vi.fn()
  const getState = () => ({ counter: initialState })
  
  await incrementAsync(5)(dispatch, getState, undefined)
  
  const [pending, fulfilled] = dispatch.mock.calls
  expect(pending[0].type).toBe("counter/incrementAsync/pending")
  expect(fulfilled[0].type).toBe("counter/incrementAsync/fulfilled")
  expect(fulfilled[0].payload).toBe(5)
})
```

## Best Practices

### 1. State Shape

Keep state minimal and normalized:
```typescript
// Good: Simple, flat structure
{ value: 0, status: "idle" }

// Avoid: Nested or redundant data
{ value: 0, status: "idle", history: [...], displayValue: "0" }
```

### 2. Action Granularity

Create specific actions for each operation:
```typescript
// Good: Clear, specific actions
increment()
decrement()
incrementByAmount(5)

// Avoid: Generic actions
updateCounter({ operation: "increment", amount: 1 })
```

### 3. Selector Usage

Always use selectors for state access:
```typescript
// Good: Using selector
const count = useAppSelector(selectCount)

// Avoid: Direct state access
const count = useAppSelector(state => state.counter.value)
```

### 4. Loading States

Handle all async states:
```typescript
if (status === "loading") return <Spinner />
if (status === "failed") return <Error />
return <Counter />
```

### 5. Error Handling

Include error handling in async thunks:
```typescript
incrementAsync: create.asyncThunk(
  async (amount: number) => {
    try {
      const response = await fetchCount(amount)
      return response.data
    } catch (error) {
      return rejectWithValue(error.message)
    }
  },
  {
    rejected: (state, action) => {
      state.status = "failed"
      state.error = action.payload
    }
  }
)
```

## Common Patterns

### Optimistic Updates
```typescript
const quickIncrement = create.reducer(state => {
  // Update immediately
  state.value += 1
  // Validate asynchronously
  validateIncrement().catch(() => {
    dispatch(decrement()) // Rollback on failure
  })
})
```

### Debounced Actions
```typescript
const debouncedIncrement = debounce(() => {
  dispatch(increment())
}, 300)
```

### Computed Values
```typescript
// In selectors
export const selectDoubleCount = createSelector(
  [selectCount],
  count => count * 2
)
```

## Extending the Feature

### Adding Persistence
```typescript
// Save to localStorage
const saveState = (state: CounterSliceState) => {
  localStorage.setItem("counter", JSON.stringify(state))
}

// Load from localStorage
const loadState = (): CounterSliceState => {
  const saved = localStorage.getItem("counter")
  return saved ? JSON.parse(saved) : initialState
}
```

### Adding Validation
```typescript
incrementByAmount: create.reducer(
  (state, action: PayloadAction<number>) => {
    const newValue = state.value + action.payload
    if (newValue >= 0 && newValue <= 100) {
      state.value = newValue
    }
  }
)
```

### Adding History
```typescript
interface CounterState {
  value: number
  history: number[]
  status: "idle" | "loading" | "failed"
}

increment: create.reducer(state => {
  state.history.push(state.value)
  state.value += 1
})
```

## Troubleshooting

### Common Issues

1. **Actions not triggering updates**
   - Ensure you're using the dispatched action creators
   - Check that reducers are properly defined

2. **Selectors returning undefined**
   - Verify the state path in selectors
   - Ensure the slice is added to the store

3. **Async actions not completing**
   - Check network/API issues
   - Verify error handling

4. **TypeScript errors**
   - Ensure proper typing of PayloadAction
   - Use typed hooks consistently

## Summary

The Counter feature demonstrates:
- ✅ Basic Redux Toolkit patterns
- ✅ Async operations with loading states
- ✅ TypeScript integration
- ✅ Testing strategies
- ✅ Best practices for state management

Use this feature as a reference for building your own Redux features with similar patterns and practices.