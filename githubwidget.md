### GitHubWidget
- **Description**: Monitor and interact with GitHub repositories, displaying pull requests, issues, and repository statistics
- **Usage**: Connect to a GitHub repository using a Personal Access Token (PAT) to view all pull requests in the repository. Fetches data from the GitHub API through a background service worker. Supports auto-refresh for real-time updates and displays PR status (Open, Merged, Closed, Draft).

#### Properties
- **autoRefresh**: Boolean indicating whether to automatically refresh PR data at regular intervals (default: false)
- **patToken**: GitHub Personal Access Token for API authentication (required for accessing private repositories and increased rate limits)
- **refreshInterval**: Auto-refresh interval in minutes when autoRefresh is enabled (default: 5 minutes)
- **repositoryUrl**: GitHub repository URL to monitor in the format `https://github.com/owner/repo` (required)
- **widgetHeading**: Optional heading text displayed at the top of the widget
