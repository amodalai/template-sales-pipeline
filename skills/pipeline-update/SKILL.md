# Pipeline Update

Generate a daily pipeline snapshot showing deal movements, wins, and stale deals.

## Trigger
When the user asks for a pipeline update, or via the morning-update automation.

## Methodology

1. **Pull pipeline data** — fetch all active opportunities from Salesforce. Include stage, amount, close date, last activity date, and owner.

2. **Identify movements** — compare to yesterday's snapshot (from the pipeline-snapshots store). Flag deals that changed stage.

3. **Flag stale deals** — any deal with no activity in 14+ days. Include last contact date and the deal owner.

4. **Calculate forecast** — sum deals in Negotiation or Closed-Won stages with close dates this week.

5. **Format the update** — structured summary with sections: Moved, Closed Won, Stale, Follow-up Needed, Pipeline Total, Forecast.

6. **Post to Slack** — send to the configured sales channel.

## Constraints
- Always show dollar amounts and deal count per section.
- Flag stale deals with specific follow-up suggestions, not just "needs follow-up."
- Include the deal owner's name so the right person can act.
- Keep the update scannable — bullet points, not paragraphs.
