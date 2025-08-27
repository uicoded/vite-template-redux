# Quotes Feature - RTK Query Documentation

The Quotes feature demonstrates RTK Query for data fetching, caching, and server state management in Redux applications.

## Table of Contents
- [Overview](#overview)
- [RTK Query Basics](#rtk-query-basics)
- [Implementation](#implementation)
- [API Slice Configuration](#api-slice-configuration)
- [Component Integration](#component-integration)
- [Caching & Invalidation](#caching--invalidation)
- [Advanced Patterns](#advanced-patterns)
- [Best Practices](#best-practices)

## Overview

RTK Query is a powerful data fetching and caching solution built on Redux Toolkit. The Quotes feature showcases:
- API endpoint definition
- Auto-generated React hooks
- Caching strategies
- Loading and error states
- TypeScript integration

**Files**:
- `src/features/quotes/quotesApiSlice.ts` - RTK Query API definition
- `src/features/quotes/Quotes.tsx` - React component
- `src/features/quotes/Quotes.module.css` - Styles

## RTK Query Basics

### What is RTK Query?

RTK Query is a data fetching library that:
- Eliminates hand-written data fetching logic
- Provides automatic caching and cache invalidation
- Generates React hooks automatically
- Handles loading and error states
- Supports optimistic updates

### Key Concepts

1. **API Slice**: Defines base configuration and endpoints
2. **Endpoints**: Individual API operations (queries/mutations)
3. **Tags**: Cache invalidation system
4. **Hooks**: Auto-generated for each endpoint

## Implementation

### API Slice Configuration

The Quotes API slice demonstrates a complete RTK Query setup:

```typescript
// src/features/quotes/quotesApiSlice.ts:18
export const quotesApiSlice = createApi({
  baseQuery: fetchBaseQuery({ 
    baseUrl: "https://dummyjson.com/quotes" 
  }),
  reducerPath: "quotesApi",
  tagTypes: ["Quotes"],
  endpoints: build => ({
    getQuotes: build.query<QuotesApiResponse, number>({
      query: (limit = 10) => `?limit=${limit.toString()}`,
      providesTags: (_result, _error, id) => [{ type: "Quotes", id }],
    }),
  }),
})
```

### Type Definitions

Strong typing for API responses:

```typescript
// src/features/quotes/quotesApiSlice.ts:4
type Quote = {
  id: number
  quote: string
  author: string
}

type QuotesApiResponse = {
  quotes: Quote[]
  total: number
  skip: number
  limit: number
}
```

### Generated Hooks

RTK Query automatically generates hooks:

```typescript
// src/features/quotes/quotesApiSlice.ts:38
export const { useGetQuotesQuery } = quotesApiSlice
```

## Component Integration

### Using the Query Hook

The Quotes component demonstrates hook usage:

```typescript
// src/features/quotes/Quotes.tsx:8
export const Quotes = (): JSX.Element | null => {
  const [numberOfQuotes, setNumberOfQuotes] = useState(10)
  
  // Auto-fetching with the query hook
  const { data, isError, isLoading, isSuccess } = 
    useGetQuotesQuery(numberOfQuotes)

  // Handle loading state
  if (isLoading) {
    return <h1>Loading...</h1>
  }

  // Handle error state
  if (isError) {
    return <h1>There was an error!!!</h1>
  }

  // Handle success state
  if (isSuccess) {
    return (
      <div className={styles.container}>
        {data.quotes.map(({ author, quote, id }) => (
          <blockquote key={id}>
            &ldquo;{quote}&rdquo;
            <footer>
              <cite>{author}</cite>
            </footer>
          </blockquote>
        ))}
      </div>
    )
  }

  return null
}
```

### Hook Return Values

The `useGetQuotesQuery` hook returns:

```typescript
{
  data: QuotesApiResponse | undefined    // Fetched data
  error: SerializedError | undefined     // Error object
  isLoading: boolean                     // First load in progress
  isFetching: boolean                    // Any fetch in progress
  isSuccess: boolean                     // Data successfully loaded
  isError: boolean                       // Error occurred
  refetch: () => void                   // Manual refetch trigger
}
```

## Store Integration

### Adding to Store

The API slice must be added to the Redux store:

```typescript
// src/app/store.ts:9
const rootReducer = combineSlices(counterSlice, quotesApiSlice)

// src/app/store.ts:20
middleware: getDefaultMiddleware => {
  return getDefaultMiddleware().concat(quotesApiSlice.middleware)
}
```

### Setup Listeners

Enable refetch behaviors:

```typescript
// src/app/store.ts:27
setupListeners(store.dispatch)
```

This enables:
- `refetchOnFocus` - Refetch when window regains focus
- `refetchOnReconnect` - Refetch when network reconnects

## Caching & Invalidation

### Cache Behavior

RTK Query caches data by endpoint + arguments:

```typescript
// These create separate cache entries:
useGetQuotesQuery(5)   // Cache key: getQuotes(5)
useGetQuotesQuery(10)  // Cache key: getQuotes(10)
useGetQuotesQuery(20)  // Cache key: getQuotes(20)
```

### Cache Lifetime

Default cache behavior:
- Data cached for 60 seconds (configurable)
- Unused cache entries removed after 60 seconds
- Multiple components can share same cache entry

### Tags System

Tags provide cache invalidation:

```typescript
// src/features/quotes/quotesApiSlice.ts:22
tagTypes: ["Quotes"],

// Provide tags when fetching
getQuotes: build.query({
  providesTags: (_result, _error, id) => [
    { type: "Quotes", id }
  ],
})

// Invalidate tags when mutating (example)
updateQuote: build.mutation({
  invalidatesTags: (_result, _error, id) => [
    { type: "Quotes", id }
  ],
})
```

## Advanced Patterns

### Custom Base Query

Add authentication or custom headers:

```typescript
const customBaseQuery = fetchBaseQuery({
  baseUrl: "https://api.example.com",
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token
    if (token) {
      headers.set("authorization", `Bearer ${token}`)
    }
    return headers
  },
})
```

### Transforming Responses

Transform API responses:

```typescript
getQuotes: build.query<Quote[], number>({
  query: (limit) => `?limit=${limit}`,
  transformResponse: (response: QuotesApiResponse) => {
    // Transform to different shape
    return response.quotes.map(quote => ({
      ...quote,
      displayName: `${quote.quote} - ${quote.author}`
    }))
  },
})
```

### Polling

Auto-refetch at intervals:

```typescript
const { data } = useGetQuotesQuery(10, {
  pollingInterval: 30000, // Refetch every 30 seconds
})
```

### Skip Queries

Conditionally skip queries:

```typescript
const { data } = useGetQuotesQuery(id, {
  skip: !id, // Skip if no ID
})
```

### Manual Cache Updates

Update cache without refetching:

```typescript
dispatch(
  quotesApiSlice.util.updateQueryData(
    "getQuotes",
    10,
    (draft) => {
      // Modify draft with Immer
      draft.quotes.push(newQuote)
    }
  )
)
```

## Mutations Example

While the Quotes feature only shows queries, here's how mutations work:

```typescript
// Define mutation endpoint
const apiSlice = createApi({
  endpoints: build => ({
    addQuote: build.mutation<Quote, Partial<Quote>>({
      query: (quote) => ({
        url: "/quotes",
        method: "POST",
        body: quote,
      }),
      invalidatesTags: ["Quotes"],
    }),
  }),
})

// Use in component
const [addQuote, { isLoading }] = useAddQuoteMutation()

const handleSubmit = async (quote: Partial<Quote>) => {
  try {
    await addQuote(quote).unwrap()
    // Handle success
  } catch (error) {
    // Handle error
  }
}
```

## Error Handling

### Component-Level Error Handling

```typescript
const { data, error, isError } = useGetQuotesQuery(10)

if (isError) {
  // Type-safe error handling
  if ("status" in error) {
    return <div>HTTP Error: {error.status}</div>
  }
  return <div>Error: {error.message}</div>
}
```

### Global Error Handling

Using middleware:

```typescript
const errorMiddleware: Middleware = (api) => (next) => (action) => {
  if (isRejectedWithValue(action)) {
    console.error("API Error:", action.payload)
    // Show toast notification, etc.
  }
  return next(action)
}
```

## Testing

### Testing Components

```typescript
import { renderWithProviders } from "../../utils/test-utils"
import { rest } from "msw"
import { setupServer } from "msw/node"

const server = setupServer(
  rest.get("https://dummyjson.com/quotes", (req, res, ctx) => {
    return res(
      ctx.json({
        quotes: [
          { id: 1, quote: "Test quote", author: "Test author" }
        ],
        total: 1,
        skip: 0,
        limit: 10
      })
    )
  })
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

test("displays quotes", async () => {
  const { findByText } = renderWithProviders(<Quotes />)
  
  expect(await findByText("Test quote")).toBeInTheDocument()
  expect(await findByText("Test author")).toBeInTheDocument()
})
```

### Testing Error States

```typescript
test("handles error", async () => {
  server.use(
    rest.get("https://dummyjson.com/quotes", (req, res, ctx) => {
      return res(ctx.status(500))
    })
  )
  
  const { findByText } = renderWithProviders(<Quotes />)
  
  expect(await findByText(/error/i)).toBeInTheDocument()
})
```

## Performance Optimization

### Subscription Optimization

Components automatically unsubscribe when unmounted:

```typescript
// Good: Automatic subscription management
const { data } = useGetQuotesQuery(10)

// Component unmount triggers:
// - Unsubscribe from cache updates
// - Cache cleanup after timeout
```

### Selective Subscriptions

Subscribe to specific fields:

```typescript
const author = useGetQuotesQuery(10, {
  selectFromResult: ({ data }) => ({
    author: data?.quotes[0]?.author
  })
})
```

### Prefetching

Prefetch data before it's needed:

```typescript
// In parent component
const prefetch = usePrefetch("getQuotes")

// Prefetch on hover
<button onMouseEnter={() => prefetch(20)}>
  Load 20 Quotes
</button>
```

## Best Practices

### 1. Define Types

Always type your API responses:
```typescript
type ApiResponse<T> = {
  data: T
  status: "success" | "error"
  message?: string
}
```

### 2. Error Boundaries

Use error boundaries for unhandled errors:
```typescript
<ErrorBoundary fallback={<ErrorFallback />}>
  <Quotes />
</ErrorBoundary>
```

### 3. Loading States

Provide meaningful loading feedback:
```typescript
if (isLoading) return <Skeleton />
if (isFetching) return <RefreshIndicator />
```

### 4. Cache Management

Configure cache behavior appropriately:
```typescript
createApi({
  keepUnusedDataFor: 60,  // Seconds
  refetchOnMountOrArgChange: 30,  // Seconds
})
```

### 5. Optimistic Updates

For better UX with mutations:
```typescript
updateQuote: build.mutation({
  async onQueryStarted(arg, { dispatch, queryFulfilled }) {
    // Optimistic update
    const patch = dispatch(
      api.util.updateQueryData("getQuote", arg.id, draft => {
        Object.assign(draft, arg)
      })
    )
    
    try {
      await queryFulfilled
    } catch {
      patch.undo()  // Rollback on error
    }
  }
})
```

## Common Patterns

### Pagination

```typescript
const [page, setPage] = useState(1)
const { data } = useGetQuotesQuery({ page, limit: 10 })

// Pagination controls
<button onClick={() => setPage(p => p - 1)}>Previous</button>
<button onClick={() => setPage(p => p + 1)}>Next</button>
```

### Search with Debouncing

```typescript
const [search, setSearch] = useState("")
const debouncedSearch = useDebounce(search, 500)
const { data } = useSearchQuotesQuery(debouncedSearch, {
  skip: !debouncedSearch
})
```

### Infinite Scroll

```typescript
const [page, setPage] = useState(1)
const [allQuotes, setAllQuotes] = useState<Quote[]>([])
const { data } = useGetQuotesQuery(page)

useEffect(() => {
  if (data) {
    setAllQuotes(prev => [...prev, ...data.quotes])
  }
}, [data])

// Load more on scroll
const loadMore = () => setPage(p => p + 1)
```

## Migration from Other Solutions

### From Axios/Fetch

Replace:
```typescript
// Old
const [data, setData] = useState()
const [loading, setLoading] = useState(false)

useEffect(() => {
  setLoading(true)
  fetch("/api/quotes")
    .then(res => res.json())
    .then(setData)
    .finally(() => setLoading(false))
}, [])
```

With:
```typescript
// New
const { data, isLoading } = useGetQuotesQuery()
```

### From Redux Thunks

Replace:
```typescript
// Old
dispatch(fetchQuotes())
const quotes = useSelector(selectQuotes)
const loading = useSelector(selectQuotesLoading)
```

With:
```typescript
// New
const { data: quotes, isLoading } = useGetQuotesQuery()
```

## Summary

RTK Query in the Quotes feature demonstrates:
- ✅ Automatic data fetching and caching
- ✅ Type-safe API definitions
- ✅ Auto-generated React hooks
- ✅ Built-in loading and error states
- ✅ Cache invalidation with tags
- ✅ Integration with Redux DevTools

Use RTK Query for all your data fetching needs to eliminate boilerplate and improve developer experience.