### SprintNumber
- **Description**: Sprint counter and timeline tracking component for agile project management
- **Usage**: Displays the current sprint number and countdown information based on a configurable start date and sprint duration. Automatically calculates the current sprint number based on elapsed days and displays start/end dates for the current sprint. Updates automatically at midnight each day.

#### Properties
- **currentSprint**: Starting sprint number (required) - the base sprint number to calculate from
- **numberOfDays**: Number of days per sprint cycle (required) - typically 7, 10, or 14 days
- **startDate**: Sprint start date in YYYY-MM-DD format (required) - the initial sprint start date
- **widgetHeading**: Optional heading text displayed at the top of the widget
