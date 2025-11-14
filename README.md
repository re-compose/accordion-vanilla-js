# Accordion Component — DOM Manipulation and Event Handling

Welcome to your next composition! I'm your mentor, and I'll guide you step-by-step to learn DOM manipulation and event handling with a modern vanilla JavaScript setup.



Difficulty: Beginner  
Estimated time: 1–2 hours

## Summary

Build an interactive accordion component from scratch using vanilla JavaScript. Master DOM manipulation, event handling, and state management while creating a UI pattern used in FAQs, navigation menus, and settings panels. Perfect for interviews and real-world projects.

## What is an Accordion Component?

An accordion is a UI component that displays a list of vertically stacked sections, each containing a title and content snippet. Think of it like a filing cabinet where you can open one drawer at a time to see its contents, or like a FAQ section where clicking a question reveals its answer.

**Why Accordions Matter:**
- They help organize information in a compact, space-efficient way
- They're used everywhere: FAQ pages, navigation menus, settings panels
- Building one teaches you core JavaScript skills: DOM manipulation, event handling, and state management
- They're a common interview question that tests your understanding of vanilla JavaScript

## Learning Outcomes

- Understand how to manipulate the DOM with vanilla JavaScript
- Implement event listeners and handle user interactions
- Manage component state without frameworks
- Toggle CSS classes and styles dynamically
- Build reusable, interactive UI components

## Prerequisites

- Node.js 18+ installed
- Basic knowledge of HTML, CSS, and JavaScript
- Comfort with the terminal and `npm`
- Understanding of DOM structure and CSS selectors

## Before You Begin (Environment Checklist)

- `npm --version` works
- Port available: 5173 (Vite dev server)
- Git configured (`git --version`)
- Editor with JavaScript and ESLint plugins

---

## Getting Started

### Step 1: Install dependencies

```bash
npm install
```

### Step 2: Start the app

```bash
npm run dev
```

This will start the Vite development server. Open `http://localhost:5173` in your browser to see the accordion component.

### Step 3: Run tests

- Unit/Integration (Jest):
  ```bash
  npm run test
  ```
- Watch mode:
  ```bash
  npm run test:watch
  ```

### Step 4: Format and lint

```bash
npm run format
npm run lint
```

---

## Project Structure

```
accordion/
├── index.html           # Main HTML file
├── src/
│   ├── index.js        # Your JavaScript code
│   ├── styles.css      # CSS styles
│   └── __tests__/      # Test files
├── docs/               # Documentation
└── package.json        # Dependencies and scripts
```

---

## Standard Ports

- Frontend (Vite): `http://localhost:5173`

---

## Scripts (package.json)

- `dev`: Vite dev server
- `build`: Build for production
- `lint`: ESLint check
- `format`: Prettier write
- `test`: Jest (unit/integration)
- `test:watch`: Jest watch mode
- `preview`: Vite preview (built app)

---

## Configuration Files

Always include:
- `vite.config.js` (Vite configuration)
- `jest.config.js` (Jest configuration for jsdom)
- `eslint.config.js`
- `.prettierrc`
- `.gitignore`
- `Dockerfile` (for CI/grading)

---

## Requirements Checklist

Tailor per composition. Mark completed items with `[x]`.

### Frontend
- [ ] All sections are collapsed by default
- [ ] Clicking on a section title toggles the content visibility
- [ ] If section is collapsed, clicking expands it
- [ ] If section is expanded, clicking collapses it
- [ ] Sections are independent of each other
- [ ] Accordion icon rotates when section is expanded
- [ ] Content is properly hidden/shown using CSS or attributes
- [ ] No console errors

---

## Acceptance Criteria

Your solution is complete when:
1. ✓ All sections start collapsed
2. ✓ Clicking a section title toggles its content
3. ✓ Multiple sections can be expanded simultaneously
4. ✓ Icon rotates correctly based on state
5. ✓ No console errors
6. ✓ All tests pass

---

## Grading Criteria

- Functionality: 50%
- Code Structure: 20%
- Event Handling: 15%
- Testing: 10%
- Code Quality (lint/format): 5%

---

## Hints

Start simple, then refine. Layered guidance:
- First nudge: "Use `querySelector` or `querySelectorAll` to find elements."
- Deeper: "Add event listeners to the section titles using `addEventListener`."
- Deepest: "Toggle a CSS class or modify the `display` style property to show/hide content."

---

## Troubleshooting

- Problem: `npm install` fails  
  Solution: Ensure Node 18+ is installed and try `rm -rf node_modules && npm cache clean --force && npm install`.

- Problem: Frontend 5173 already in use  
  Solution: Stop the conflicting process or change the Vite port in `vite.config.js`.

- Problem: Tests fail unexpectedly  
  Solution: Run `npm run test:watch` and read failing test expectations; ensure you're selecting elements correctly.

- Problem: Accordion doesn't toggle  
  Solution: Check that event listeners are attached and that you're modifying the correct elements.

---

## Git Workflow

Recommended flow:
1. Create a feature branch:
   ```bash
   git checkout -b feature/accordion
   ```
2. Commit with conventional messages:
   ```bash
   git add .
   git commit -m "feat: implement accordion component"
   ```
3. Push:
   ```bash
   git push origin feature/accordion
   ```

---

## Code Quality

- Run `npm run lint` and `npm run format` before committing
- Prefer clear, readable code
- Use meaningful variable names
- Add comments where logic is complex

### TODO Conventions

- Use `// TODO:` (short, task-focused)
- Place inline where the change is needed
- Keep TODOs concise

---

## Key Concepts You'll Learn

- DOM Manipulation: Selecting and modifying HTML elements
- Event Handling: Responding to user interactions
- State Management: Tracking which sections are open/closed
- CSS Toggle: Showing/hiding content with classes or styles

---

## Next Steps

After finishing:
- Add smooth animations/transitions
- Implement keyboard navigation (Enter/Space to toggle)
- Add ARIA attributes for better accessibility
- Create a reusable accordion function that works with any HTML structure

---

## Documentation (docs/description.md)

Include:
- Problem Statement and Details
- Use Cases (Primary/Secondary)
- Constraints (Technical + Business Rules)
- Test Data (schemas and examples)
- Requirements Checklist
- Examples and Edge Cases
- Acceptance Criteria
- Hints

---

_Good luck, and happy building!_  

