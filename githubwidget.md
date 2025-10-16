### GitHubWidget
- **Description**: Monitor and interact with GitHub repositories, displaying pull requests, issues, and repository statistics
- **Usage**: Connect to a GitHub repository using a Personal Access Token (PAT) to view pull requests, issues, and get repository insights. Fetches data from the GitHub API through a background service worker.

#### Properties
- **patToken**: GitHub Personal Access Token for API authentication (required for accessing private repositories and increased rate limits)
- **repositoryUrl**: GitHub repository URL to monitor in the format `https://github.com/owner/repo`
- **widgetHeading**: Optional heading text displayed at the top of the widget
