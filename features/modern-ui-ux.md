# 🎨 Modern UI / UX & Design System

LoadForge features a dark-themed, glassmorphic user interface designed for readability, high visual aesthetic, and micro-interactions.

---

## 🎨 Color Palette & Design Tokens

Defined in `tailwind.config.js` and `frontend/src/index.css`:

```text
┌─────────────────┬───────────┬───────────────────────────────────────────┐
│ Token           │ Hex Code  │ Role / Usage                              │
├─────────────────┼───────────┼───────────────────────────────────────────┤
│ ink             │ #0d0f14   │ Darkest surface / Card interior           │
│ steel           │ #1b1f2a   │ Mid-tone background / Card container      │
│ ember           │ #ff6b4a   │ Primary accent / Buttons / Failure alerts │
│ emberSoft       │ #ffb199   │ Secondary accent / Subtitle labels        │
│ sky             │ #4fb0ff   │ Cool accent / Line charts / Info badges   │
│ mint            │ #43f2b1   │ Success accent / Pie charts               │
└─────────────────┴───────────┴───────────────────────────────────────────┘
```

---

## ✨ Key UI Components

### 1. Floating Glass Navbar (`App.jsx`)
- Fixed at top center with `z-50`.
- Backdrop blur with `backdrop-blur-xl` and subtle glow border (`border-white/10`).
- **Interactive Sliding Pill**: Uses **Framer Motion** `layoutId="pill"` with spring physics (`stiffness: 300, damping: 30`) to smoothly slide between **Test** and **History** tabs.

---

### 2. Ambient Background Glows (`Home.jsx`)
- Floating blurred background spheres with subtle CSS animation (`float-slow`):
  - Left glowing radial gradient in ember: `bg-ember/20 blur-3xl`
  - Right glowing radial gradient in sky: `bg-sky/20 blur-3xl`

---

### 3. Custom Non-Native Dropdown (`InputForm.jsx`)
- Eliminates browser-native dropdown inconsistencies across Windows, macOS, and Linux.
- Styled dropdown with outside-click listener and keyboard navigation support (`Enter` key handler).

---

### 4. Micro-Animations & Transitions
- `fade-in` animation on page load and card render (`transform: translateY(12px) -> translateY(0)`).
- Hover state lighting on buttons, checkboxes, and table rows.
- Custom loading spinner with animated SVG circle.
