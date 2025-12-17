### LiveClock
- **Description**: Real-time clock component with customizable timezone, date, and time formatting.
- **Usage**: Displays the current time and date for any timezone, with extensive customization options for format and display. Updates every second for accurate timekeeping.

#### Properties
- **dateFormat**: Date formatting pattern using tokens.
Common Examples:
`yyyy-MM-dd` → 2025-12-17
`dd MMMM yyyy` → 17 December 2025
`dddd, MMM d` → Wednesday, Dec 17
Available tokens: `yyyy` (full year), `yy` (2-digit year), `MMMM` (full month), `MMM` (short month), `MM` (2-digit month), `M` (month), `dddd` (full day name), `ddd` (short day name), `dd` (2-digit day), `d` (day)
- **showDate**: Boolean indicating whether to show the date (default: true)
- **showTime**: Boolean indicating whether to show the time (default: true)
- **showTimeZone**: Boolean indicating whether to display the time zone label
- **timeFormat**: Time formatting pattern using tokens.
Common Examples:
`HH:mm:ss` → 14:30:05 (24-hour)
`h:mm a` → 2:30 pm (12-hour)
Available tokens: `HH` (24-hour with zero), `H` (24-hour), `hh` (12-hour with zero), `h` (12-hour), `mm` (minutes), `ss` (seconds), `A` (AM/PM uppercase), `a` (am/pm lowercase), `SSS` (milliseconds)
- **timeZone**: IANA timezone identifier (e.g., 'America/New_York', 'Europe/London', 'Africa/Johannesburg')
- **widgetHeading**: Optional heading text displayed at the top of the widget
