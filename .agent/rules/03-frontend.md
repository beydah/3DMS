---
trigger: model_decision
description: This document establishes a mandatory 5x5 framework for 3DMS frontend development. It focuses on route-based atomic architecture, Zustand state management, Shadcn UI, simplified data fetching, and 3D performance.
---

# 03 - Frontend Standards for 3DMS

## 1. Component & Route Architecture
Implementing a route-based App Router structure integrated with Atomic Design principles.

### 1.1 Route-Based Foundation
- Utilize the Next.js App Router (`app/` directory) as the primary organizational structure for all pages and layouts.
- Co-locate route-specific components, styles, and tests directly alongside their corresponding `page.tsx` or `layout.tsx` files.

### 1.2 Atomic Design Implementation
- Categorize shared UI components into strict Atomic Design folders: `atoms`, `molecules`, `organisms`, and `templates`.
- Ensure atoms and molecules remain strictly presentation-focused, passing all state and business logic up to organisms or route components.

### 1.3 Server vs. Client Components
- Default all new components to Server Components to minimize the JavaScript bundle size and maximize initial load performance.
- Explicitly use the `"use client"` directive only at the lowest possible component level where interactivity or browser APIs are required.

### 1.4 Code Splitting & Lazy Loading
- Utilize `next/dynamic` to lazy-load heavy non-critical components, especially those related to 3D rendering or complex interactive UI.
- Keep the initial page payload lightweight by ensuring below-the-fold content is loaded asynchronously when possible.

### 1.5 Strict Typing & Interfaces
- Define comprehensive TypeScript interfaces or types for all component props, avoiding the use of `any` or implicit typing.
- Export shared types from a centralized `types/` directory if they are used across multiple route segments or domains.

## 2. State Management Strategy
Orchestrating local and global state efficiently using Zustand and Next.js mechanics.

### 2.1 Global State with Zustand
- Enforce **Zustand** as the exclusive library for managing complex, cross-component global state outside of the standard React context.
- Keep Zustand stores modular and focused on specific domains (e.g., `use3DViewerStore`, `useUserStore`) rather than a single monolithic store.

### 2.2 URL as State
- Prioritize storing shareable or persistent view state (like filters, pagination, or search queries) directly in the URL search parameters.
- Read and mutate URL parameters using Next.js hooks (`useSearchParams`, `useRouter`) to maintain synchronicity across server and client renders.

### 2.3 Server State Isolation
- Do not duplicate data fetched from the server into global Zustand stores unless complex client-side mutation is immediately required.
- Rely on Next.js caching and data fetching mechanics to handle the caching and revalidation of server-originated data.

### 2.4 Local Component State
- Use native `useState` and `useReducer` for strictly ephemeral, UI-only state (like dropdown toggles or local form inputs) that does not concern other components.
- Avoid passing massive prop-drilled chains; elevate state to Zustand only when the prop drilling exceeds three levels of depth.

### 2.5 State Immutability
- Ensure all state updates within Zustand or local React state are performed immutably, preventing unexpected side effects or rendering bugs.
- Utilize libraries like `immer` within complex Zustand stores if deep object mutations are necessary and overly verbose.

## 3. UI & Design System (Shadcn UI)
Establishing a consistent, accessible, and highly aesthetic user interface.

### 3.1 Exclusive Shadcn UI Usage
- Utilize **Shadcn UI** as the absolute and exclusive foundation for all interactive UI primitives and layout components.
- Prohibit the introduction of competing component libraries (like Material UI or Chakra) to maintain a singular design language and minimal bundle footprint.

### 3.2 Tailwind CSS Mastery
- Author all custom styling exclusively via Tailwind CSS utility classes, strictly avoiding standalone CSS or SCSS modules.
- Utilize the `cn()` utility function (clsx + tailwind-merge) provided by Shadcn to intelligently merge and override class names conditionally.

