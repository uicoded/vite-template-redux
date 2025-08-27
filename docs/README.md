# Vite Redux Template Documentation

Welcome to the comprehensive documentation for the Vite Redux Template. This template provides a modern, production-ready foundation for building React applications with Redux Toolkit, TypeScript, and Vite.

## 📚 Documentation Overview

### Core Concepts
- **[Architecture Guide](./architecture.md)** - Understand the architectural decisions and patterns used in this template
- **[API Reference](./api-reference.md)** - Complete reference for all Redux utilities, hooks, and helpers

### Feature Documentation
- **[Counter Feature](./features/counter.md)** - Learn how to implement features with async thunks and selectors
- **[Quotes Feature](./features/quotes.md)** - Master RTK Query for data fetching and caching

### Development
- **[Testing Guide](./testing.md)** - Testing strategies, utilities, and best practices

## 🎯 Getting Started

### Prerequisites
- Node.js 18+ 
- pnpm 10.14.0+ (specified in package.json)
- Basic knowledge of React and Redux

### Installation

```bash
# Clone the template
npx tiged reduxjs/redux-templates/packages/vite-template-redux my-app
cd my-app

# Install dependencies
pnpm install

# Start development
pnpm dev
```

## 🏗️ Template Structure

```
vite-template-redux/
├── src/
│   ├── app/                 # Redux configuration
│   │   ├── store.ts        # Store setup
│   │   ├── hooks.ts        # Type-safe hooks
│   │   └── createAppSlice.ts # Slice factory
│   ├── features/           # Feature modules
│   │   ├── counter/        # Counter example
│   │   └── quotes/         # RTK Query example
│   ├── utils/              # Utilities
│   └── main.tsx           # Entry point
├── docs/                   # Documentation
├── public/                 # Static assets
└── [config files]          # Various configs
```

## 💡 Key Features

### 1. Modern Redux Setup
The template uses Redux Toolkit's latest APIs:
- `combineSlices` for automatic reducer combining
- `createAppSlice` with built-in async thunk support
- RTK Query for data fetching

### 2. Type Safety
Full TypeScript integration:
- Pre-typed Redux hooks
- Type inference for state and dispatch
- Strict TypeScript configuration

### 3. Developer Experience
- Vite for fast HMR and builds
- ESLint and Prettier configured
- Comprehensive testing setup
- Well-organized file structure

## 🚀 Development Workflow

### 1. Creating a New Feature

```typescript
// src/features/myFeature/myFeatureSlice.ts
import { createAppSlice } from "../../app/createAppSlice"

export const myFeatureSlice = createAppSlice({
  name: "myFeature",
  initialState: { /* ... */ },
  reducers: create => ({
    // Your reducers here
  }),
  selectors: {
    // Your selectors here
  }
})
```

### 2. Using RTK Query

```typescript
// src/features/api/apiSlice.ts
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react"

export const apiSlice = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  endpoints: build => ({
    // Define endpoints
  })
})
```

### 3. Testing Components

```typescript
import { renderWithProviders } from "../../utils/test-utils"

test("component test", () => {
  const { getByText } = renderWithProviders(<MyComponent />, {
    preloadedState: { /* ... */ }
  })
  // Test assertions
})
```

## 📝 Best Practices

### State Management
1. **Feature-based organization** - Keep related code together
2. **Use selectors** - Derive computed state with selectors
3. **Normalize state** - Keep state flat and normalized
4. **Use RTK Query** - For server state management

### TypeScript
1. **Let TypeScript infer** - Avoid unnecessary type annotations
2. **Use utility types** - Leverage Redux Toolkit's type utilities
3. **Strict mode** - Keep TypeScript in strict mode

### Testing
1. **Test behavior** - Focus on user interactions
2. **Use test utilities** - Leverage `renderWithProviders`
3. **Mock sparingly** - Prefer integration tests

## 🔧 Configuration

### Vite Configuration
Located in `vite.config.ts`:
- React plugin configured
- Auto-open browser on start
- Vitest integration

### TypeScript Configuration
Multiple configs for different contexts:
- `tsconfig.json` - Base configuration
- `tsconfig.app.json` - Application code
- `tsconfig.node.json` - Node.js tools

### Testing Configuration
Vitest configured with:
- jsdom environment
- Global test APIs
- Setup files for test utilities

## 🤔 Common Questions

### How do I add a new slice?
See the [Architecture Guide](./architecture.md#creating-slices) for detailed instructions.

### How do I fetch data from an API?
Check the [RTK Query documentation](./features/quotes.md) for examples.

### How do I test Redux-connected components?
See the [Testing Guide](./testing.md#testing-connected-components) for patterns.

### How do I handle async operations?
Review the [Counter Feature](./features/counter.md#async-thunks) for async thunk examples.

## 📚 Additional Resources

### Official Documentation
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [React Redux](https://react-redux.js.org/)
- [RTK Query](https://redux-toolkit.js.org/rtk-query/overview)
- [Vite](https://vitejs.dev/)
- [Vitest](https://vitest.dev/)

### Tutorials
- [Redux Essentials](https://redux.js.org/tutorials/essentials/part-1-overview-concepts)
- [Redux Fundamentals](https://redux.js.org/tutorials/fundamentals/part-1-overview)
- [TypeScript Guide](https://redux.js.org/usage/usage-with-typescript)

## 🆘 Getting Help

- Check the documentation in this `/docs` directory
- Review the example features (counter and quotes)
- Consult the official Redux documentation
- Open an issue in the Redux Templates repository

## 🎓 Learning Path

1. **Start with the basics**
   - Review the [Architecture Guide](./architecture.md)
   - Understand the store setup

2. **Learn by example**
   - Study the [Counter Feature](./features/counter.md)
   - Explore the [Quotes Feature](./features/quotes.md)

3. **Master testing**
   - Read the [Testing Guide](./testing.md)
   - Practice with the example tests

4. **Build your features**
   - Create your own slices
   - Implement RTK Query endpoints
   - Write comprehensive tests

## 🚦 Ready to Start?

You're all set! Start by:
1. Running `pnpm dev` to start the development server
2. Exploring the example features
3. Creating your own features
4. Building something awesome! 🚀