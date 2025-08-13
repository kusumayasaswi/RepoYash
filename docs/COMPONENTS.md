# Components

## `button` (Lightning Web Component)

Wrapper around Salesforce `lightning-button`.

Source template:

```1:8:/workspace/button.html
<template>
  <lightning-button
    label={label}
    data-factor={label}
    icon-name={icon}
    onclick={handleButton}>
  </lightning-button>
</template>
```

### Public API

- **label** (string, required): Text displayed on the button.
- **icon** (string, optional): Icon name in the form `category:name`, e.g., `utility:save`.

### Attributes and Internal Behavior

- **data-factor**: Set to the same value as `label` on the underlying `lightning-button`. Useful for analytics or testing when accessed inside the component.
- **Click handling**: The template binds `onclick` to an internal handler `handleButton` in the component class (defined in `button.js` in a full component). Whether the native `click` bubbles to parents depends on the implementation of that handler.

### Usage

Basic usage in a parent component template:

```html
<template>
  <c-button label="Click Me"></c-button>
</template>
```

With an icon:

```html
<template>
  <c-button label="Save" icon="utility:save"></c-button>
</template>
```

Listening to clicks in the parent (if the component allows the `click` event to bubble):

```html
<template>
  <c-button label="Run" onclick={handleClick}></c-button>
</template>
```

```js
// parent.js
handleClick(event) {
  // Handle click. Specific details depend on the child implementation.
}
```

Recommended pattern: Dispatch a custom event from the child for explicit communication. Example implementation for `button.js` (not included in this repo):

```js
// button.js (example)
import { LightningElement, api } from 'lwc';

export default class Button extends LightningElement {
  @api label;
  @api icon;

  handleButton() {
    this.dispatchEvent(new CustomEvent('buttonclick', {
      detail: { label: this.label },
      bubbles: true,
      composed: true,
    }));
  }
}
```

Parent listening to the custom event:

```html
<template>
  <c-button label="Calculate" icon="utility:formula" onbuttonclick={handleCalculate}></c-button>
</template>
```

```js
// parent.js
handleCalculate(event) {
  const { label } = event.detail;
  // Use label as needed
}
```

### Accessibility

- Ensure `label` communicates the button action clearly.
- Icons should be decorative or paired with descriptive text in `label`.

### Notes

- This repository currently includes only the HTML template (`button.html`). In a standard LWC project, the component lives in a folder `button/` with `button.html`, `button.js`, and `button.js-meta.xml`.