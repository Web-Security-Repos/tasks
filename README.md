# Web Security Analysis Dashboard

A comprehensive web security analysis platform that integrates CodeQL and other security scanning tools to analyze multiple repositories, store results in MongoDB, and present findings through an interactive dashboard.

## 🎯 Project Overview

This project aims to create a centralized security analysis system that:
- Scans multiple test repositories with different vulnerability types using CodeQL
- Retrieves security analysis results via GitHub API
- Stores findings in MongoDB Atlas for historical tracking
- Presents results through a modern, interactive dashboard
- Compares results from multiple security analysis tools
- Supports custom CodeQL queries for web security-specific use cases

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- GitHub Personal Access Token with `public_repo` and `security_events` scopes
- MongoDB Atlas account (for Task 3)
- Git

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Web-Security-Repos/Web-Security-Repos.git
   cd Web-Security-Repos
   ```

2. **Test the existing CodeQL API client:**
   ```bash
   cd codeql-api-client
   # Set your GitHub token
   export GITHUB_TOKEN="ghp_your_token_here"  # Linux/Mac
   $env:GITHUB_TOKEN="ghp_your_token_here"    # Windows PowerShell
   
   # Run the API client
   node codeql-api.js
   ```

3. **Run the test repository:**
   ```bash
   cd test-reflected-xss-nodejs
   npm install
   node index.js
   # Visit http://localhost:3000/?q=<script>alert('XSS')</script>
   ```

## 📝 Notes

- **Task 1 & 2** are being handled by Adit (ETA: 2 days)
- **Tasks 3 & 4** are being handled by MaKhaila
- **Tasks 5 & 6** are available for other team members
- Tasks can be worked on in parallel where marked
- Custom CodeQL queries (Task 5) are particularly important for web security focus

## 📋 Project Tasks & Milestones

### ✅ Completed
- [x] CodeQL API client implementation (`codeql-api-client/`)
- [x] Initial test repository with reflected XSS vulnerability - **Partially complete** (`test-reflected-xss-nodejs`)
  - ✅ Vulnerable code implemented
  - ✅ `package.json` with dependencies
  - ⬜ CodeQL workflow (`.github/workflows/codeql.yml`) - **Still needed**
  - ⬜ README explaining the vulnerability - **Still needed**

---

### Task 1: Create Additional Test Repositories with Vulnerabilities
**Owner:** Adit | **Status:** In Progress | **ETA:** 2 days | **Can work in parallel:** ✅ Yes

**Note:** The `test-reflected-xss-nodejs` repository already exists with vulnerable code, but still needs CodeQL workflow and README to be complete.

#### Checklist:
- [ ] Complete existing Reflected XSS repository (`test-reflected-xss-nodejs`)
  - [ ] Add CodeQL workflow (`.github/workflows/codeql.yml`)
  - [ ] Create README explaining the reflected XSS vulnerability
  - [ ] Verify CodeQL is enabled and running
- [ ] Create test repository for Stored XSS vulnerability
  - [ ] Implement vulnerable code demonstrating stored XSS
  - [ ] Add CodeQL workflow (`.github/workflows/codeql.yml`)
  - [ ] Create README explaining the vulnerability
  - [ ] Add `package.json` or equivalent dependency file
- [ ] Create test repository for SQL Injection vulnerability
  - [ ] Implement vulnerable code demonstrating SQL injection
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for Command Injection vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for Path Traversal vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for IDOR (Insecure Direct Object Reference) vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for SSRF (Server-Side Request Forgery) vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for CSRF (Cross-Site Request Forgery) vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for Insecure Deserialization vulnerability
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Create test repository for Authentication/Authorization flaws
  - [ ] Implement vulnerable code
  - [ ] Add CodeQL workflow
  - [ ] Create README
  - [ ] Add dependency file
- [ ] Verify all repositories are under `Web-Security-Repos` organization
- [ ] Verify CodeQL is enabled and running on all new repositories

**Resources:**
- [CodeQL Setup Guide](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/setting-up-code-scanning-for-a-repository)
- Existing example: `test-reflected-xss-nodejs/`

---

### Task 2: GitHub API Integration for CodeQL Analysis
**Owner:** Adit | **Status:** In Progress | **ETA:** 2 days | **Can work in parallel:** ✅ Yes (after Task 1 repos are created)

#### Checklist:
- [ ] Extend API client to list all repositories in the organization
  - [ ] Implement organization repository listing endpoint
  - [ ] Add filtering for test repositories
  - [ ] Handle pagination for large organization repos
- [ ] Implement batch fetching of CodeQL analyses for all repos
  - [ ] Create function to fetch analyses for a single repo
  - [ ] Create function to fetch analyses for all repos in parallel
  - [ ] Add progress tracking/logging
- [ ] Implement SARIF report retrieval for all analyses
  - [ ] Add function to fetch SARIF for a specific analysis
  - [ ] Batch retrieve SARIF reports for all analyses
  - [ ] Save SARIF reports to files or memory
- [ ] Add comprehensive error handling
  - [ ] Handle repos without CodeQL enabled (404 errors)
  - [ ] Handle repos with no analyses yet
  - [ ] Add retry logic for transient failures
- [ ] Implement rate limiting handling
  - [ ] Detect rate limit headers from API responses
  - [ ] Implement exponential backoff
  - [ ] Queue requests when rate limit is hit
  - [ ] Add rate limit status logging
- [ ] Add result normalization
  - [ ] Parse SARIF format consistently
  - [ ] Normalize severity levels across repos
  - [ ] Standardize location/line number formats
- [ ] Create configuration file for API settings
  - [ ] Organization name
  - [ ] Token management
  - [ ] Rate limit settings
- [ ] Add comprehensive logging
  - [ ] Log API calls and responses
  - [ ] Log errors and retries
  - [ ] Log progress for batch operations
- [ ] Write tests for API client functions
  - [ ] Unit tests for individual functions
  - [ ] Integration tests with mock API responses
- [ ] Update documentation
  - [ ] Update README with new API capabilities
  - [ ] Add usage examples

**Resources:**
- Existing code: `codeql-api-client/codeql-api.js`
- [GitHub Code Scanning API Docs](https://docs.github.com/en/rest/code-scanning)
- [GitHub API Rate Limiting](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting)

---

### Task 3: MongoDB Atlas Database Integration
**Owner:** MaKhaila | **Status:** ⬜ Not Started | **Can work in parallel:** ✅ Yes (can start after Task 2 structure is known)

#### Checklist:
- [ ] Set up MongoDB Atlas cluster
  - [ ] Create MongoDB Atlas account
  - [ ] Create new cluster
  - [ ] Configure network access (IP whitelist)
  - [ ] Create database user and get connection string
- [ ] Design database schema
  - [ ] Create schema design document
  - [ ] Define collections: repositories, analyses, alerts
  - [ ] Define relationships and indexes
- [ ] Create data models (using Mongoose)
  - [ ] Repository model (name, URL, language, created date, etc.)
  - [ ] Analysis model (timestamp, commit SHA, tool version, repo reference)
  - [ ] Alert model (rule ID, severity, message, location, analysis reference)
  - [ ] SARIF data model (if storing full SARIF)
- [ ] Implement database connection module
  - [ ] Create connection function with error handling
  - [ ] Add connection retry logic
  - [ ] Add connection status monitoring
- [ ] Create data ingestion scripts
  - [ ] Script to store repository metadata
  - [ ] Script to store analysis results from GitHub API
  - [ ] Script to parse and store SARIF data
  - [ ] Add validation before storing
- [ ] Implement query functions
  - [ ] Query all repositories
  - [ ] Query analyses for a specific repository
  - [ ] Query alerts by severity, type, repository
  - [ ] Query historical trends (analyses over time)
- [ ] Add data migration/cleanup scripts
  - [ ] Script to update schema if needed
  - [ ] Script to clean up old analyses
  - [ ] Script to backup data
- [ ] Create integration with Task 2 API client
  - [ ] Connect API client output to database storage
  - [ ] Add automatic ingestion on API fetch
- [ ] Write tests
  - [ ] Unit tests for models
  - [ ] Integration tests for database operations
- [ ] Document database structure
  - [ ] Add schema documentation
  - [ ] Add usage examples

**Resources:**
- [MongoDB Atlas Setup](https://www.mongodb.com/docs/atlas/getting-started/)
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [SARIF Format Specification](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)

---

### Task 4: Dashboard Development
**Owner:** MaKhaila | **Status:** ⬜ Not Started | **Can work in parallel:** ⚠️ Partial (needs Task 3 for data, but UI can be mocked)

#### Checklist:
- [ ] Set up project structure
  - [ ] Initialize frontend project (React/Vue)
  - [ ] Initialize backend project (Node.js/Express)
  - [ ] Set up build tools and dependencies
- [ ] Design UI/UX mockups
  - [ ] Create wireframes for main pages
  - [ ] Design color scheme and severity indicators
  - [ ] Plan responsive layout
- [ ] Backend API development
  - [ ] Set up Express server
  - [ ] Create API endpoints for repositories list
  - [ ] Create API endpoints for analyses data
  - [ ] Create API endpoints for alerts/findings
  - [ ] Connect to MongoDB (Task 3)
  - [ ] Add error handling and validation
  - [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Frontend: Overview/Dashboard page
  - [ ] Create summary statistics cards (total repos, total alerts, etc.)
  - [ ] Add charts for vulnerability distribution
  - [ ] Add charts for severity breakdown
  - [ ] Add recent analyses timeline
- [ ] Frontend: Repository list page
  - [ ] Display all repositories
  - [ ] Show vulnerability count per repo
  - [ ] Add repository filtering and search
  - [ ] Add sorting capabilities
- [ ] Frontend: Detailed vulnerability view
  - [ ] Display vulnerability details (rule ID, severity, message)
  - [ ] Show code location and snippet
  - [ ] Display data flow information (if available)
  - [ ] Add navigation between vulnerabilities
- [ ] Frontend: Filtering and search functionality
  - [ ] Filter by severity (Critical, High, Medium, Low)
  - [ ] Filter by repository
  - [ ] Filter by vulnerability type
  - [ ] Add search by rule ID or message
- [ ] Frontend: Timeline/historical view
  - [ ] Display analyses over time
  - [ ] Show trend charts (vulnerabilities increasing/decreasing)
  - [ ] Add date range selector
- [ ] Frontend: Export functionality
  - [ ] Export to CSV
  - [ ] Export to JSON
  - [ ] Add export filtering options
- [ ] Add interactive charts/graphs
  - [ ] Install charting library (Chart.js/Recharts)
  - [ ] Create vulnerability distribution pie chart
  - [ ] Create severity bar chart
  - [ ] Create timeline line chart
- [ ] Implement responsive design
  - [ ] Test on mobile devices
  - [ ] Test on tablets
  - [ ] Ensure all features work on small screens
- [ ] Add loading states and error handling
  - [ ] Show loading spinners during API calls
  - [ ] Display error messages gracefully
  - [ ] Add retry functionality
- [ ] Performance optimization
  - [ ] Implement pagination for large datasets
  - [ ] Add lazy loading for charts
  - [ ] Optimize API calls (caching, debouncing)
- [ ] Write tests
  - [ ] Frontend component tests
  - [ ] Backend API tests
  - [ ] Integration tests
- [ ] Deploy dashboard
  - [ ] Set up hosting (Vercel, Netlify, or similar)
  - [ ] Configure environment variables
  - [ ] Set up CI/CD pipeline

**Resources:**
- [React Documentation](https://react.dev/)
- [Chart.js](https://www.chartjs.org/)
- [Material-UI](https://mui.com/)

---

### Task 5: Custom CodeQL Queries for Web Security
**Owner:** _Available_ | **Status:** ⬜ Not Started | **Can work in parallel:** ✅ Yes (can start immediately)

#### Checklist:
- [ ] Research web security vulnerabilities not well-covered by default CodeQL
  - [ ] Review default CodeQL query suite
  - [ ] Identify gaps for web security
  - [ ] Prioritize vulnerabilities to target
- [ ] Set up CodeQL development environment
  - [ ] Install CodeQL CLI
  - [ ] Set up CodeQL extension in VS Code
  - [ ] Create custom query directory structure
- [ ] Create custom query for framework-specific vulnerabilities
  - [ ] Choose framework (Express, Django, Flask, etc.)
  - [ ] Write query to detect framework-specific issues
  - [ ] Test query against test repositories
  - [ ] Document query logic and data flow
- [ ] Create custom query for API security issues
  - [ ] Detect insecure endpoints
  - [ ] Detect missing input validation
  - [ ] Test and document
- [ ] Create custom query for authentication/authorization flaws
  - [ ] Detect missing authentication checks
  - [ ] Detect authorization bypass patterns
  - [ ] Test and document
- [ ] Create custom query for business logic vulnerabilities
  - [ ] Identify business logic patterns to detect
  - [ ] Write query with appropriate taint tracking
  - [ ] Test and document
- [ ] Create custom query for framework misconfigurations
  - [ ] Detect insecure default configurations
  - [ ] Detect missing security headers
  - [ ] Test and document
- [ ] Write comprehensive documentation for each query
  - [ ] What vulnerability it detects
  - [ ] Why it's needed (gap in default queries)
  - [ ] How it works (data flow, taint tracking)
  - [ ] Example vulnerable code
  - [ ] Example fix
- [ ] Create integration guide
  - [ ] How to add custom queries to GitHub Actions
  - [ ] How to run queries locally
  - [ ] How to test queries
- [ ] Test all queries against test repositories
  - [ ] Run queries on all test repos from Task 1
  - [ ] Verify queries detect intended vulnerabilities
  - [ ] Check for false positives
  - [ ] Document test results
- [ ] Create query metadata files
  - [ ] Add query descriptions
  - [ ] Add severity levels
  - [ ] Add tags/categories
- [ ] Organize queries in repository
  - [ ] Create proper directory structure
  - [ ] Add README for query suite
  - [ ] Add examples and test cases

**Resources:**
- [Writing CodeQL Queries](https://codeql.github.com/docs/writing-codeql-queries/)
- [CodeQL Query Examples](https://github.com/github/codeql/tree/main)
- [CodeQL for JavaScript](https://codeql.github.com/docs/codeql-language-guides/codeql-for-javascript/)
- [CodeQL for Python](https://codeql.github.com/docs/codeql-language-guides/codeql-for-python/)

---

### Task 6: Multi-Tool Integration and Comparison
**Owner:** _Available_ | **Status:** ⬜ Not Started | **Can work in parallel:** ⚠️ Partial (needs Task 4 dashboard, but tool integration can start)

#### Checklist:
- [ ] Research and select 2 additional security tools
  - [ ] Evaluate Semgrep, Snyk Code, SonarQube, etc.
  - [ ] Choose tools based on features and ease of integration
  - [ ] Document tool selection rationale
- [ ] Integrate Tool #1 (e.g., Semgrep)
  - [ ] Install and configure tool
  - [ ] Create scripts to run tool on test repositories
  - [ ] Parse tool output format
  - [ ] Store results in database (extend Task 3 models)
- [ ] Integrate Tool #2 (e.g., Snyk Code or SonarQube)
  - [ ] Install and configure tool
  - [ ] Create scripts to run tool on test repositories
  - [ ] Parse tool output format
  - [ ] Store results in database
- [ ] Create normalization layer
  - [ ] Design common result format
  - [ ] Create converters for each tool's output
  - [ ] Map severity levels across tools
  - [ ] Normalize vulnerability types/categories
- [ ] Extend database schema for multi-tool support
  - [ ] Add tool identifier to alerts/analyses
  - [ ] Add fields for tool-specific metadata
  - [ ] Create indexes for tool-based queries
- [ ] Implement comparison logic
  - [ ] Function to find findings detected by all tools
  - [ ] Function to find findings unique to each tool
  - [ ] Function to identify false positives/negatives
  - [ ] Function to calculate detection overlap
- [ ] Add comparison view to dashboard (Task 4)
  - [ ] Side-by-side comparison of tool results
  - [ ] Venn diagram or similar visualization
  - [ ] Statistics on tool agreement/disagreement
  - [ ] Filter by tool
- [ ] Implement performance comparison
  - [ ] Track scan time for each tool
  - [ ] Track resource usage (CPU, memory)
  - [ ] Display performance metrics in dashboard
- [ ] Create automated tool execution pipeline
  - [ ] Script to run all tools on all repositories
  - [ ] Schedule regular scans (cron job or GitHub Actions)
  - [ ] Store results automatically
- [ ] Add tool configuration management
  - [ ] Configuration files for each tool
  - [ ] Enable/disable tools via config
  - [ ] Tool-specific settings
- [ ] Write comparison analysis report
  - [ ] Document detection capabilities of each tool
  - [ ] Document false positive rates
  - [ ] Document performance characteristics
  - [ ] Provide recommendations
- [ ] Update dashboard documentation
  - [ ] Document how to interpret comparison views
  - [ ] Add tool-specific information
- [ ] Write tests
  - [ ] Test normalization functions
  - [ ] Test comparison logic
  - [ ] Test tool integrations

**Resources:**
- [Semgrep Documentation](https://semgrep.dev/docs/)
- [Snyk Code](https://docs.snyk.io/products/snyk-code)
- [SonarQube](https://docs.sonarqube.org/)

---

## 🏗️ Project Structure

```
Web-Security-Repos/
├── README.md                          # This file
├── codeql-api-client/                 # GitHub API client for CodeQL
│   ├── codeql-api.js
│   ├── test-api.js
│   └── README.md
├── test-reflected-xss-nodejs/         # Test repo: Reflected XSS
│   ├── index.js
│   └── package.json
├── [future] test-stored-xss-nodejs/   # Additional test repos
├── [future] database/                  # MongoDB models and scripts
├── [future] dashboard/                 # Frontend and backend
│   ├── frontend/
│   └── backend/
└── [future] custom-queries/            # Custom CodeQL queries
    └── web-security/
```

## 👥 Team Collaboration

### How to Pick a Task

1. Check the task status above
2. Look for tasks marked "Available" or "Can work in parallel: ✅ Yes"
3. Comment on this README or create an issue to claim a task
4. Update the task status when you start working

### Communication

- Update task status in this README as you progress
- Create pull requests for each major feature
- Document any blockers or questions in GitHub Issues
- Share progress updates in team chat

### Branching Strategy

- Create feature branches: `feature/task-1-additional-repos`, `feature/task-3-mongodb`, etc.
- Keep `main` branch stable
- Submit PRs for review before merging

## 🔗 Useful Links

- [GitHub Organization](https://github.com/Web-Security-Repos)
- [CodeQL Documentation](https://codeql.github.com/docs/)
- [GitHub Code Scanning API](https://docs.github.com/en/rest/code-scanning)
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- [SARIF Format](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)

## 📄 License

[Add your license here]

---

**Last Updated:** [Update this when tasks are claimed or completed]

