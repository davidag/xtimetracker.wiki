[[_TOC_]]


## General considerations

Most of the command options can be automatically enabled/disabled in the configuration of watson. This allows you to easily customize tt to the way you use it.

## Synopsis

    watson 

## Tracking time

### start

The `start` command allows to start tracking time of a project with an optional number of tags associated.

    watson start [options] project [+tag...]

Options:
* `-g/-G`: Leave (-g) or not (-G) a gap between the previous frame and the new one. Default: Leave gap.
* `-s/-S`: Stop (-s) or not (-S) an already tracked project. Default: Stop.
* `-r`: Restart last frame or project frame (if a project was provided). Default: False.
* `-c`: Confirm new project creation. Default: False.
* `-b`: Confirm new tag creation. Default: False.

### stop

The `stop` command stops the tracking in course setting the final time to the current date, unless the `--at` option is provided.

    watson stop [options]

Options:
* `--at datetime`: Set the date and time to stop the current tracked project.

### cancel

The `cancel` command cancels the tracking in course.

    watson cancel

### status

The `status` command shows the currently tracked project, tags and elapsed time.

    watson status [options]

Options:
* `-p`: output only the project
* `-t`: output only the tags
* `-e`: output only the elapsed time

### add

The `add` command allows to add time to a project that was not tracked live.

    watson add [options] [+tag...]

Options:
* `-f datetime`: Date and time of start of tracked project (required).
* `-t datetime`: Date and time of end of tracked project (required).
* `-c`: Confirm new project creation. Default: False.
* `-b`: Confirm new tag creation. Default: False.

## Reporting tracked data

### log

The `log` command shows each timespan tracked in a given interval (by default, the last 7 days).

    watson log [options]

Options:

    -c, --current / -C, --no-current
                                  (Don't) include currently running frame in
                                  output.
    
    -f, --from DATETIME             Log start date. Default: 7 days ago.
    -t, --to DATETIME               Log stop date (inclusive). Default:
                                   tomorrow.
    
    -y, --year                      Report current year.
    -m, --month                     Report current month.
    -w, --week                      Report current week.
    -d, --day                       Report current day.
    -u, --full                      Report full interval.
    -p, --project TEXT              Include project in the report and exclude
                                    all others. It can be used multiple times.
    
    -P, --exclude-project TEXT      Exclude project from the report. It can be
                                    used multiple times.
    
    -A, --exclude-tag TEXT          Include only frames with the given tag. It
                                    can be used multiple times.

    -a, --tag TEXT                  Exclude tag from the report. It can be used
                                    multiple times.
    
    -j, --json                      Format output in JSON instead of plain text
    -s, --csv                       Format output in CSV instead of plain text
    -g, --pager / -G, --no-pager    (Don't) view output through a pager.

### aggregate

The `aggregate` command shows a report of time spent on each project aggregated by day. By default, the time span is the last 7 days.

Options:

    -c, --current / -C, --no-current
                                    (Don't) include currently running frame in
                                    report.

    -f, --from DATETIME             Report start date. Default: 7 days ago.
    -t, --to DATETIME               Report stop date (inclusive). Default:
                                    tomorrow.

    -p, --project TEXT              Include project in the report and exclude
                                    all others.It can be used multiple times.

    -P, --exclude-project TEXT      Exclude project from the report. It can be
                                    used multiple times.

    -a, --tag TEXT                  Reports activity only for frames containing
                                    the given tag. It can be used multiple
                                    times.

    -A, --exclude-tag TEXT          Reports activity for all tags but the given
                                    ones. It can be used multiple times.

    -j, --json                      Format output in JSON instead of plain text
    -s, --csv                       Format output in CSV instead of plain text
    -g, --pager / -G, --no-pager    (Don't) view output through a pager.

### report

The `report` command shows a report of time spent on each project and tag, during the given time interval (by default, the last 7 days).

    watson report [options]

Options:

    -c, --current / -C, --no-current
                                    (Don't) include currently running frame in
                                    report.

    -f, --from DATETIME             Report start date. Default: 7 days ago.
    -t, --to DATETIME               Report stop date (inclusive). Default:
                                    tomorrow.

    -y, --year                      Report current year.
    -m, --month                     Report current month.
    -w, --week                      Report current week.
    -d, --day                       Report current day.
    -u, --full                      Report full interval.
    -p, --project TEXT              Include project in the report and exclude
                                    all others. It can be used multiple times.

    -P, --exclude-project TEXT      Exclude project from the report. It can be
                                    used multiple times.

    -a, --tag TEXT                  Include only frames with the given tag. It
                                    can be used multiple times.

    -A, --exclude-tag TEXT          Exclude tag from the report. It can be used
                                    multiple times.

    -j, --json                      Output JSON format.
    -s, --csv                       Output CSV format.
    -g, --pager / -G, --no-pager    (Don't) view output through a pager.
    --help                          Show this message and exit.

### projects

The `projects` command prints a list of all tracked projects, or, if tags are provided, only those matching all the given tags.

    watson projects [tags]

Notes:
* Tags are separated by white-space.

### tags

The `tags` command prints a list of all tracked tags, or, if projects are provided, only those matching all the given projects.

    watson tags [projects]

Notes:
* Projects are separated by white-space.

### frames

## Editing tracked data

### edit

### remove

### rename