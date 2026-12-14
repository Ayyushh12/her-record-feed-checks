# Her Record feed checks

This is the scheduled refresh job for [Her Record](https://her-record-india.ayush-meena-8967.chatgpt.site). It requests a check of the reporting feeds and reads back public timestamps. Actual processing, filtering, deduplication and database updates run on the hosted site. There are no reader details or private accounts in this repository.

The schedule requests a run every 20 minutes. GitHub can delay scheduled runs. The server also checks for overdue refreshes on visits and suppresses requests within 15 minutes of the previous check.

## Coverage history

The first successful run each Indian calendar day adds one row to coverage.csv. The figures describe news archive coverage and feed availability. Multiple publications can cover the same event. Counts must never be interpreted as police registrations, unique incidents or the prevalence of violence.

- day_ist is the observation date in India
- reports is the number of indexed news records
- india_reports is the number filed under India
- responding counts feeds whose latest attempt was successful in the previous hour
- configured is the number of configured feeds
