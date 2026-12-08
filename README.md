# Deciorva

**Production 2.2.0** · Build `judge-a15dc9215375cfad`

Deciorva helps teams compare ways to deliver work when deadlines, capacity or evidence change. Open the decision workspace in Jira to compare the choices, see which conditions each one meets and save the discussion for review.

[Install through Atlassian](https://developer.atlassian.com/console/install/ad2f191b-2c9e-4ed7-88f8-9e6ba5a22864?signature=AYABeIohrGIptBLazFPfOPWa%2FKwAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBxLjCBWGB2ykUWizNSNTieQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDPqh17N8pVVKuIWQfwIBEIA7cxEUxBx5vlozOONrNysc4rPyxs%2BL9YMOfyg5TZQQnYjy6JiEL9%2BNGkToXwThanochqyS6PRmqfvTVzsAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHQDnGKU8pfwDude%2FNo8a1%2FAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMf5TAfSPU4gVIuTc8AgEQgDt8O3XdpMXJIGLn%2BN5xnGx3Ba1ZjbBhX4cRj5XGFZOU2IlJ%2BCR24Nyjmf2vE9y0YSk%2B4n4g06UhzygILwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAUDEf%2B6ckd0sO%2F87TB9Xv84AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzr4Zb0Jp0d7gdQHZUCARCAO5T6mZk0WhzIum06heY8CvFuALBREC1Olra9GmwyS2wKnDQinmTKKnI13zP6STLYZ%2BD%2FjBTi4LzDJgLqAgAAAAAMAAAQAAAAAAAAAAAAAAAAAEf7wJtJ2mt7oP0Cu36nKd7%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKUoDkFapNLaUA6VcXTCDckv%2BfVKjSA8Pt3mQQXkT9%2FwVmaQmWOq1eBKfllaNwe06nUW%2F%2BMvaiRkVlcHdTdqILKsGo%3D&product=jira&product=confluence) · [User guide — start here](USER_GUIDE.md) · [Testing instructions](TESTING_INSTRUCTIONS.md) · [Privacy](PRIVACY.md) · [Support](SUPPORT.md)

## Compare choices as a deadline changes

Open **Jira → Apps → Your apps → Deciorva**. Start with **Demo data**, a 10-day deadline and 6 capacity units. Open **Full comparison (3 choices)**.

| Choice | Estimated planning days | Required capacity |
| --- | ---: | ---: |
| Standard handoff | 8 | 3 |
| Parallel review | 4 | 5 |
| Specialist support | 2 | 8 |

With the default preference, Standard handoff is preferred at 10 days. At 5 days, only Parallel review fits. At 3 days with 6 available units, none fits. Extending the target from 3 to 4 days makes Parallel review feasible. Keeping the 3-day target and increasing available capacity from 6 to 8 makes Specialist support feasible. Specialist support requires 3 more units than Parallel review.

Edit a condition to see what changed in the comparison. Demo numbers are synthetic estimates. Missing evidence remains unknown and is never filled with zero. Deciorva saves discussions for review. People remain responsible for approval and execution.

## Review the evidence and keep the discussion

Jira is required. A site administrator can connect Confluence during installation or later. **Connected sources** can read an authorized Jira issue and Confluence page within the current user's access. **Sources and evidence** distinguishes source facts, assumptions and estimates. The app leaves Jira and Confluence records unchanged.

Open **All history** to review a saved discussion. Use its complete reference to read the same earlier version in Jira, the Deciorva Rovo agent and an authorized external Atlassian MCP client. External access depends on site services, permissions and client readiness.

Continuing from a saved version opens an unsaved trial. Only eligible Demo data continuation drafts based on an already saved demo version, with no external source binding, can be restored by explicit choice in the same browser session, account and workspace within 30 minutes of the last eligible edit. Connected-sources drafts and fresh drafts without an eligible saved basis are not covered. [Draft recovery and its limits](TESTING_INSTRUCTIONS.md#recover-an-unsaved-trial)

[Project video](https://youtu.be/1923ZtZlCrE)

**Developer:** Jason Lin · **Contact:** jl8940548@gmail.com

This repository provides contest documentation. Application source code has not been published here. An explicit license would be required to reuse, modify or distribute that source. [Support](SUPPORT.md)
