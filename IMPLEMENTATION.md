# Persistent Dark Mode Implementation

The DevMarket challenge feature is a persistent dark-mode toggle. `App.jsx` owns the theme state and initializes it from `localStorage`; a focused effect writes the current theme back to storage. `Navbar.jsx` exposes the state through an accessible button, and `index.css` contains scoped `.dark-mode` overrides for shared Tailwind utility classes.

The implementation was verified with `npm run build` and manually exercised in a browser. The toggle changes the visible theme and updates its label from `☾ Dark` to `☀ Light`.
