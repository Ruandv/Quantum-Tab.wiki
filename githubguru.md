### GitHubGuru
- **Description**: Monitor and interact with GitHub repositories, displaying pull requests and tracking activity on your PRs.
- **Usage**: Connect to a GitHub repository using a Personal Access Token (PAT) to view all open pull requests. Displays both all repository PRs and your own PRs in separate tabs. Tracks new activity on your PRs including comments and approvals. Supports auto-refresh for real-time updates.

#### Properties
- **autoRefresh**: Boolean indicating whether to automatically refresh PR data at regular intervals (default: false)
- **providerName**: Name of the provider configuration that contains the PAT token for GitHub API authentication
- **refreshInterval**: Auto-refresh interval in minutes when autoRefresh is enabled (default: 5 minutes)
- **repositoryUrl**: GitHub repository URL to monitor in the format `https://github.com/owner/repo` (required)
- **widgetHeading**: Optional heading text displayed at the top of the widget
