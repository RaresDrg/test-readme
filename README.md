<h1 align="center">Frontend Documentation</h1>
<br>

<h2>Technologies</h2>
<ul>
  <li>React</li>
  <li>TypeScript</li>
  <li>Redux Toolkit</li>
  <li>Styled Components</li>
</ul>

<h2>Deploy</h2>
<ul>
  <li>
    Render — hosting for the frontend as a static site
  </li>
  <li>
    Reverse proxy — all <code>/api/*</code> requests forwarded to the backend, keeping communication same-origin
  </li>
  <li>
    SPA fallback — all non-API routes rewritten to <code>/index.html</code>, letting the app handle client-side routing
  </li>
</ul>