<h1 align="center">Frontend Documentation</h1>
<br>

<h2>Technologies</h2>
<ul>
  <li>React</li>
  <li>TypeScript</li>
  <li>Redux Toolkit</li>
  <li>Styled Components</li>
</ul>

<h2>Deployment</h2>
<ul>
  <li>
    Render — hosting for the frontend as a static site
  </li>
  <li>
    Reverse proxy — all <code>/api/*</code> requests forwarded to the backend to ensure same-origin communication
  </li>
  <li>
    Rewrite rule — all non-API routes rewritten to <code>/index.html</code> to let the app handle client-side routing
  </li>
</ul>

<h2>Setup</h2>
<ul>
  <li>
    Vite — fast project setup and optimized production builds
  </li>
  <li>
    React Compiler — automatic component optimization, reducing the need for manual memoization
  </li>
  <li>
    Sentry plugin — source maps uploaded at build time for readable error traces, then deleted from the output
  </li>
  <li>
    TypeScript config — strict type-checking, with separate configs for the app, build tooling, and tests
  </li>
  <li>
    ESLint config — linting rules for catching common mistakes and maintaining code consistency
  </li>
  <li>
    Prettier — explicit formatting rules for a uniform style across the codebase
  </li>
  <li>
    Vitest config — test runner setup with automatic mock cleanup between tests
  </li>
</ul>

<h2>Architecture</h2>
<ul>
  <li>
    The architecture follows a modular structure with a clear separation of concerns across the application
  </li>
  <li>
    Core layers are organized in responsibility-based folders, keeping related functionality logically separated
  </li>
  <li>
    Barrel files centralize exports, providing consistent and straightforward access to modules within each layer
  </li>
  <li>
    Root-level context providers share app-wide information, allowing components to access it without prop drilling
  </li>
  <li>
    Cross-cutting logic lives in custom hooks and utility functions, making it reusable and easy to test
  </li>
  <li>
    Global UI elements — modals, loaders, notifications — operate independently from the route-level rendering tree and are mounted through dedicated portal roots to prevent interference with the main layout
  </li>
  <li>
    Error boundary — root-level fallback that turns an unexpected crash into a controlled experience by showing an error message and a reload button, instead of a blank screen
  </li>
</ul>

<h2>Routing</h2>
<ul>
  <li>
    The project runs as a Single Page Application, with React Router managing client-side navigation
  </li>
  <li>
    Restricted routes — pages available only to unauthenticated users, with a redirect guard sending authenticated users to the dashboard
  </li>
  <li>
    Protected routes — pages available only to authenticated users, with a redirect guard sending unauthenticated users to the login page
  </li>
  <li>
    Shared layout — a common structure used across multiple pages through nested routes
  </li>
  <li>
    Fallback route — a dedicated Not Found page displayed for any unmatched path
  </li>
</ul>

<h2>State Management</h2>
<ul>
  <li>
    Redux — application's global state centralized in a single store
  </li>
  <li>
    Redux Toolkit — state divided into modular slices, with reduced boilerplate
  </li>
  <li>
    Redux Persist — authentication state preserved across page reloads, keeping users logged in
  </li>
  <li>
    State management is structured by domain, with a dedicated folder for each, holding separate files for slices, actions, and selectors
  </li>
  <li>
    Slices contain only synchronous reducers, while requests are handled separately without async thunks, keeping domain logic independent when updating multiple parts of the global state
  </li>
  <li>
    Selectors are accessed by name through a single custom hook, ensuring type-safe reads without components depending on the state structure
  </li>
</ul>

<h2>API Layer</h2>
<ul>   
  <li>
    The API Layer is built on a dedicated Axios client instance that centralizes all communication with the backend
  </li>
  <li>
    Backend calls are organized into typed, domain-specific services, one for each area of the application
  </li>
  <li>
    Components call these services through a single helper that can control the loading indicator, enforce a minimum display time to prevent flickering, and handle success or error through dedicated callbacks
  </li>
  <li>
    Request interceptor — looks for the session token in session storage and attaches it to the Authorization header as a Bearer token
  </li>
  <li>
    Response interceptor — stores the session token when the server returns one, or triggers a forced logout when a 401 error occurs
  </li>
  <li>
    Session handling — the server issues HTTP-only cookies for secure authentication and assigns each browser tab a unique session identifier, ensuring a single active session per user and proper isolation across tabs
  </li>
</ul>