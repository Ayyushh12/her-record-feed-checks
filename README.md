# Awaaz Archive feed checks

This job asks [Awaaz Archive](https://her-record-india.ayush-meena-8967.chatgpt.site) to check its reporting feeds, then verifies the saved timestamps. The site filters and deduplicates reports before writing to its database. This repository holds only the workflow and public coverage counts.

The schedule requests a run at 06, 26 and 46 minutes past each UTC hour. [GitHub can delay or drop scheduled runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). The server also checks for overdue refreshes on visits and suppresses requests within 15 minutes of the previous check.

## Coverage history

The first successful run each Indian calendar day adds one row to coverage.csv. The figures describe news archive coverage and feed availability. Multiple publications can cover the same event. Counts must never be interpreted as police registrations, unique incidents or the prevalence of violence.

- day_ist is the observation date in India
- reports is the number of indexed news records
- india_reports is the number filed under India
- responding counts feeds whose latest attempt was successful in the previous hour
- configured is the number of configured feeds
