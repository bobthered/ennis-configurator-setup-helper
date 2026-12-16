## Project Configuration

- **Language**: TypeScript
- **Package Manager**: npm
- **Add-ons**: prettier, eslint, tailwindcss, sveltekit-adapter, experimental

---

# Project guidance

## SvelteKit and Svelte 5

- Build the project with SvelteKit and use Svelte 5 conventions for new components and logic, including runes where reactive state or derived values are needed.
- Extend the npm `sveltewind` package. Reuse its components, attachments, theming, and transitions wherever they apply.
- Expose all UI components through `src/lib/components`. Import them from `$lib/components` in routes and other consumers.

## Components

- Use components for every HTML element in application markup. Use the corresponding Sveltewind component when one exists. If neither Sveltewind nor the project provides one, create it under `src/lib/components`.
- Follow Sveltewind's component architecture for every new component. Keep native HTML elements inside the components that implement them, and reuse those components throughout the application.

## Styling

- Define shared styling through Sveltewind's theming system.
- Use variants on the relevant components for recurring styles.
- Use Tailwind utility classes for component-specific overrides.

## Task completion

- After every task, review the staged and unstaged diffs and inspect any untracked files. Report relevant findings and include a suggested commit message in the task summary.
- Start every commit message with exactly one of these prefixes, including the trailing space: `feat: `, `fix: `, or `refactor: `.
