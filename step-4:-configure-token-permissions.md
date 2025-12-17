### Step 4: Configure Token Permissions
For **Classic Tokens**:
1. Give your token a descriptive name (e.g., "Quantum Tab - GitHubGuru")
2. Set an expiration date (recommended: 90 days or custom)
3. Select the following scopes:
- `repo` - Full control of private repositories (required for private repos)
- `read:user` - Read user profile data
4. Click **Generate token**

For **Fine-grained Tokens** (recommended for better security):
1. Give your token a descriptive name
2. Set an expiration date
3. Select the repository access (specific repositories or all repositories)
4. Under **Permissions**, set:
- **Repository permissions**:
- Pull requests: Read
- Contents: Read
- Metadata: Read
5. Click **Generate token**
