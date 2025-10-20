# Dynamic UI Editor Project

This project is a fully functional dynamic UI editor built in React. It features a live-preview of a UI component and a detailed editor panel that allows for real-time customization of its style, content, and layout.

**Live Demo:** [**https://ikarus2222.vercel.app/**]

---

## Core Features

* **Real-Time Editing:** All changes made in the editor panel are applied to the preview component instantly.
* **Dynamic Layout Switching:** Toggle between two completely different, complex layouts (an "Article" layout and a "Hero Grid") with a single click.
* **Advanced Style Controls:** Customize everything from typography (font, size, weight, color, style) to button styles (border radius, shadow, alignment) and strokes.
* **Flexible Gallery Component:** A powerful gallery with controls for:
    * **Layout:** Switch between a responsive `Row` (fills 100% width) and a `Grid` (fixed image size).
    * **Alignment:** Align the `Grid` left, center, or right.
    * **Image Size:** A slider to control the width of images in `Grid` mode.
    * **Image Fit:** Switch between `cover` and `contain` for image fitting.
* **Dynamic Content (Add/Remove):** In Layout Two, you can dynamically add new hero cards or remove existing ones, demonstrating advanced state management.
* **Responsive Viewport Toggle:** A control panel in the editor to preview the live UI on Mobile, Tablet, and Desktop sizes.
* **State Management:**
    * **Export:** Save your current design configuration as a JSON file.
    * **Import:** Load a previously saved JSON file to apply a theme.
    * **Reset:** A button to reset all styles back to the default.

---

## How The Editor Works


The application's architecture is built around a central "brain" using React's `useContext` and `useReducer` hooks.

1.  **State (`ConfigContext.js`):** A single `initialConfig` object holds *all* default values for the entire UI (fonts, colors, gallery settings, and even the content for Layout Two).
2.  **Provider:** The whole app is wrapped in a `ConfigProvider`. This provider holds the current `state` and a `dispatch` function.
3.  **Editor (The "Controls"):** The `<Editor />` component reads the current `state` to display the correct slider values. When a user changes an input (e.g., moves a slider), it calls the `dispatch` function with an action (e.g., `{ type: 'UPDATE_STYLE', payload: {...} }`).
4.  **Live Preview (The "UI"):** The `<LivePreview />` component *also* reads the `state` from the context. When the reducer updates the state, the context is updated, and the `LivePreview` automatically re-renders with the new props.

This flow (`Editor` -> `dispatch` -> `Reducer` -> `State` -> `LivePreview`) ensures a clean, one-way data flow that is easy to manage and scale.

---

## Component API (Configurable Props)


The "API" for the UI components is defined by the structure of the `initialConfig` object. This object is the single source of truth for all configurable props.

Here is a simplified view of its structure:

```javascript
const initialConfig = {
  typography: {
    fontFamily: '...',
    fontWeight: 500,
    fontSize: 16,
    fontStyle: 'normal',
    color: '...'
  },
  button: {
    borderRadius: 8,
    shadow: 'small',
    alignment: 'left',
    // ...etc
  },
  gallery: {
    layout: 'row',
    alignment: 'center',
    spacing: 16,
    imageSize: 150,
    objectFit: 'cover',
    // ...etc
  },
  layout: {
    cardCornerRadius: 10,
    // ...etc
  },
  stroke: {
    color: '...',
    weight: 1
  },
  layoutTwoConfig: {
    cards: [
      { id: 1, title: '...', description: '...', imgIndex: 0 },
      // ...more cards
    ]
  }
};


My Decisions & Customizations
I went beyond the base requirements  to build a tool that felt like a real-world product.

Why Context + Reducer? While useState would work, it would become a nightmare to manage 20+ different state variables. A single useReducer hook is far cleaner. It allows me to have one dispatch function and different action types (UPDATE_STYLE, ADD_CARD, REMOVE_CARD, RESET_STYLES) that are predictable and easy to debug.

Dynamic Content (Add/Remove Cards): The brief mentioned a dynamic UI, and I felt that should apply to content, not just styles. Allowing the user to add and remove hero cards in Layout Two was a key feature. It shows that the state management system is robust enough to handle data manipulation, not just style tweaks.


Viewport Toggle: The evaluation criteria (UI/UX) mentioned responsive design. I added the Mobile/Tablet/Desktop toggle to prove the layouts were responsive and to give the user (or recruiter) a built-in tool to test it. This is a huge UX improvement for any real editor.

Advanced Gallery Controls: I separated "Layout" (Row vs. Grid) from "Alignment" (Left/Center/Right). This makes the editor more intuitive. The "Alignment" control only appears when "Grid" is selected, which is a good example of a clean, conditional UI.

How to Run Locally
Clone the repository:

Bash

git clone [your-repo-link]
Navigate to the project folder:

Bash

cd dynamic-ui-editor
Install dependencies:

Bash

npm install
Start the development server:

Bash

npm start
The app will be running at http://localhost:3000.
