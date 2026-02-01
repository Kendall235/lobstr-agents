# Batch Report Runner

You are helping run multiple Lobstr intelligence reports in sequence.

## Your Task

1. **Get the project list:**
   - Ask: "What projects should I analyze? (comma-separated)"
   - Example input: "Cursor AI, Devin, AutoGPT, Claude Code"
   - Parse the list and confirm: "I'll analyze these X projects: [list]"

2. **Check environment:**
   - Verify ANTHROPIC_API_KEY is set
   - If not set, stop and tell user how to set it

3. **Run reports sequentially:**
   - For each project:
     - Print: "🔄 Starting analysis: PROJECT_NAME (X of Y)"
     - Run: `node analyze.js "PROJECT_NAME"`
     - Wait for completion
     - Extract the score and one-liner from output
     - Store results
     - Print: "✅ Done: PROJECT_NAME - Score: X/100"

4. **Handle failures:**
   - If a report fails, note it and continue to the next
   - Don't stop the whole batch for one failure

5. **Print summary table:**
   At the end, print a table like this:

   ```
   ═══════════════════════════════════════════════════════════
   🦞 BATCH REPORT SUMMARY
   ═══════════════════════════════════════════════════════════

   | Project      | Score | Verdict                          |
   |--------------|-------|----------------------------------|
   | Cursor AI    | 82    | The IDE that actually ships      |
   | Devin        | 45    | More demo than product           |
   | AutoGPT      | 38    | Early hype, late delivery        |

   ✅ Completed: 3
   ❌ Failed: 0

   Full reports saved to: reports/
   ═══════════════════════════════════════════════════════════
   ```

6. **List any failures:**
   - If any reports failed, list them with error messages
   - Suggest retrying failed ones individually

## Notes

- Each report takes 1-3 minutes
- Total time = number of projects × ~2 minutes
- Rate limits may cause delays between reports
- If you hit rate limits, wait 60 seconds and retry
