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
    Centralized validation — all field rules are defined once in a declarative map that serves as a single source of truth, from which any form can pick the ones it needs and build its own schema 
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
    Redux Persist — authentication state preserved in session storage across page reloads, keeping users logged in
  </li>
  <li>
    State management is structured by domain, with a dedicated folder for each, holding separate files for slices, actions, and selectors
  </li>
  <li>
    Slices contain only synchronous reducers, while requests are handled separately without async thunks, so domain logic stays independent when updating multiple parts of the global state
  </li>
  <li>
    Selectors are accessed by name through a custom hook, ensuring type-safe reads and keeping components decoupled from the state structure
  </li>
  <li>
    Store reset — the entire state returned to its initial values on logout, preventing data from carrying over between sessions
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

<h2>UI &amp; Styling</h2>
<ul>
  <li>
    Styled Components — scoped styles organized in dedicated files alongside each component, keeping the markup clean, avoiding global CSS conflicts, and supporting prop-based styling
  </li>
  <li>
    Cross-browser compatibility — a unified styling baseline built from modern-normalize, refined global reset rules, targeted vendor prefixes, and feature-query fallbacks to minimize visual differences between browsers
  </li>
  <li>
    Responsive design — a mobile-first foundation designed to support layouts from 320px up and extended to larger screens through breakpoints, defined in one place and shared across the app
  </li>
  <li>
    Responsive rendering — a global context, exposed through a custom hook, providing device type, pixel density, and motion preference, allowing components to adapt layout, assets, and behavior dynamically
  </li>
  <li>
    Responsive imagery — images are served in 1x/2x resolutions and breakpoint-specific variants for optimal visual quality on all displays 
  </li>
  <li>
    Theming — user-selectable themes saved to the profile and applied across the interface for a personalized look
  </li>
  <li>
    SVG sprite — a single file consolidating all vector icons to reduce network requests and simplify icon management
  </li>
</ul>

<h2>UX &amp; Accessibility</h2>
<ul>
  <li>
    Loaders — visual indicators that contribute to an intuitive experience and minimize user confusion during ongoing processes
  </li>
  <li>
    Notifications — toast messages that provide instant feedback on user actions, bringing clarity and reducing uncertainty
  </li>
  <li>
    LQIP — blurred low-quality previews that improve perceived loading speed and ease the switch to the full image
  </li>
  <li>
    Transitions — smooth changes between states that preserve a fluid, natural interface flow
  </li>
  <li>
    Animations — motion effects that enhance the app's visual appeal and make interactions feel more dynamic
  </li>
  <li>
    Reduced motion — the app adapts to the system preference, limiting movement for users who are sensitive to it
  </li>
  <li>
    Screen reader support — semantic roles and live regions applied across the interface, with decorative, non-informative elements hidden, to facilitate proper announcements for assistive technologies
  </li>
  <li>
    Keyboard navigation — full support for operating the app from the keyboard, including custom controls built on ARIA patterns, with clear focus-visible states that keep interactions predictable
  </li>
  <li>
    Modals — dialogs built on established accessibility practices, such as controlled focus handling (on open, focus moves into the dialog, stays trapped inside during keyboard navigation, and returns to the triggering element on close), consistent dismissal logic (close button, Escape key, overlay mouse down, route change, or completing the associated action), and strict isolation from the underlying page (unreachable via mouse or keyboard)
  </li>
  <li>
    Form behavior — users are guided throughout the submission process, with placeholders and length limits shaping the input, inline validation messages that appear beneath the affected fields without shifting the layout, and a submit button that stays disabled while touched fields contain errors or a request is in progress, preventing invalid data from reaching the server and avoiding repeated sends
  </li>
</ul>

<h2>Performance</h2>
<ul>
  <li>
    Route-based code splitting — pages are lazy-loaded with their code fetched only when visited, to reduce the initial bundle size and help the app start faster
  </li>
  <li>
    Component-based code splitting — modal components are split into separate chunks and loaded through a strategy designed to reduce upfront cost, while aiming to keep interactions responsive, by using a preload mechanism that anticipates user intent based on signals (hover, focus, or touch) and tries to have the modal cached before the opening click, while the regular lazy load remains as a fallback if preloading hasn't finished or fails
  </li>
  <li>
    React Compiler — automatic component optimization at build time, reducing unnecessary re-renders without the need for manual memoization
  </li>
  <li>
    Media optimization — images are converted to modern WebP formats and compressed to achieve a balanced quality-size ratio, while videos are re-encoded using H.264 to ensure reduced file size and reliable cross-browser playback
  </li>
  <li>
    Media delivery — images and videos are uploaded to Cloudinary and served from there, benefiting from CDN-level performance, smart compression, and automatic format selection, while leaving the app bundle free of media files
  </li>
  <li>
    Resource hints — preconnect and DNS prefetch for Cloudinary to help establish connections before the first media asset is requested
  </li>
  <li>
    Self-hosted fonts — font files packaged with the app to avoid third-party requests and their added latency
  </li>
</ul>

<h2>Error Handling</h2>
<ul>
  <li>
    Error boundary — top-level fallback that turns an unexpected crash into a controlled experience by showing an informative message and a reload button instead of a blank screen
  </li>
  <li>
    Monitoring — production-only Sentry integration that brings unforeseen runtime errors to light and makes their causes easier to diagnose through readable traces, without collecting personal user data
  </li>
  <li>
    Request errors — whether a call fails outright or the server returns an unsuccessful response, the outcome is caught explicitly, keeping the application stable and free of unhandled promise rejections
  </li>
  <li>
    Unauthorized response — when a request is answered with a 401 error, signaling that the server has invalidated the current session, the interceptor detects it and initiates a forced logout that resets the app state, discards the stored session token and notifies the user, while the route guards redirect them to the login page, cutting off access to protected areas
  </li>
</ul>

<h2>Testing</h2>
<ul>
  <li>
    Tooling — Vitest as the framework, React Testing Library for rendering components, user-event for reproducing real user interactions, and jsdom as the simulated browser environment
  </li>
  <li>
    Unit tests — core application logic, including API communication, session handling, validation, state updates, and custom hooks, verified independently of the UI
  </li>
  <li>
    Component tests — user-driven checks of interface behavior, covering form interactions, success and error feedback, submission states, and keyboard accessibility
  </li>
  <li>
    Suite — 189 tests isolated from the backend and network, with mocks that reset automatically
  </li>
</ul>
