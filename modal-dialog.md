### ModalDialog
- **Description**: Reusable modal dialog component for displaying overlays with customizable content and actions.
- **Usage**: Used throughout the application to display popups, confirmations, forms, and other modal content. Supports custom title, body content, and action buttons.

#### Properties
- **content**: Object containing the modal content configuration:
- **title**: Optional string or React node for the modal header
- **content**: React node for the modal body (required)
- **actions**: Optional array of action buttons, each with `index` (number), `text` (string), `onClick` (function), and optional `disabled` (boolean)
- **isOpen**: Boolean indicating whether the modal is currently visible
- **widgetHeading**: Optional heading text displayed at the top of the widget
