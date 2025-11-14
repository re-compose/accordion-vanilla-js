# Accordion Component

## Metadata

- Title: Accordion Component
- Primary Concept: DOM Manipulation and Event Handling
- Difficulty: Beginner
- Estimated Duration: 1–2 hours

## Problem Statement

Build an accordion component that displays a list of vertically stacked sections that each contain a title and content snippet. An accordion is a common UI pattern used to organize information in a compact, space-efficient way. Users can click on section titles to expand or collapse the content, allowing them to focus on specific information while keeping the interface clean.

## Problem Details

1. All sections must be collapsed by default when the page loads
2. Clicking on a section title toggles the visibility of that section's content
3. If a section is collapsed, clicking expands it and displays the content
4. If a section is expanded, clicking collapses it and hides the content
5. Sections operate independently—expanding one does not affect others
6. The accordion icon should rotate to indicate the expanded/collapsed state

## Use Cases

### Primary Use Case

A user visits a page with an accordion component. All sections are collapsed by default. The user clicks on the "HTML" section title. The HTML content expands and becomes visible, and the icon rotates. The user can then click the same title again to collapse it, or click on another section title to expand a different section independently.

### Secondary Use Cases

- User expands multiple sections simultaneously → All clicked sections remain expanded independently
- User rapidly clicks the same section multiple times → Section toggles correctly each time
- User expands a section, then expands another → Both sections remain expanded
- User collapses an expanded section → Content hides and icon returns to original state

## Constraints

### Technical Constraints

| Constraint | Value | Description |
|-----------|-------|-------------|
| Frontend Port | `5173` | Vite development server |
| Language | Vanilla JavaScript | No frameworks or libraries |
| HTML Structure | Provided | Can modify markup (add ids, data attributes, etc.) |
| CSS | Provided | Focus on functionality, not styling |

### Business Rules

1. All sections must start in a collapsed state
2. Only one interaction method required: clicking the section title
3. Sections must be independent—no cascading behavior
4. Icon rotation must match section state

### Focus and Limitations

- Do:
  - Focus on functionality over styling
  - Use vanilla JavaScript only (no frameworks)
  - Modify HTML structure as needed (add ids, classes, data attributes)
  - Ensure proper event handling
- Don't:
  - Don't use external UI libraries or frameworks
  - Don't spend excessive time on custom CSS
  - Don't make sections dependent on each other

## Input/Output Contract

### HTML Structure

The provided HTML structure:

```html
<div>
  <div>
    <div>Title</div>
    <div>Content</div>
  </div>
  <!-- More sections -->
</div>
```

You may modify this structure by:
- Adding IDs or data attributes
- Adding classes
- Changing element types (e.g., using `<button>` for titles)
- Using semantic HTML

### Expected Behavior

**Input:** User clicks on a section title  
**Output:** 
- If collapsed → Content becomes visible, icon rotates
- If expanded → Content becomes hidden, icon returns to original state

## Test Data

The component uses the following default sections:

1. **HTML** - "The HyperText Markup Language or HTML is the standard markup language for documents designed to be displayed in a web browser."
2. **CSS** - "Cascading Style Sheets is a style sheet language used for describing the presentation of a document written in a markup language such as HTML or XML."
3. **JavaScript** - "JavaScript, often abbreviated as JS, is a programming language that is one of the core technologies of the World Wide Web, alongside HTML and CSS."

## Project Structure

```
accordion/
├── index.html           # Main HTML file
├── src/
│   ├── index.js        # JavaScript implementation
│   ├── styles.css      # CSS styles
│   └── __tests__/      # Test files
└── docs/               # Documentation
```

## Provided Assets

- HTML structure in `index.html`
- CSS styles in `src/styles.css` including:
  - `.accordion-icon` - Base icon styles
  - `.accordion-icon--rotated` - Rotated icon state

## Requirements Checklist

### Frontend Requirements
- [ ] All sections collapsed by default
- [ ] Clicking section title toggles content visibility
- [ ] Expanded sections can be collapsed
- [ ] Collapsed sections can be expanded
- [ ] Sections operate independently
- [ ] Icon rotates based on section state
- [ ] No console errors
- [ ] Code is clean and readable

## Examples

### Example 1: Expanding a Section

**Input:**  
User clicks on "HTML" section title

**Process:**  
1. JavaScript detects click event on title element
2. Finds the associated content element
3. Toggles visibility (show if hidden, hide if visible)
4. Toggles icon rotation class
5. Updates visual state

**Output:**  
HTML content becomes visible, icon rotates to indicate expanded state

### Example 2: Multiple Sections Expanded

**Input:**  
User clicks "HTML", then clicks "CSS", then clicks "JavaScript"

**Process:**  
1. Each click is handled independently
2. Each section toggles its own state
3. No section affects another

**Output:**  
All three sections are expanded simultaneously, each with rotated icon

## Key Concepts to Understand

1. **DOM Selection** — Using `querySelector` or `querySelectorAll` to find elements
2. **Event Listeners** — Using `addEventListener` to respond to user clicks
3. **CSS Classes** — Toggling classes to change visual state
4. **State Management** — Tracking which sections are open/closed

## Acceptance Criteria

Your solution is complete when:
1. Core functionality works end-to-end without errors
2. All sections start collapsed
3. Clicking toggles sections correctly
4. Sections operate independently
5. Icon rotation matches section state
6. No console errors
7. All tests pass

## Success Signals

- On page load, all content sections are hidden
- Clicking a section title reveals its content
- Clicking again hides the content
- Multiple sections can be expanded at once
- Icon rotates when section expands
- No JavaScript errors in console

## Hints

Offer layered nudges to help learners get unstuck:

- Start by selecting all section titles using `querySelectorAll`
- Add click event listeners to each title element
- Find the content element associated with each title (sibling or parent-child relationship)
- Toggle visibility using `display: none/block` or the `hidden` attribute
- Toggle the `accordion-icon--rotated` class on the icon element

## Performance Notes

- Event delegation can be more efficient than individual listeners
- Consider using `classList.toggle()` for adding/removing classes
- Avoid querying the DOM repeatedly—cache element references

## Next Steps After Completion

Suggest natural follow-ups that deepen the concept:

- Add smooth CSS transitions for expand/collapse animations
- Implement keyboard navigation (Enter/Space keys)
- Add ARIA attributes for accessibility (`aria-expanded`, `aria-controls`)
- Create a reusable accordion function that works with any HTML structure
- Add support for "accordion mode" where only one section can be open at a time

