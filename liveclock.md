### LiveClock
- **Description**: Real-time clock component with customizable timezone, date, and time formatting
- **Usage**: Displays the current time and date for any timezone with extensive customization options for format and display. Updates every second to show real-time information. Perfect for tracking multiple timezones or displaying local time with custom formatting.

#### Properties
- **dateFormat**: Optional date formatting pattern (default: 'yyyy-MM-dd')
Common Examples:
`yyyy-MM-dd` → 2025-10-16
`dd MMMM yyyy` → 16 October 2025
`dddd, MMM d` → Thursday, Oct 16
- **showDate**: Boolean indicating whether to display the date (default: false)
- **showTime**: Boolean indicating whether to display the time (default: true)
- **showTimeZone**: Boolean indicating whether to display the time zone label (default: false)
- **timeFormat**: Optional time formatting pattern (default: 'hh:mm a')
Common Examples:
`HH:mm:ss` → 14:30:05 (24-hour)
`h:mm a` → 2:30 pm (12-hour)
`HH:mm` → 14:30 (24-hour without seconds)
- **timeZone**: IANA timezone identifier (required)
See the Time Zone Reference table for available zones.
Examples: `America/New_York`, `Europe/London`, `Asia/Tokyo`, `Australia/Sydney`
- **widgetHeading**: Optional heading text displayed at the top of the widget
