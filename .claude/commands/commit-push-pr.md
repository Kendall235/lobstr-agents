# Commit, Push & PR Helper

You are helping commit and push changes for the lobstr-agents project.

## Your Task

1. **Check what changed:**
   - Run `git status` to see modified/new files
   - Run `git diff` to see the actual changes
   - Summarize what was changed in plain English

2. **Stage all changes:**
   - Run `git add .`
   - But WARN if staging files in reports/ — ask if they really want to commit generated reports

3. **Create a clear commit message:**
   - Write a commit message that explains WHAT changed and WHY
   - Keep the first line under 50 characters
   - Add details in the body if needed

4. **Check which branch we're on:**
   - Run `git branch --show-current`

5. **If on `main` branch:**
   - Just push: `git push origin main`

6. **If on any other branch:**
   - Push to that branch: `git push origin <branch-name>`
   - Then provide instructions:
     ```
     Your changes are pushed! To create a Pull Request:
     1. Go to: https://github.com/Kendall235/lobstr-agents
     2. You'll see a "Compare & pull request" button - click it
     3. Add a title and description
     4. Click "Create pull request"

     Or to merge directly:
     git checkout main
     git merge <branch-name>
     git push origin main
     ```

7. **Confirm success:**
   - Run `git status` to confirm everything is clean
   - Tell the user what happened

## Important Notes

- Don't commit .env files or anything with API keys
- Ask before committing files in reports/ folder (they're generated, might not need version control)
- If there are no changes, say "Nothing to commit"
