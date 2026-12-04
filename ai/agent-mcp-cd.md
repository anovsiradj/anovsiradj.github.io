## Browser Automation & Chrome DevTools MCP

When interacting with the web application via Chrome DevTools MCP (`take_snapshot`, `click`, `fill`, `evaluate_script`, etc.), adapt your snapshot and selector handling to how the page renders so stale `uid`s are prevented without masking real UI bugs:

1. **Differentiate Reactive JS Apps from Server-Rendered / Static Pages**
   - **Reactive JS / SPA apps (React, Vue, Svelte, Solid, etc.):** Client-side hydration, controlled inputs, and state re-renders can regenerate or shift `uid`s even during routine form typing or local state updates. Refresh `take_snapshot` after navigation, state updates, or any step where an input/control triggers a re-render, and always re-snapshot immediately on a stale or missing `uid` error.
   - **Server-rendered / static / plain HTML apps:** DOM nodes generally stay stable unless a full navigation, HTMX/Turbo swap, or explicit script mutates the tree. Reusing `uid`s across multiple actions on a static view is fine, provided you re-snapshot after navigation or DOM mutations and immediately upon any stale/missing `uid` error.

2. **Wait for Hydration and Settled UI State**
   - Do not interact with the page immediately after `navigate_page` or triggering an async action (especially on hydrated JS apps).
   - Call `wait_for` with stable visible text (such as a heading, landmark, or non-volatile label) before running `take_snapshot`. If expected text times out, take a snapshot to inspect whether the UI rendered an error or different state rather than retrying blindly.

3. **Prefer Stable Selectors Over Generated Classes**
   - Never rely on dynamic or hashed CSS classes (e.g., CSS Modules, Styled Components, Tailwind utility chains) to locate elements.
   - Follow existing project conventions first; when adding or updating UI components, use semantic HTML (`<button>`, `<input>`, `role`), `aria-label`, or explicit `data-testid` attributes consistently.

4. **Fallback to `evaluate_script` Only for Rapidly Re-rendering UI**
   - Use `evaluate_script` only when frequent re-renders (e.g., live polling, animations, streaming updates, or high-frequency JS state churn) invalidate snapshot `uid`s before standard MCP actions complete—never as a shortcut to bypass disabled controls, overlays, or broken UI states.
   - Verify the target exists, is not disabled, and is brought into view before triggering the action:

```js
() => {
  const el = document.querySelector('[data-testid="your-target-id"]');
  if (!el) throw new Error('Target element not found');
  if (el.getAttribute('aria-disabled') === 'true' || ('disabled' in el && el.disabled)) {
    throw new Error('Target element is disabled');
  }
  if (el instanceof HTMLElement) {
    el.scrollIntoView({ block: 'center' });
  }
  el.click();
}

```
