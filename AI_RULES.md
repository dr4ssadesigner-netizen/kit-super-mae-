# AI Development Rules - Mother's Day Digital Kit

## Tech Stack
- **Framework**: React 19 with TypeScript for type-safe development.
- **Meta-Framework**: TanStack Start for SSR, streaming, and full-stack capabilities.
- **Routing**: TanStack Router for strictly typed routing and breadcrumbs.
- **Styling**: Tailwind CSS v4 using the new `@theme` API and CSS variables.
- **UI Components**: shadcn/ui built on Radix UI primitives for accessibility.
- **Icons**: Lucide React for a consistent and lightweight icon set.
- **State Management**: TanStack Query (React Query) for server-state and caching.
- **Forms**: React Hook Form for performant form handling.
- **Validation**: Zod for schema-based validation and type inference.
- **Notifications**: Sonner for clean, toast-style notifications.

## Library Usage Guidelines

### 1. Components & UI
- **shadcn/ui**: Always check `src/components/ui/` before creating a new low-level component. Use these as the foundation.
- **Custom Components**: Place shared components in `src/components/`. Keep them small and focused.
- **Icons**: Exclusively use `lucide-react`. Do not install other icon libraries unless requested.

### 2. Styling
- **Tailwind First**: Use Tailwind utility classes for all styling.
- **Class Merging**: Always use the `cn()` utility from `src/lib/utils.ts` when handling conditional classes or merging `className` props.
- **Animations**: Use Tailwind's arbitrary values or the custom animations defined in `src/styles.css` (e.g., `animate-pulse-glow`, `animate-float`).

### 3. Routing & Pages
- **File-Based Routing**: All routes must be defined in `src/routes/`.
- **Root Layout**: Global styles and head metadata should be managed in `src/routes/__root.tsx`.
- **Navigation**: Use the `<Link>` component from `@tanstack/react-router` for internal navigation.

### 4. Data & Logic
- **Validation**: Use Zod schemas for all data validation (forms, API responses, etc.).
- **Fetching**: Use TanStack Query hooks (`useQuery`, `useMutation`) for any asynchronous data operations.
- **Forms**: Combine `react-hook-form` with the Zod resolver for type-safe form management.

### 5. Best Practices
- **TypeScript**: Avoid `any`. Define interfaces or types for all component props and data structures.
- **Performance**: Use `useMemo` and `useCallback` only when necessary for expensive calculations or preventing re-renders of heavy child components.
- **Responsive Design**: Always build mobile-first using Tailwind's responsive prefixes (`md:`, `lg:`, etc.).