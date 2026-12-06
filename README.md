
# SOC Login Investigation

This project uses fictional sign-in logs to investigate repeated
failed logins followed by a successful sign-in.

## Evidence
Between 9:01 and 9:04 UTC, the a.lee account had four login attempts. The first three were failed attempts. At 9:04 UTC, a sign-in from that same IP, 198.51.100.40, succeeded.
## Findings
The successful sign-in came one minute after the last failed attempt. That pattern warrants a closer look because the log shows the account and source IP, but leaves it unclear who was behind the keyboard. 
## Recommended actions
Ask a.lee whether they recognize the 9:04 UTC sign-in attempt and compare any available device and multifactor authentication records. 
## Customer update
We are reviewing a successful sign-in to your account at 9:04 UTC that followed three unsuccessful attempts. Could you confirm whether you recognize that sign-in?
