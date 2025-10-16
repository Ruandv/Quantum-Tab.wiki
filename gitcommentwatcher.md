### GitCommentWatcher
- **Description**: Monitor GitHub pull requests where you have been mentioned or requested for review
- **Usage**: Tracks pull requests across repositories where you are involved, highlighting new comments and review requests with visual indicators. Supports auto-refresh to stay updated on PR activity and automatically highlights PRs with new comments for 5 seconds. Uses your GitHub PAT to monitor your assigned reviews and mentions.

#### Properties
- **autoRefresh**: Boolean indicating whether to automatically refresh PR data at regular intervals (default: false)
- **patToken**: GitHub Personal Access Token for API authentication (required for accessing your PRs and mentions across repositories)
- **refreshInterval**: Auto-refresh interval in minutes when autoRefresh is enabled (default: 5 minutes)
- **repositoryUrl**: GitHub repository URL to monitor in the format `https://github.com/owner/repo` (required)
- **widgetHeading**: Optional heading text displayed at the top of the widget
