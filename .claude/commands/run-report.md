# Run Intelligence Report

You are helping run a Lobstr intelligence report on an AI project.

## Your Task

1. **Ask for the project name:**
   - If not provided, ask: "What project should I analyze?"
   - Accept the project name exactly as given (e.g., "Cursor AI", "Devin", "AutoGPT")

2. **Check environment:**
   - Verify ANTHROPIC_API_KEY is set: `echo $ANTHROPIC_API_KEY | head -c 10`
   - If not set, tell user: "You need to set your API key first: export ANTHROPIC_API_KEY='your-key'"

3. **Run the analysis:**
   - Execute: `node analyze.js "PROJECT_NAME"`
   - Let it run to completion (this takes 1-3 minutes)
   - The script will show progress dots as it works

4. **Show the results:**
   - The script outputs the key findings at the end
   - Highlight these three things:
     - **Score:** X/100
     - **One-Liner Verdict:** The memorable take
     - **Would I Bet On This?:** The recommendation

5. **Ask about quality:**
   - "Is this report good enough, or would you like me to rerun with different parameters?"
   - If they want to rerun, ask what to change (more depth, different focus, etc.)

6. **Show the file location:**
   - Remind them where the full report was saved: `reports/project-name-report.md`

## Notes

- Reports take 1-3 minutes to generate
- Scout uses web search, so results vary based on what's currently online
- If the report seems shallow, suggest checking the prompts in analyze.js
