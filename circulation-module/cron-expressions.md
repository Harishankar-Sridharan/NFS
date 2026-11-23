---
description: Syntax and examples of the cron expressions used by Circulation.
---

# Cron expressions

Cron expressions (`cron-periodicity`) follow the syntax of the Quartz library: 6 required fields and 1 optional field, separated by spaces.

## Fields of a cron expression

| Field | Values | Special characters |
| --- | --- | --- |
| Seconds | 0-59 | `, - * /` |
| Minutes | 0-59 | `, - * /` |
| Hours | 0-23 | `, - * /` |
| Day of the month | 1-31 | `, - * ? / L W` |
| Month | 1-12 or JAN-DEC | `, - * /` |
| Day of the week | 1-7 or SUN-SAT (1 = Sunday) | `, - * ? / L #` |
| Year (optional) | 1970-2099 | `, - * /` |

## Special characters

| Character | Meaning |
| --- | --- |
| `*` | All values. |
| `?` | No specific value (day of the month or day of the week: one of the two must be `?`). |
| `-` | Range: `10-12` = 10, 11, and 12. |
| `,` | List: `MON,WED,FRI`. |
| `/` | Step: `0/15` in the seconds field = 0, 15, 30, 45. |
| `L` | Last: last day of the month, or `6L` = last Friday of the month. |
| `W` | Nearest weekday: `15W`. |
| `#` | Nth day of the month: `6#3` = third Friday. |

## Examples

| Expression | Trigger |
| --- | --- |
| `0/10 * * * * ?` | Every 10 seconds |
| `0 0/5 * * * ?` | Every 5 minutes |
| `0 0 12 * * ?` | Every day at noon |
| `0 30 21 ? * *` | Every day at 9:30 PM |
| `0 15 10 ? * MON-FRI` | Monday to Friday at 10:15 AM |
| `0 0/30 8-18 ? * MON-FRI` | Every 30 minutes from 8:00 AM to 6:30 PM, Monday to Friday |
| `0 0 6 L * ?` | On the last day of each month at 6:00 AM |
| `0 15 10 ? * 6#3` | On the third Friday of the month at 10:15 AM |

{% hint style="warning" %}
Avoid scheduling processing between midnight and 1:00 AM: the daylight saving time change can skip or repeat it.
{% endhint %}
