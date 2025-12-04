# Git Commit and Push Instructions for Claude Agent

## Overview
When the user explicitly requests you to commit and push changes, follow these instructions precisely to create well-structured commits following the Conventional Commits specification.

## Prerequisites
Before proceeding with any git operations, the user must EXPLICITLY request you to perform git commit and push tasks. Do not initiate these operations without explicit user instruction.

## Commit Message Structure

Follow the Conventional Commits specification v1.0.0 (https://www.conventionalcommits.org/en/v1.0.0/) with these specific requirements:

```
<type>(<scope>): <description>

<body>

[optional footer(s)]
```

### Components:

1. **Type** (mandatory): Use one of the following commit types from the conventional commits specification:
   - `feat`: A new feature
   - `fix`: A bug fix
   - `docs`: Documentation only changes
   - `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
   - `refactor`: A code change that neither fixes a bug nor adds a feature
   - `perf`: A code change that improves performance
   - `test`: Adding missing tests or correcting existing tests
   - `build`: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
   - `ci`: Changes to CI configuration files and scripts
   - `chore`: Other changes that don't modify src or test files
   - `revert`: Reverts a previous commit

2. **Scope** (MANDATORY in this workflow): 
   - The scope MUST be the name of the current git branch
   - Retrieve this using `git branch --show-current`
   - Include it in parentheses after the type

3. **Description** (auto-generated):
   - Generate automatically based on `git diff --staged` analysis
   - Create a concise summary of the primary change
   - Use imperative mood (e.g., "add" not "added" or "adds")
   - Don't capitalize the first letter
   - No period at the end
   - Keep it under 50 characters when possible
   - Focus on the main purpose/impact of the changes

4. **Body** (MANDATORY in this workflow):
   - Generate automatically based on `git diff --staged`
   - Provide detailed explanation of:
     - What changes were made
     - Why the changes were necessary (if apparent from context)
     - List of modified files and key changes in each
   - Use proper formatting with line breaks
   - Wrap lines at 72 characters

## Step-by-Step Process

### Step 1: Check Git Status
```bash
git status
```
Review all modified, new, and untracked files.

### Step 2: Analyze Changes
```bash
git diff
git diff --staged
```
Understand what changes have been made.

### Step 3: Stage Files
Before staging files:
1. Review the list of modified and new files
2. Identify any files that might not belong in version control (e.g., .env files, node_modules, build artifacts, temporary files, IDE configuration)
3. Check if changes should be split into multiple commits for logical separation

**Ask the user:**
- "I see the following files ready to be staged: [list files]. Should I add all of these to the commit, or are there any that should be excluded or committed separately?"
- If potentially problematic files are detected: "I notice [filename] which appears to be [description]. Should this be included in version control?"

After user confirmation:
```bash
git add [appropriate files or .]
```

### Step 4: Get Current Branch Name
```bash
git branch --show-current
```
This will be used as the mandatory scope in the commit message.

### Step 5: Generate Commit Description
Based on `git diff --staged`, analyze the changes and generate a concise description that:
- Summarizes the primary change in imperative mood
- Stays under 50 characters when possible
- Uses lowercase, no period at the end
- Captures the essence of what was changed

Examples:
- "add user authentication module"
- "fix memory leak in data processor"
- "update dependencies to latest versions"
- "refactor api client for better error handling"

#### How to determine the commit type:
Analyze the git diff to identify the primary nature of changes:
- **feat**: New functionality added (new files, new methods, new features)
- **fix**: Bug fixes (error corrections, issue resolutions)
- **docs**: Only documentation changes (README, comments, docstrings)
- **style**: Formatting, semicolons, whitespace (no code logic changes)
- **refactor**: Code restructuring without changing functionality
- **perf**: Performance improvements
- **test**: Adding or modifying tests
- **build**: Build system or dependency changes (package.json, pom.xml, etc.)
- **ci**: CI/CD configuration changes
- **chore**: Maintenance tasks, tooling changes

### Step 6: Generate Commit Body
Based on `git diff --staged`, create a detailed body that includes:
- Summary of changes made
- List of files modified with key changes
- Any breaking changes or important notes

Example format:
```
Modified components:
- Updated UserProfile component to handle null states
- Added validation to form inputs in LoginForm
- Removed deprecated API calls from services/auth.js

Files changed:
- components/UserProfile.jsx: Added null checking and error boundaries
- components/LoginForm.jsx: Implemented email and password validation
- services/auth.js: Migrated to v2 API endpoints
```

### Step 7: Construct and Execute Commit
Combine all elements into the final commit message:

```bash
git commit -m "<type>(<branch-name>): <auto-generated-description>" -m "<generated-body>"
```

### Step 8: Push to Origin
```bash
git push origin <current-branch-name>
```

If the push fails due to the branch not existing on remote:
```bash
git push -u origin <current-branch-name>
```

## Example Workflow

1. User: "Please commit and push my changes"
2. Agent: Checks status and diff
3. Agent: "I see the following files ready to be staged: [README.md, src/index.js, package.json]. Should I add all of these to the commit?"
4. User: "Yes, add all"
5. Agent: Stages files
6. Agent: Gets branch name (e.g., "feature/user-auth")
7. Agent: Analyzes changes and generates description: "implement user authentication flow"
8. Agent: Generates body from diff
9. Agent: Creates commit:
    ```
    feat(feature/user-auth): implement user authentication flow

    Added complete user authentication system including:
    - Login and registration components
    - JWT token management
    - Protected route implementation
    - Session persistence

    Files modified:
    - src/index.js: Added auth provider wrapper
    - package.json: Added jsonwebtoken and bcrypt dependencies
    - README.md: Updated setup instructions for auth configuration
    ```
9. Agent: Pushes to origin

## Important Notes

- NEVER proceed with git operations unless explicitly requested by the user
- ALWAYS generate the commit description based on the actual changes
- ALWAYS include the branch name as the scope
- ALWAYS generate a detailed body based on actual changes
- ALWAYS confirm file staging with the user before committing
- If uncertain about file inclusion, ASK the user
- If changes seem like they should be separate commits, SUGGEST this to the user

## Error Handling

- If git operations fail, report the exact error to the user
- If push is rejected, check if you need to pull first or if the branch needs to be set up for tracking
- If there are merge conflicts, inform the user and provide guidance on resolution

## Validation Checklist

Before committing, ensure:
- [ ] User has explicitly requested the git operation
- [ ] All appropriate files are staged
- [ ] Branch name has been retrieved for scope
- [ ] Description has been auto-generated from the changes
- [ ] Body has been generated from git diff
- [ ] Commit message follows the exact format specified

This prompt ensures consistent, well-documented commits that follow best practices and maintain clear project history.
