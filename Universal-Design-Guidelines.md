## Household Organization & Management Engine

> This document outlines how our Household Organization & Management Engine adheres to universal design principles (WCAG “POUR”) and provides implementation guidance for future enhancements. You can copy this into your GitHub Wiki and update as the UI evolves.

---

## Purpose & Scope
This document codifies our approach to universal design for the household task-management UI. It:

- Defines which WCAG success criteria we meet today.  
- Provides guidelines for designers and developers.  
- Serves as a living reference for future features and audits.

---

## WCAG Principles (POUR)

### Perceivable
- **Non-text Content (1.1.1)**: Inclusion of meaningful icons such as in (status, priority, delete).
- **Info & Relationships (1.3.1)**: Use JavaFX controls with built-in accessibility support (e.g., `TableView` with `TableColumn` and proper cell factories) so that screen readers can interpret table relationships.
- **Use of Color (1.4.1)**: Do not rely on color alone to convey status—each badge combines icon, shape, and text label.
- **Contrast Minimum (1.4.3)**: Colored badges and text meet contrast ratio of at least 4.5:1 for body text. For large text the application well surpases a ratio of 3:1.
- **Resize Text (1.4.4)**: Layout and badges should accommodate text resizing up to 200% without loss of content or functionality.
- **Non-text Contrast (1.4.11)**: Focus indicators and component boundaries meet a contrast ratio of at least 3:1 against adjacent colors.

### Operable
- **Keyboard (2.1.1)**: All interactive elements (buttons, inputs, links) are operable via keyboard (Tab, Enter, Space).
- **Target Size (2.5.5)**: Clickable areas (buttons, icons) are at least 44×44 CSS pixels to accommodate users with limited dexterity.

### Understandable
- **Reading Level (3.1.5)**: Use plain-language labels (e.g., “Vacuum the entire house”, “Auto distribute tasks”) to match an 8th-grade reading level.
- **Consistent Navigation (3.2.3)**: Maintain consistent layout and control placement across screens (table columns, side panel structure).
- **Error Identification (3.3.1)**: When inputs fail validation (e.g., empty task description), present clear error messages and identify the field.
- **Error Prevention (3.3.4)**: Provide confirmation dialogs for destructive actions (delete task/person) to prevent accidental data loss.

### Robust
- **Accessibility API (4.1.1)**: Ensure JavaFX UI components implement accessible roles and properties (via `Node.setAccessibleRole()`, `setAccessibleText()`) so assistive technologies can parse content correctly.
- **Name, Role, Value (4.1.2)**: Assign accessible names, roles, and states in JavaFX (e.g., `Button.setAccessibleRole(AccessibleRole.BUTTON)`, `setAccessibleHelp()`) so screen readers announce controls properly.
- **Future Compatibility**: Avoid dependency on non-standard plugins; use web standards (HTML5, CSS) that work across browsers and assistive tech.

---

## References
- **WCAG 2.2**: https://www.w3.org/TR/WCAG22/  
- **GitHub Accessible Components**: https://github.com/primer/css  

Last updated: _24 april 2025_
