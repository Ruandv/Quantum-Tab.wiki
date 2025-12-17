### BackgroundManager
- **Description**: Upload and manage custom background images for the dashboard, with support for AI-generated backgrounds.
- **Usage**: Allows users to upload, select, and manage background images that appear behind all widgets on the dashboard. Supports AI-powered background generation when configured with a compatible AI provider.

#### Properties
- **autoRefresh**: Boolean indicating whether to automatically refresh the background at regular intervals (default: false)
- **backgroundSize**: Controls how the background image is sized. Options: `cover` (fill entire area), `contain` (fit within area), or `auto` (natural size)
- **isAIEnabled**: Boolean indicating whether AI background generation is enabled
- **providerName**: Name of the AI provider to use for background generation (e.g., 'Gemini')
- **refreshInterval**: Auto-refresh interval in minutes when autoRefresh is enabled
- **widgetHeading**: Optional heading text displayed at the top of the widget
