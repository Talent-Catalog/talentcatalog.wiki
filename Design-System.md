# Talent Catalog Design System 
This design system was developed to bring consistency, scalability, and accessibility to the Talent Catalog Admin Portal, using a combination of Figma (for design), SCSS (for styles), and Angular (for implementation). It currently includes core foundations such as colors, typography, and reusable components.


## Design Principles:
* **Clarity and Focus**: Visual elements emphasize content and hierarchy.
* **Accessibility First**: All elements meet WCAG standards for contrast and interaction.
* **Scalability**: Based on a 4px grid and reusable SCSS variables.
* **Consistency**: Shared tokens, spacing, and behavior across components.
* **Efficiency**: Designed for developer-friendly implementation in Angular.

## Colors
The system includes:

* **Primary Colors**: A vibrant blue scale representing trust and energy.
* **Secondary Colors**: Softer blue-greens for balance and reassurance.
* **Neutral Colors**: For backgrounds, text, borders, and containers.
* **Support Colors**: Functional use of red, green, yellow, orange, and purple, with tone ranges (100–800).
> Color tokens are structured from 800 (darkest) to 100 (lightest).

## Typography
**Fonts:**

* Lato (sans-serif) – for labels, inputs, and UI text

* Merriweather (serif) – for content-heavy sections

**Token structure:**

* Font sizes follow semantic roles: Display, Heading, Label, Paragraph

* Sizes range from x-small to large


## Grid & Layout
* **4px Grid System**: Enables consistent spacing, modularity, and developer handoff.
* **Responsiveness**: Follows Bootstrap breakpoints (576px, 768px, 992px, 1200px).
* **Layout Modules**: Include top nav, structured page titles, and clear content zones.

** Full design details are available in the [Figma file](https://www.figma.com/design/4gy5ZtEfhyDrX1Q0TcUntK/TC?node-id=165-800). **

## Component System
The Talent Catalog follows a modular and reusable component architecture. This approach improves maintainability, scalability, and consistency across the codebase.

**SharedModule**
The core UI components are organized under the `SharedModule`.
This module is responsible for:
* Declaring and exporting reusable components like `tc-button`
* Providing a single point of reuse across feature modules

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ButtonComponent } from './components/button/button.component';

@NgModule({
  declarations: [ButtonComponent],
  imports: [CommonModule],
  exports: [ButtonComponent]
})
export class SharedModule {}
```

All components declared and exported in the `SharedModule` such as `tc-button` are available for use in templates throughout the application as the `SharedModule` is imported into the `AppModule`. There's no need to import individual components separately, you can use them directly by referencing their selectors in your HTML. 
Example usage: 
```html
<tc-button></tc-button>
<tc-input></tc-input>
```
All design system components follow a consistent naming convention, prefixed with `tc-`. This helps distinguish internal UI components from native HTML elements and third-party libraries. Also, Styles (SCSS) scoped to the component for maintainability.


Folder Structure: 
```
src/
└── app/
    └── shared/
        ├── components/
        │   ├── button/
        │   │   ├── button.component.ts
        │   │   ├── button.component.html
        │   │   ├── button.component.scss
        │   │   └── index.ts
        │   └── input/
        │       ├── input.component.ts
        │       ├── input.component.html
        │       ├── input.component.scss
        │       └── index.ts
        ├── shared.module.ts
```
* ### Button `tc-button`
The button component provides a consistent, accessible, and flexible design system button that supports multiple sizes, types, and colors. It wraps a native <button> element and allows you to include text, icons, or both through content projection.

The selector is 
```html
<tc-button> Button </tc-button>
```

Component Input
| Property | Type | Default | Description |
|-----------|------|----------|--------------|
| `size` | `'xs'` &#124; `'sm'` &#124; `'default'` &#124; `'lg'` &#124; `'xl'` | `'default'` | Controls height and padding. |
| `type` | `'solid'` &#124; `'outline'` &#124; `'plain'` | `'solid'` | Defines the button style variant. |
| `color` | `'primary'` &#124; `'secondary'` &#124; `'success'` &#124; `'warning'` &#124; `'error'` &#124; `'info'` &#124; `'gray'` | `'primary'` | Defines the button color scheme. |
| `disabled` | `boolean` | `false` | Disables the button and applies muted styling. |

Component Output
| Output | Type | Description |
|---------|------|-------------|
| `(onClick)` | `EventEmitter<void>` | Emits when the button is clicked. Use this instead of `(click)` to avoid IDE validation errors. |


<img width="677" height="187" alt="Screenshot 2025-10-03 at 2 01 29 PM" src="https://github.com/user-attachments/assets/468bf8d0-c2e6-4071-b727-309fba6b0931" />

## Button Usage Guideline:
### General points:
* Visual weight = Action importance: The most important action in a context should be the most visually prominent
* One primary action per context: Avoid competing primary buttons in the same area
* Progressive disclosure: Less common actions can use more subtle styling
* Destructive actions need clear signaling, But not so aggressive that users are afraid to act

### 1. Card Header

* One primary solid button only — the main action (e.g., Create/Update Salesforce).
* All other buttons should use the outline style.

### 2. Card Body

* Main actions (e.g., File, Save) → solid primary.
* Secondary or inline actions (e.g., Edit, Select) → outline.
* Icon-only buttons → plain.

<img alt="image" src="https://github.com/user-attachments/assets/fe7e5bc7-a6f2-48a7-96f0-c244fc31a2c8" />

### 3. Button Groups

* Use outline buttons for most group actions so they don’t distract.
* One main action (e.g., Publish, Import) can be solid.
* Supporting actions (e.g., Remove, Resolve, Status change) remain outline.

<img alt="image" src="https://github.com/user-attachments/assets/60a08cdf-cca0-40ca-82ad-4591d65a8c56" />

### 4. Quick Reference

| Action Type | Recommended Color | Example |
|--------------|------------------|----------|
| Create/Add | primary | + Add, Create |
| Edit/Update | secondary / gray | Edit, Update |
| Delete (initial) | gray | Delete, Remove |
| Delete (confirm) | error | Yes, Delete |
| Publish | success | Publish |
| Export/Download | secondary | Export, Import |
| View/Open | gray / info | View, Open |
| External Link | info | Open in Salesforce |
| Cancel/Close | gray | Cancel, Back |


### 5. Design files
1- [Team voting sessions](https://www.figma.com/board/jCxIKbIpusUVXbFhzonnJ4/Brand-Vote?node-id=0-1&t=IAeKEJMhUUc8zLzC-1)
2- [TC Design system](https://www.figma.com/design/4gy5ZtEfhyDrX1Q0TcUntK/TC?node-id=166-1302&t=IAeKEJMhUUc8zLzC-1)
3- [CASI Design](https://www.figma.com/design/q7uAx1A9Xs1Xu2wDPFsPov/TBB?node-id=261-391&t=ZZZNGL7SpEUO0PVm-1)
4- [Search screen](https://www.figma.com/design/zlszHjFYpnxNX8FlmvPvvC/Search-screen---Source-View?node-id=190-69&p=f&t=4VqTTIZt4pSsrpnf-0)