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
The button component has two configurations which are size and type.

The selector is 
```html
<tc-button> Button </tc-button>
```
 and the default state is like this:
<img width="89" alt="Screenshot 2025-06-19 at 3 09 31 PM" src="https://github.com/user-attachments/assets/45c327f2-5c5c-4222-a16d-9d5785a34bf0" />

To change the style you can specify the size and the type like this:
```html
<tc-button size="sm" type="outline">Button</tc-button>
```

These are the available types and sizes configurations:

| Property  | Options                                                                                      |
|-----------|-----------------------------------------------------------------------------------------------|
| `size`    | `'xs'`, `'sm'`, `'default'`, `'lg'`, `'xl'`                                                   |
| `type` | `'primary'` (default), `'secondary'`, `'outline'`, `'plain'`                   |

The following image shows the different variants of the button:
<img width="861" alt="Screenshot 2025-06-19 at 2 47 06 PM" src="https://github.com/user-attachments/assets/1d151d4d-bcc6-41ca-bf3f-60cd33fd5591" />
