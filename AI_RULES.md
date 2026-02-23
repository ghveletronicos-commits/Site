# AI Development Rules - GHV Eletrônicos

## Tech Stack
*   **Framework**: React 18 with Vite for fast builds and HMR.
*   **Language**: TypeScript for type safety and better developer experience.
*   **Styling**: Tailwind CSS for utility-first styling and responsive design.
*   **UI Components**: shadcn/ui (built on Radix UI) for accessible, unstyled components.
*   **Icons**: Lucide React for consistent and lightweight iconography.
*   **Routing**: React Router DOM (v6) for client-side navigation.
*   **Data Fetching**: TanStack Query (React Query) for server state management.
*   **Forms**: React Hook Form combined with Zod for schema-based validation.
*   **Animations**: Tailwind CSS Animate and Framer Motion (if needed, though mostly Tailwind transitions are used).
*   **Carousel**: Embla Carousel (via shadcn/ui components).

## Library Usage Rules

### 1. UI & Styling
*   **Always use shadcn/ui**: Check `src/components/ui` before creating new primitive components. If a component is missing, use the shadcn CLI or manual installation following the project's pattern.
*   **Tailwind Exclusively**: Do not use CSS modules or inline styles unless absolutely necessary for dynamic calculations. Use `cn()` utility from `src/lib/utils.ts` for conditional classes.
*   **Responsive First**: Always use Tailwind's responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`) to ensure mobile-friendly designs.

### 2. Components & Pages
*   **Separation of Concerns**: Keep pages in `src/pages/` and reusable components in `src/components/`.
*   **Small Components**: Aim for components under 100 lines. Refactor large components into smaller, focused ones.
*   **Client Directives**: Use `"use client";` at the top of files that use React hooks or browser APIs.

### 3. State & Data
*   **Server State**: Use TanStack Query for any API calls or external data fetching.
*   **Forms**: Use `react-hook-form` with `zodResolver`. Define schemas in the same file or a dedicated `schema.ts` if reused.
*   **Local State**: Use `useState` or `useReducer` for simple UI state. Avoid global state (Redux/Zustand) unless the complexity justifies it.

### 4. Icons & Assets
*   **Lucide Icons**: Use `lucide-react` for all icons.
*   **Images**: Store static assets in `src/assets/`. Use descriptive alt tags for SEO and accessibility.

### 5. Code Quality
*   **TypeScript**: Avoid `any`. Define interfaces or types for all component props and API responses.
*   **Error Handling**: Let errors bubble up for global handling unless a specific local fallback is required.
*   **Naming**: Use PascalCase for components and camelCase for hooks, variables, and functions.