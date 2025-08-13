# LWC Button Component

This repository contains a minimal Lightning Web Component (LWC) template for a reusable button wrapper around the Salesforce `lightning-button` base component.

- Component: `button` (template in `button.html`)
- Purpose: Provide a simple wrapper for `lightning-button` with public properties for `label` and `icon` and an internal click handler.

## Documentation
- Component guide: `docs/COMPONENTS.md`
- API reference: `docs/API.md`

## Quick Start (Usage)
In a parent LWC template:

```html
<template>
  <c-button label="Save" icon="utility:save"></c-button>
</template>
```

Notes:
- This repo only contains the HTML template. In a full LWC component, you would also include `button.js` and `button.js-meta.xml` files within a `button` folder.
- See `docs/COMPONENTS.md` for examples of handling clicks and emitting custom events.