# Testing Guide

Comprehensive guide for testing React components, Redux logic, and RTK Query endpoints in the Vite Redux Template.

## Table of Contents
- [Overview](#overview)
- [Testing Setup](#testing-setup)
- [Testing Utilities](#testing-utilities)
- [Testing Components](#testing-components)
- [Testing Redux Logic](#testing-redux-logic)
- [Testing RTK Query](#testing-rtk-query)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)

## Overview

The template uses:
- **Vitest** - Fast unit test framework
- **React Testing Library** - Component testing
- **jsdom** - DOM environment for tests
- **@testing-library/user-event** - User interaction simulation
- **MSW** - API mocking (optional)

## Testing Setup

### Configuration

Vitest is configured in `vite.config.ts`:

```typescript
// vite.config.ts:14
test: {
  root: import.meta.dirname,
  name: packageJson.name,
  environment: "jsdom",
  
  typecheck: {
    enabled: true,
    tsconfig: path.join(import.meta.dirname, "tsconfig.json"),
  },
  
  globals: true,
  watch: false,
  setupFiles: ["./src/setupTests.ts"],
}
```

### Setup File

Global test configuration (`src/setupTests.ts`):

```typescript
import "@testing-library/jest-dom"

// Add global test setup here
beforeAll(() => {
  // Global setup
})

afterEach(() => {
  // Cleanup after each test
})
```

### Running Tests

```bash
# Run all tests once
pnpm test

# Run tests in watch mode (add to package.json)
pnpm test --watch

# Run tests with coverage
pnpm test --coverage

# Run specific test file
pnpm test Counter.test.tsx
```

## Testing Utilities

### `renderWithProviders`

Custom render function with Redux Provider:

```typescript
// src/utils/test-utils.tsx:44
export const renderWithProviders = (
  ui: ReactElement,
  extendedRenderOptions: ExtendedRenderOptions = {},
) => {
  const {
    preloadedState = {},
    store = makeStore(preloadedState),
    ...renderOptions
  } = extendedRenderOptions

  const Wrapper = ({ children }: PropsWithChildren) => (
    <Provider store={store}>{children}</Provider>
  )

  return {
    store,
    user: userEvent.setup(),
    ...render(ui, { wrapper: Wrapper, ...renderOptions }),
  }
}
```

### Return Values

`renderWithProviders` returns:
- `store` - Redux store instance
- `user` - User event API for interactions
- All React Testing Library queries

## Testing Components

### Basic Component Test

```typescript
import { renderWithProviders } from "../../utils/test-utils"
import { Counter } from "./Counter"

describe("Counter Component", () => {
  test("renders with initial value", () => {
    const { getByText } = renderWithProviders(<Counter />, {
      preloadedState: {
        counter: { value: 42, status: "idle" }
      }
    })
    
    expect(getByText("42")).toBeInTheDocument()
  })
})
```

### Testing User Interactions

```typescript
test("increments when button clicked", async () => {
  const { getByRole, getByText, user } = renderWithProviders(<Counter />)
  
  const incrementButton = getByRole("button", { name: /increment/i })
  
  await user.click(incrementButton)
  
  expect(getByText("1")).toBeInTheDocument()
})

test("handles input changes", async () => {
  const { getByLabelText, user } = renderWithProviders(<Counter />)
  
  const input = getByLabelText(/set increment amount/i)
  
  await user.clear(input)
  await user.type(input, "10")
  
  expect(input).toHaveValue(10)
})
```

### Testing Async Behavior

```typescript
test("shows loading state during async operation", async () => {
  const { getByRole, getByText, user } = renderWithProviders(<Counter />)
  
  const asyncButton = getByRole("button", { name: /add async/i })
  
  await user.click(asyncButton)
  
  // Button should be disabled during loading
  expect(asyncButton).toBeDisabled()
  
  // Wait for operation to complete
  await waitFor(() => {
    expect(asyncButton).not.toBeDisabled()
  })
})
```

### Testing Connected Components

```typescript
test("dispatches Redux actions", async () => {
  const { getByRole, store, user } = renderWithProviders(<Counter />)
  
  const incrementButton = getByRole("button", { name: /increment/i })
  
  await user.click(incrementButton)
  
  // Check Redux store state
  const state = store.getState()
  expect(state.counter.value).toBe(1)
})
```

## Testing Redux Logic

### Testing Reducers

```typescript
// src/features/counter/counterSlice.test.ts
import { 
  counterSlice, 
  increment, 
  decrement, 
  incrementByAmount 
} from "./counterSlice"

describe("counter reducer", () => {
  const initialState = {
    value: 0,
    status: "idle" as const,
  }

  test("should handle initial state", () => {
    expect(counterSlice.reducer(undefined, { type: "unknown" }))
      .toEqual(initialState)
  })

  test("should handle increment", () => {
    const actual = counterSlice.reducer(initialState, increment())
    expect(actual.value).toEqual(1)
  })

  test("should handle decrement", () => {
    const previousState = { value: 5, status: "idle" as const }
    const actual = counterSlice.reducer(previousState, decrement())
    expect(actual.value).toEqual(4)
  })

  test("should handle incrementByAmount", () => {
    const actual = counterSlice.reducer(
      initialState, 
      incrementByAmount(5)
    )
    expect(actual.value).toEqual(5)
  })
})
```

### Testing Selectors

```typescript
import { selectCount, selectStatus } from "./counterSlice"

describe("counter selectors", () => {
  const state = {
    counter: {
      value: 42,
      status: "loading" as const,
    }
  }

  test("selectCount returns the value", () => {
    expect(selectCount(state)).toBe(42)
  })

  test("selectStatus returns the status", () => {
    expect(selectStatus(state)).toBe("loading")
  })
})
```

### Testing Async Thunks

```typescript
import { vi } from "vitest"
import { incrementAsync } from "./counterSlice"
import * as api from "./counterAPI"

// Mock the API
vi.mock("./counterAPI")

describe("async thunks", () => {
  test("incrementAsync dispatches correct actions", async () => {
    const mockFetchCount = vi.spyOn(api, "fetchCount")
    mockFetchCount.mockResolvedValue({ data: 5 })
    
    const dispatch = vi.fn()
    const getState = vi.fn()
    
    await incrementAsync(5)(dispatch, getState, undefined)
    
    // Check pending action
    expect(dispatch).toHaveBeenCalledWith(
      expect.objectContaining({
        type: "counter/incrementAsync/pending"
      })
    )
    
    // Check fulfilled action
    expect(dispatch).toHaveBeenCalledWith(
      expect.objectContaining({
        type: "counter/incrementAsync/fulfilled",
        payload: 5
      })
    )
  })
})
```

### Testing Custom Thunks

```typescript
import { incrementIfOdd } from "./counterSlice"

test("incrementIfOdd only dispatches on odd values", () => {
  const dispatch = vi.fn()
  
  // Test with even value
  let getState = () => ({ counter: { value: 4, status: "idle" } })
  incrementIfOdd(2)(dispatch, getState)
  expect(dispatch).not.toHaveBeenCalled()
  
  // Test with odd value
  getState = () => ({ counter: { value: 3, status: "idle" } })
  incrementIfOdd(2)(dispatch, getState)
  expect(dispatch).toHaveBeenCalledWith(incrementByAmount(2))
})
```

## Testing RTK Query

### Mocking API Responses

Using MSW (Mock Service Worker):

```typescript
import { rest } from "msw"
import { setupServer } from "msw/node"

const server = setupServer(
  rest.get("https://dummyjson.com/quotes", (req, res, ctx) => {
    const limit = req.url.searchParams.get("limit")
    
    return res(
      ctx.json({
        quotes: [
          { id: 1, quote: "Test quote", author: "Test Author" }
        ],
        total: 1,
        skip: 0,
        limit: Number(limit) || 10
      })
    )
  })
)

// Setup
beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

### Testing Query Hooks

```typescript
import { renderHook, waitFor } from "@testing-library/react"
import { useGetQuotesQuery } from "./quotesApiSlice"

test("fetches quotes successfully", async () => {
  const { result } = renderHook(
    () => useGetQuotesQuery(5),
    { wrapper: Wrapper }
  )
  
  // Initially loading
  expect(result.current.isLoading).toBe(true)
  
  // Wait for success
  await waitFor(() => {
    expect(result.current.isSuccess).toBe(true)
  })
  
  // Check data
  expect(result.current.data?.quotes).toHaveLength(1)
  expect(result.current.data?.quotes[0].author).toBe("Test Author")
})
```

### Testing Error States

```typescript
test("handles API errors", async () => {
  server.use(
    rest.get("https://dummyjson.com/quotes", (req, res, ctx) => {
      return res(ctx.status(500), ctx.json({ error: "Server Error" }))
    })
  )
  
  const { result } = renderHook(
    () => useGetQuotesQuery(5),
    { wrapper: Wrapper }
  )
  
  await waitFor(() => {
    expect(result.current.isError).toBe(true)
  })
  
  expect(result.current.error).toBeDefined()
})
```

### Testing Mutations

```typescript
test("creates quote successfully", async () => {
  const { result } = renderHook(
    () => useCreateQuoteMutation(),
    { wrapper: Wrapper }
  )
  
  const [createQuote] = result.current
  
  act(() => {
    createQuote({ quote: "New quote", author: "Me" })
  })
  
  await waitFor(() => {
    expect(result.current[1].isSuccess).toBe(true)
  })
})
```

## Best Practices

### 1. Test Behavior, Not Implementation

```typescript
// Good: Testing user-visible behavior
test("displays error message on API failure", async () => {
  // Mock API failure
  const { findByText } = renderWithProviders(<Quotes />)
  expect(await findByText(/error/i)).toBeInTheDocument()
})

// Avoid: Testing implementation details
test("sets isError to true", () => {
  // Don't test internal state directly
})
```

### 2. Use Semantic Queries

```typescript
// Good: Accessible queries
getByRole("button", { name: /submit/i })
getByLabelText(/email address/i)
getByText(/loading/i)

// Avoid: Implementation-dependent queries
getByTestId("submit-btn")
container.querySelector(".btn-primary")
```

### 3. Wait for Async Operations

```typescript
// Good: Wait for async updates
await waitFor(() => {
  expect(getByText("Success")).toBeInTheDocument()
})

// Avoid: Arbitrary delays
await new Promise(resolve => setTimeout(resolve, 1000))
```

### 4. Test Isolation

```typescript
// Good: Each test is independent
beforeEach(() => {
  // Fresh setup for each test
})

afterEach(() => {
  // Cleanup
  vi.clearAllMocks()
})

// Avoid: Tests depending on each other
```

### 5. Meaningful Test Names

```typescript
// Good: Descriptive test names
describe("Counter Component", () => {
  test("increments value when plus button is clicked", () => {})
  test("displays error when API call fails", () => {})
  test("disables button during async operation", () => {})
})

// Avoid: Vague names
test("works correctly", () => {})
test("test 1", () => {})
```

## Common Patterns

### Testing Form Submission

```typescript
test("submits form with correct data", async () => {
  const handleSubmit = vi.fn()
  const { getByLabelText, getByRole, user } = renderWithProviders(
    <Form onSubmit={handleSubmit} />
  )
  
  await user.type(getByLabelText(/name/i), "John Doe")
  await user.type(getByLabelText(/email/i), "john@example.com")
  await user.click(getByRole("button", { name: /submit/i }))
  
  expect(handleSubmit).toHaveBeenCalledWith({
    name: "John Doe",
    email: "john@example.com"
  })
})
```

### Testing Loading States

```typescript
test("shows loading indicator during fetch", async () => {
  const { getByText, queryByText } = renderWithProviders(<DataList />)
  
  // Loading state should appear
  expect(getByText(/loading/i)).toBeInTheDocument()
  
  // Wait for loading to finish
  await waitForElementToBeRemoved(() => queryByText(/loading/i))
  
  // Content should appear
  expect(getByText(/data loaded/i)).toBeInTheDocument()
})
```

### Testing Error Boundaries

```typescript
import { ErrorBoundary } from "./ErrorBoundary"

test("catches and displays errors", () => {
  const ThrowError = () => {
    throw new Error("Test error")
  }
  
  const { getByText } = renderWithProviders(
    <ErrorBoundary fallback={<div>Error occurred</div>}>
      <ThrowError />
    </ErrorBoundary>
  )
  
  expect(getByText("Error occurred")).toBeInTheDocument()
})
```

### Testing Accessibility

```typescript
test("is accessible", async () => {
  const { container } = renderWithProviders(<Counter />)
  
  // Check for accessibility violations
  const results = await axe(container)
  expect(results).toHaveNoViolations()
})
```

## Testing Checklist

### Component Testing
- [ ] Renders without crashing
- [ ] Displays correct initial state
- [ ] Handles user interactions
- [ ] Shows loading states
- [ ] Handles errors gracefully
- [ ] Updates when Redux state changes
- [ ] Accessible to screen readers

### Redux Testing
- [ ] Reducers handle all actions
- [ ] Selectors return correct values
- [ ] Async thunks dispatch correct actions
- [ ] Error handling in thunks
- [ ] State shape is correct

### Integration Testing
- [ ] Components integrate with Redux correctly
- [ ] API calls work with mock data
- [ ] Navigation works correctly
- [ ] Forms submit correctly
- [ ] Error boundaries catch errors

## Debugging Tests

### Using Debug

```typescript
test("debugging example", () => {
  const { debug, getByText } = renderWithProviders(<Counter />)
  
  // Print DOM to console
  debug()
  
  // Print specific element
  debug(getByText("Count"))
})
```

### Using Screen

```typescript
import { screen } from "@testing-library/react"

test("using screen", () => {
  renderWithProviders(<Counter />)
  
  // Screen queries work without destructuring
  screen.debug()
  expect(screen.getByText("0")).toBeInTheDocument()
})
```

### Vitest UI

```bash
# Run tests with UI
pnpm test --ui

# Opens browser with interactive test runner
```

## Performance Testing

```typescript
import { measureRenders } from "./test-utils"

test("minimizes re-renders", () => {
  const { rerender, getRenderCount } = measureRenders(<Counter />)
  
  expect(getRenderCount()).toBe(1)
  
  // Trigger state change
  fireEvent.click(getByText("Increment"))
  
  // Should only re-render once
  expect(getRenderCount()).toBe(2)
})
```

## Coverage Reports

```bash
# Generate coverage report
pnpm test --coverage

# View in browser
open coverage/index.html
```

### Coverage Goals
- Statements: > 80%
- Branches: > 75%
- Functions: > 80%
- Lines: > 80%

## Summary

Testing in the Vite Redux Template:
- ✅ Comprehensive test utilities
- ✅ Redux integration testing
- ✅ RTK Query testing support
- ✅ User interaction testing
- ✅ Async operation handling
- ✅ TypeScript support

Follow these patterns and best practices to ensure reliable, maintainable tests that give confidence in your application's behavior.