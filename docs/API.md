# API Reference

This reference is generated from the current repository contents. The codebase currently contains a single Lightning Web Component template: `button.html`.

## Components

### `button`
- **Props**
  - **label**: string (required)
  - **icon**: string (optional), format `category:name` (e.g., `utility:save`)
- **Events**
  - None explicitly defined in the repository. The template binds `onclick` to an internal `handleButton` handler. Event bubbling behavior depends on the (unseen) `button.js` implementation.
- **Attributes**
  - **data-factor**: Mirrors `label` on the underlying `lightning-button` element.

## Modules / Functions

No standalone modules or exported functions are present in the repository at this time.