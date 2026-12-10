# AGENTS.md

## Stack
- React 19 + Vite + JavaScript (ES6+)
- Styling: Tailwind CSS v4
- Package manager: npm

## Commands
- Install dependencies: `npm install`
- Run dev server: `npm run dev`
- Production build: `npm run build`
- Lint (quiet): `npm run lint -- --quiet`

## Architecture & Folders
- `src/components/`: Page sections (`Hero`, `Portfolio`, `Contact`, etc.) using named exports.
- `src/components/layout/`: Reusable UI primitives and structural components (`Button`, `Carousel`, `Header`, `Footer`).
- `src/assets/`: Static images, portfolio photos, and SVGs.
- `src/utils/` or `src/data/`: Pure JS helper functions, centralized content arrays, and configurations (no JSX).

## Code & UI Standards
- **Components:** Functional components with named exports (`export function Button() {}`).
- **Tailwind:** Use Tailwind utility classes exclusively. Avoid inline styles (`style={{}}`) or separate `.css` files unless strictly needed for custom keyframes in `index.css`.
- **Visual Rules (`ana..tattoo`):** 
  - Keep a clean, minimalist dark/editorial aesthetic with an 8px spacing grid (`p-2`, `p-4`, `p-6`, `gap-4`, `gap-8`).
  - **Sharp corners on photos:** Portfolio/tattoo images must use `rounded-none` (no border-radius on gallery photos).
  - **Scalability:** Render portfolio galleries, services, and FAQs via `.map()` from data arrays rather than hardcoding HTML blocks.
  - **Accessibility & Performance:** Always include descriptive `alt` tags, `loading="lazy"` on below-the-fold gallery images, and `aria-hidden="true"` on decorative elements.

## Boundaries (DO NOT)
- Never read, modify, or commit `.env` files or API keys.
- Never edit files inside `dist/` or `node_modules/`.
- Do not install new npm packages without asking first.
- Do not put JSX components inside `src/utils/`.
- Do not add `rounded-*` classes to portfolio gallery images.

## Git
- Use Conventional Commits in English (`feat:`, `fix:`, `style:`, `refactor:`, `chore:`).

Expected component pattern:
```jsx
export function PortfolioCard({ image, title, style }) {
  return (
    <article className="group flex flex-col gap-2">
      <div className="overflow-hidden bg-neutral-900">
        <img
          src={image}
          alt={title}
          loading="lazy"
          className="aspect-square w-full object-cover rounded-none transition duration-300 group-hover:scale-105"
        />
      </div>
      <h3 className="text-base font-medium text-white">{title}</h3>
      <span className="text-xs text-neutral-400">{style}</span>
    </article>
  );
}