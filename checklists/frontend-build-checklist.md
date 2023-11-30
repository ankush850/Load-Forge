# ⚛️ Frontend Build & Production Checklist

Follow this checklist to verify frontend assets, bundle optimizations, and production build readiness.

---

## 📦 1. Build Verification

- [ ] **Clean Build**: Run `npm run build` in `frontend/` and verify zero compilation or JSX syntax errors.
- [ ] **Bundle Size**: Verify generated assets in `frontend/dist/` are tree-shaken and within acceptable size budgets (< 500kB gzip).
- [ ] **Vite Preview**: Run `npm run preview` to locally test the production bundle build.

---

## 🎨 2. Styling & Responsiveness

- [ ] **Tailwind Purging**: Verify all active classes are captured in `content: ["./index.html", "./src/**/*.{js,jsx}"]`.
- [ ] **Responsive Breakpoints**:
  - [ ] Mobile screen (< 640px)
  - [ ] Tablet screen (768px – 1024px)
  - [ ] Desktop screen (> 1280px)
- [ ] **Floating Navbar**: Navbar remains centered and responsive across viewport widths.
- [ ] **Chart Responsiveness**: Chart canvases resize smoothly without horizontal scroll overflow.

---

## 🔌 3. API Connectivity & Environment

- [ ] **API Base URL**: Ensure production API base URL is configured via `.env` (e.g., `VITE_API_BASE_URL`).
- [ ] **Fallback Error Handling**: Error alert banners render gracefully if backend is unreachable.
- [ ] **Console Hygiene**: Ensure all debugging `console.log` statements are cleaned up or stripped during build.
