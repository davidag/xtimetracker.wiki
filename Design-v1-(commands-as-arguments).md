[[_TOC_]]

## Tracking time

### start

The `start` command allows to start tracking time of an activity with an optional number of tags associated.

    tt start [-rs] activity [+tag...]

Options:
- `-r`: restart the last tracked activity, including its tags.
- `-s`: stretch start date to continue right after the previous tracked activity. Default: `config.autostretch_on_start`

Notes:
- If there is a tracking in progress, it is automatically stopped and a new one starts (unless both activity and tags are identical).
- The start time will always be the current time.
- Tags and activity names are always created if they don't exist.
- Auto-stretching is applied if the elapsed time between now and the end of the previous activity is less than `config.autostretch_max_elapsed_secs` seconds. Otherwise, the flag will have no effect and the current time will be used as start date.

Improvements:
- Allow to specify when was the activity started (e.g. "tt start @ 12am activity", "tt start 11am activity", "tt start 30min ago an-activity").
- `-c`: continue last tracked activity (ie. resets its end date).

### stop

The `stop` command stops the tracking in course setting the final time to the current time.

    tt stop [-c]

Options:
- `-c`: Cancel current activity monitoring.

Improvements:
- Allow to specify when was the activity ended (e.g. "tt stop @ 12am", "tt stop 11am", "tt stop 30min ago").

### add

The `add` command allows to add time to an activity that was not tracked live.

    tt add -f start [-t end] activity [+tag...]

Notes:
* If end is not provided, the current time is assumed.

## Reporting tracked data

### report

Options/filters:
* `-a`: one or more activities to include in the report.
* `-t`: one or more tags to include in the report.
* `-f`: output format.
* `-g`: aggregate output by: nothing, day, week, month, year. Default: config.report.aggregate (day).
* `-i`: interval of time. Default: config.report.interval.

Examples:
    tt report -i april
    tt report -i april:may
    tt report -i 2019
    tt report -i w14
    tt report -i w12:w13
    tt report -i 2019-02:2010-12-24

## Editing tracked data

### edit

* Edit today trackings (including the one in progress)
    tt edit
* Edit yesterday trackings
    tt edit yesterday
* Edit this week trackings
    tt edit week
* Edit this month trackings
    tt edit month
