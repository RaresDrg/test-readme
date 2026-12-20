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
    ESLint config — recommended rules for catching common mistakes and keeping code consistent
  </li>
  <li>
    Prettier — explicit formatting rules for a uniform code style across the codebase
  </li>
  <li>
    Vitest config — test runner setup with automatic mock cleanup for isolated tests
  </li>
</ul>

<h2>Routing</h2>
<ul>
  <li>
    The project runs as a Single Page Application, with React Router managing client-side navigation.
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