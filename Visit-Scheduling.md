## Anthropometry assessment / Growth monitoring visit
### Requirements
- While the app usage started, new phulwaris are getting started. Also new kids get enrolled into existing phulwari.
- Kids can be enrolled at any time. (any day of a month). Supervisor does anthro assessment at the time of enrolment. 
- Phulwari supervisors do anthropometry assessment once every month between 15th to 30th of every month, one phulwari at a time
- There are days fixed by phulwari supervisor when they visit a particular phulwari. e.g Chatua phulwari 17th of every month.
- The gap between 2 subsequent anthro assessment should be as similar as possible for data to be analysable.
- Due to some conditions like supervisor on vacation or Sat/Sun or monsoon, the supervisor may do the visit prior to the scheduled date. This to be restricted to 3 days.
- If a visit cannot be completed phulwari supervisor can cancel the visit, but subsequent visit should get scheduled, unless the kid has been exited out of the program.
 

### Solutioning
**Enrolment**
- A mandatory numeric field is captured in the enrolment asking for day of month for visit, to be used for scheduling visit. E.g. if specified 17, visit will be scheduled on 17th of every month. Let's call this number x.
- When a phulwari supervisor enrols a kid into phulwari program, a growth monitoring visit is scheduled to be done immediately with an overdue window to be 0. 
- When the phulwari supervisor completes the first growth monitoring visit (paired with enrolment), a subsequent visit is scheduled on next x available with an overdue window of 3 days. This can be same month or next month.

**Recurring Growth monitoring visit**
- When the phulwari supervisor completes a regular scheduled growth monitoring visit on or after the scheduled date, a subsequent visit is scheduled to be done on next month from scheduled date with an overdue window of 3 days.

**Early visit scenario**
- When the phulwari supervisor completes a regular scheduled growth monitoring visit, more than 3 days prior to the scheduled date, a visit for the same month is again scheduled.
- When the phulwari supervisor completes a regular scheduled growth monitoring visit, within 3 days prior to the scheduled date, its treated as a regular visit and a visit for next month is scheduled.

**Cancel scenario**
- When a phulwari supervisor cancels a GM visit, the next visit gets scheduled on next x if the enrolment is active.
- When a phulwari supervisor cancels a GM visit, the next visit does not get scheduled if the enrolment is not active (person exited from program)

**Unplanned visit**
- No scheduling happens on completion of unplanned visit.

**Example**:

| Visit Day  of  month | Enrolment date | Scheduled Date | Action                 | Encounter Date | Next visit scheduled date |
|----------------|----------------|----------------|------------------------|----------------|---------------------------|
| 30             | 1-Jan-2018     | 1-Jan-2018     | Visit completion       | 1-Jan-2018     | 30-Jan-2018               |
| 30             | 1-Jan-2018     | 30-Jan-2018    | Visit completion       | 30-Jan-2018    | 2-Mar-2018                |
| 30             | 1-Jan-2018     | 2-Mar-2018     | Visit completion       | 2-Mar-2018     | 30-Mar-2018               |
| 30             | 1-Jan-2018     | 30-Mar-2018    | Early visit completion | 28-Mar-2018    | 30-Apr-2018               |
| 30             | 1-Jan-2018     | 30-Apr-2018    | Early visit completion | 25-Apr-2018    | 30-Apr-2018               |
| 30             | 1-Jan-2018     | 30-Apr-2018    | Cancel visit           | -              | 30-May-2018               |
| 30             | 1-Jan-2018     | 30-May-2018    | Unplanned visit        | 28-May-2018    | No new visit scheduled    |    