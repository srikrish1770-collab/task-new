# Vaultform — Login & Sign-Up Module

A production-shaped React + Tailwind CSS authentication module: separate Login and
Sign-Up pages, wired together with real **React Router**, full client-side
validation, custom Toast notifications, and a responsive, animated UI.

## Stack

- React 18 + Vite
- Tailwind CSS 3 (custom "Vaultform" design tokens in `tailwind.config.js`)
- React Router DOM 6
- lucide-react icons
- Plain React Context + Hooks for toast state (no extra toast library required)

## Getting started

```bash
npm install
npm run dev
```

Then open the printed local URL (default `http://localhost:5173`).

To build for production:

```bash
npm run build
npm run preview
```

## Project structure

```
vaultform-auth/
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── src/
    ├── main.jsx               # App entry — mounts BrowserRouter + ToastProvider
    ├── App.jsx                # Route definitions
    ├── index.css              # Tailwind directives + small global rules
    ├── context/
    │   └── ToastContext.jsx   # Toast state via Context + custom hook (useToast)
    ├── components/
    │   ├── AuthLayout.jsx     # Shared split-screen shell for Login/SignUp
    │   ├── BrandPanel.jsx     # Left-hand brand/feature rail (desktop)
    │   ├── MobileBrandHeader.jsx
    │   ├── PageTabs.jsx       # Sign in / Sign up pill switcher (router-aware)
    │   ├── FormField.jsx      # Reusable labeled input w/ icon + error state
    │   ├── PasswordStrengthMeter.jsx
    │   ├── Checkbox.jsx       # Custom "Remember me" checkbox
    │   ├── SealMark.jsx       # Animated brand mark / signature visual
    │   └── ToastContainer.jsx # Renders active toasts
    ├── pages/
    │   ├── Login.jsx
    │   ├── SignUp.jsx
    │   ├── Dashboard.jsx      # Placeholder landing after a successful login
    │   └── NotFound.jsx
    └── utils/
        └── validators.js      # Email / password / confirm / strength rules
```

## Features implemented

- **Separate pages** at `/login` and `/signup`, navigated with `react-router-dom`
  (`useNavigate`, `<Link>`, `<Routes>`), plus a `/dashboard` page to prove the
  post-login redirect actually routes, and a catch-all 404.
- **Validation**: required fields, email format, password strength (length,
  upper/lower case, numbers, symbols), confirm-password match — all computed
  live and only surfaced once a field has been touched or on submit.
- **Toasts**: success / error / info notifications via a custom
  `ToastProvider` + `useToast()` hook, auto-dismissing with a visible progress bar.
- **Show/Hide password** toggle on every password field.
- **Remember Me**: checkbox with real (client-side) persistence — the email is
  stored in `localStorage` and restored on your next visit to `/login`.
- **Forgot password**: UI-only link that raises an info toast; hook up your own
  reset flow where indicated in `Login.jsx`.
- **Disabled submit** until the form is fully valid, plus a **loading state**
  with spinner on both forms (currently a simulated request via `wait()` in
  `utils/validators.js` — swap this for your real API call).
- Fully responsive (stacked layout on mobile/tablet, split-screen brand rail
  from `lg:` breakpoint up), smooth transitions, and visible focus states for
  keyboard users.

## Wiring up a real backend

Both `Login.jsx` and `SignUp.jsx` call a small `wait(ms)` helper to simulate
network latency. Replace that call with your real request, e.g.:

```js
const res = await fetch("/api/auth/login", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ email: values.email, password: values.password }),
});
if (!res.ok) {
  toast.error("Sign in failed", "Check your credentials and try again.");
  setLoading(false);
  return;
}
```

## Customizing the look

All brand colors, fonts, and animation keyframes live in `tailwind.config.js`
under `theme.extend` — change the `vault.*` palette or fonts there and every
component picks it up automatically.
