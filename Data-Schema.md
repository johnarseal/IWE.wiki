The data is fetched from Bugzilla dump

We process it to the following schema

+--------------+------------------+------+-----+--------------------------+
| Field        | Type             | Null | Key | Example                  |
+--------------+------------------+------+-----+--------------------------+
| pk           | int(10) unsigned | NO   | PRI | Primary Key              |
| bugId        | int(10) unsigned | NO   | UNI |                          |
| transition   | varchar(80)      | NO   |     | UNCONFIRMED NEW RESOLVED |
| ts0          | datetime         | YES  |     |1999-01-01 (report time)  |
| ts1          | datetime         | YES  |     |                          |
| ts2          | datetime         | YES  |     |                          |
| ts3          | datetime         | YES  |     |                          |
| ts4          | datetime         | YES  |     |                          |
| ts5          | datetime         | YES  |     |                          |
| bug_severity | varchar(64)      | NO   | MUL |                          |
| priority     | varchar(64)      | NO   | MUL |                          |
| resolution   | varchar(64)      | NO   | MUL |                          |
| product      | varchar(64)      | NO   | MUL |                          |
| resolve_time | datetime         | YES  |     |                          |
| component    | varchar(64)      | YES  | MUL |                          |

The transition field has at most 6 statuses. We filter issues that experienced prolonged status sequence. Issues that have at most 6 statuses cover over 95% issues overall.
