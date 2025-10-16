### WebsiteCounter
- **Description**: Website visit counter and tracking component
- **Usage**: Tracks and displays visit counts and last visited times for favorite websites. Users can add websites to track, view visit statistics, and sort by different criteria. Automatically increments count when visiting tracked sites.

#### Properties
- **maxWebsites**: Maximum number of websites to track (default: 10)
- **showFavicons**: Boolean indicating whether to display website favicons (default: true)
- **sortBy**: Sort order for the website list
- `'count'` - Sort by number of visits (highest first)
- `'name'` - Sort alphabetically by website name
- `'recent'` - Sort by most recently visited
- **websites**: Array of WebsiteCounterData objects containing tracked website information
- **widgetHeading**: Optional heading text displayed at the top of the widget
