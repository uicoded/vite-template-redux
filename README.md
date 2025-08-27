# Vite Redux Template

A modern, production-ready React application template featuring Redux Toolkit, TypeScript, and Vite. This template provides a robust foundation for building scalable React applications with state management, type safety, and modern development tooling.

## 🚀 Quick Start

```bash
# Clone the template
npx tiged reduxjs/redux-templates/packages/vite-template-redux my-app
cd my-app

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

## ✨ Features

- **Modern Redux Setup** - Redux Toolkit with `combineSlices` API for automatic reducer combining
- **TypeScript** - Full type safety with pre-configured TypeScript
- **RTK Query** - Powerful data fetching and caching built-in
- **Async Thunks** - Built-in support for async operations with `createAppSlice`
- **Type-Safe Hooks** - Pre-typed Redux hooks (`useAppDispatch`, `useAppSelector`)
- **Testing Ready** - Vitest + React Testing Library with custom test utilities
- **Fast Development** - Vite for lightning-fast HMR and builds
- **Code Quality** - ESLint, Prettier, and TypeScript checking configured

## 📁 Project Structure

```
src/
├── app/                    # Redux store configuration
│   ├── store.ts           # Store setup with combineSlices
│   ├── hooks.ts           # Type-safe Redux hooks
│   └── createAppSlice.ts  # Enhanced slice creator with async thunk support
├── features/              # Feature-based modules
│   ├── counter/          # Counter example with async thunks
│   │   ├── Counter.tsx
│   │   ├── counterSlice.ts
│   │   └── counterAPI.ts
│   └── quotes/           # RTK Query example
│       ├── Quotes.tsx
│       └── quotesApiSlice.ts
├── utils/                # Shared utilities
│   └── test-utils.tsx    # Testing utilities with Redux Provider
├── App.tsx              # Main application component
└── main.tsx             # Application entry point
```

## 🛠️ Available Scripts

### Development
- `pnpm dev` - Start development server with hot reload
- `pnpm start` - Alias for `pnpm dev`
- `pnpm build` - Build for production (TypeScript + Vite)
- `pnpm preview` - Preview production build locally

### Testing
- `pnpm test` - Run all tests once

### Code Quality
- `pnpm lint` - Run ESLint checks
- `pnpm lint:fix` - Auto-fix ESLint issues
- `pnpm format` - Format code with Prettier
- `pnpm format:check` - Check code formatting
- `pnpm type-check` - Run TypeScript type checking

## 🏗️ Architecture Highlights

### Redux Store (`src/app/store.ts`)
The store uses Redux Toolkit's modern APIs:
- `combineSlices` for automatic reducer combining
- RTK Query middleware for API caching and data fetching
- Type inference for `RootState` and `AppDispatch`

### Slice Creation (`src/app/createAppSlice.ts`)
Enhanced slice creator that supports:
- Async thunks with `asyncThunk` creator
- Full TypeScript type inference
- Immer for immutable updates

### Type-Safe Hooks (`src/app/hooks.ts`)
Pre-typed versions of Redux hooks:
```typescript
export const useAppDispatch = useDispatch.withTypes<AppDispatch>()
export const useAppSelector = useSelector.withTypes<RootState>()
```

## 🧪 Testing Setup

The project includes a comprehensive testing setup:
- **Framework**: Vitest with jsdom environment
- **Testing Library**: React Testing Library
- **Custom Utilities**: `renderWithProviders` for Redux-connected components
- **Location**: Test files co-located with components

Example test with Redux:
```typescript
import { renderWithProviders } from "../../utils/test-utils"
import { Counter } from "./Counter"

test("renders counter", () => {
  const { getByText } = renderWithProviders(<Counter />, {
    preloadedState: { counter: { value: 10, status: "idle" } }
  })
  expect(getByText("10")).toBeInTheDocument()
})
```

## 📚 Example Features

### Counter Feature
Demonstrates:
- Synchronous actions (increment, decrement)
- Async thunks with loading states
- Selectors for state access
- Custom thunk logic (incrementIfOdd)

### Quotes Feature (RTK Query)
Showcases:
- Data fetching with caching
- Auto-generated hooks
- Loading and error states
- Tag-based cache invalidation

## 🔧 Configuration Files

- `vite.config.ts` - Vite and Vitest configuration
- `tsconfig.json` - TypeScript configuration
- `eslint.config.js` - ESLint rules
- `package.json` - Dependencies and scripts

## 📖 Documentation

For detailed documentation, see the `/docs` directory:
- [Architecture Guide](./docs/architecture.md) - Detailed architecture decisions
- [API Reference](./docs/api-reference.md) - Redux utilities and hooks
- [Testing Guide](./docs/testing.md) - Testing patterns and utilities
- [Feature Guides](./docs/features/) - Individual feature documentation

## 🤝 Contributing

This template is part of the Redux Templates repository. Contributions are welcome!

## 📄 License

MIT

## 🙏 Acknowledgments

Built with:
- [React](https://reactjs.org/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Vite](https://vitejs.dev/)
- [Vitest](https://vitest.dev/)
- [TypeScript](https://www.typescriptlang.org/)