### 3.3 HSL Color Variables
- Define the entire aesthetic color palette using CSS variables in the HSL format within the global `globals.css` file as per Shadcn standards.
- Never use hardcoded hex codes or RGB values in Tailwind classes; always reference the established semantic color variables (e.g., `bg-primary`, `text-muted-foreground`).

### 3.4 Accessibility (a11y) First
- Ensure every component honors WAI-ARIA standards by utilizing Radix UI's underlying accessible primitives provided through Shadcn.
- Validate that all interactive elements maintain focus visibility, proper ARIA roles, and sufficient color contrast ratios.

### 3.5 Dynamic Micro-Interactions
- Implement subtle micro-interactions and transitions using Framer Motion to elevate the "premium" feel of the 3DMS platform.
- Ensure all animations respect the user's `prefers-reduced-motion` system settings to maintain accessibility and comfort.

## 4. Simplified Data Fetching
Optimizing backend communication with minimal boilerplate and maximum performance.

### 4.1 Server Actions Prioritization
- Standardize on **Next.js Server Actions** for all form submissions and data mutations to drastically reduce client-side JavaScript complexity.
- Ensure all Server Actions implement proper input validation using Zod schemas before interacting with the Laravel backend APIs.

### 4.2 Native Fetch & Caching
- Utilize the extended native `fetch` API within Server Components for data retrieval, leveraging Next.js's built-in caching and memoization.
- Define explicit caching lifecycles (`revalidate` times) or cache tags for data that frequently changes to prevent serving stale content.

### 4.3 Error Boundary Integration
- Wrap data-fetching route segments with `error.tsx` boundaries to gracefully catch and display fallback UI during fetch failures.
- Ensure error states provide actionable feedback or retry mechanisms rather than silently failing or crashing the application.

### 4.4 Suspense & Streaming
- Utilize React `<Suspense>` boundaries strategically to stream HTML progressively to the client while slow data fetches complete in the background.
- Provide high-quality skeleton loaders or loading spinners within Suspense fallbacks that match the layout of the incoming data.

### 4.5 API Route Abstraction
- Store complex data-fetching logic inside a dedicated `services/` or `lib/api/` directory rather than cluttering UI components.
- Maintain a single, configurable API client (using `fetch` or `ky`) that automatically handles authentication tokens and base URL resolution for the Laravel server.

## 5. 3D Optimization & Integration
Ensuring maximum performance and stability for Three.js and React Three Fiber.

### 5.1 React Three Fiber Fundamentals
- Build all 3D interfaces exclusively using **React Three Fiber (R3F)** to seamlessly integrate the 3D scene graph with React's component lifecycle.
- Isolate the `<Canvas>` element to a dedicated wrapper component to prevent unnecessary re-renders of the expensive WebGL context.

### 5.2 Asset Loading & Caching
- Preload critical `.stl` and `.3mf` assets using `useGLTF.preload` or equivalent R3F hooks to minimize visible loading times.
- Utilize `useProgress` and Suspense to provide visual loading feedback (progress bars) while heavy 3D geometries are downloaded and parsed.

### 5.3 Geometry & Material Reuse
- Aggressively reuse Geometries and Materials across multiple meshes by instancing or referencing them, minimizing draw calls and GPU memory usage.
- Flatten or merge complex static geometries where possible if individual manipulation of sub-components is not required.

### 5.4 Render Loop Optimization
- Hook into the `useFrame` render loop only when absolutely necessary for continuous animations, and ensure the logic inside is highly optimized and garbage-collection friendly.
- Disable continuous rendering on demand (using `frameloop="demand"`) if the 3D scene is static and only updates on specific user interactions.

### 5.5 Memory Management & Cleanup
- Ensure proper disposal of Three.js objects (materials, geometries, textures) upon component unmount to prevent severe memory leaks.
- Utilize the `dispose={null}` approach cautiously in R3F, explicitly managing disposal for dynamically generated or frequently swapped 3D assets.
