General description
-------------------

The most powerful of batchd clients for now is the command-line (CLI) client, called `batch`. The synopsis of its usage is:

    Usage: batch [-M|--manager-url URL] [-U|--username NAME]
                 [-P|--password PASSWORD] ([-d|--debug] | [-v|--verbose] |
                 [-q|--quiet]) COMMAND
      operate on batch jobs, queues, schedules etc.

    Available options:
      -M,--manager-url URL     batchd manager API URL
      -U,--username NAME       batchd user name
      -P,--password PASSWORD   batchd user password
      -d,--debug               enable client debug output
      -v,--verbose             be verbose
      -q,--quiet               be quiet
      -h,--help                Show this help text

    Available commands:
      enqueue                  put a new job into queue
      ls                       list queues or jobs
      job                      update or delete jobs
      queue                    create, update or delete queues
      schedule                 create, update or delete schedules
      type                     view job types
      stats                    print statistics on queue or on all jobs
      user                     create, update or delete users
      grant                    create, update or delete user permissions
      shell                    run interactive shell

Interactive shell
-----------------

Command-line client has simple interactive shell. It can be useful if you use authentication by password, and do not want to enter password each time for series of command.
In the interactive shell, syntax of command line is identical to the syntax of client's self command-line. For example, following series of command:

    $ batch shell
    batch> ls
    batch> enqueue -q test ls

is identical to the following one:

    $ batch ls
    $ batch enqueue -q test ls

Enqueue
-------

    Usage: batch enqueue [-q|--queue QUEUE] [-t|--type TYPE] [-h|--host HOST]
                         [--at|--start YYYY-MM-DD HH:MM:SS] [COMMAND]
                         [-p|--parameter NAME=VALUE]
      put a new job into queue

    Available options:
      -q,--queue QUEUE         queue name
      -t,--type TYPE           job type name
      -h,--host HOST           worker host name
      --at,--start YYYY-MM-DD HH:MM:SS
                               set job start time
      -p,--parameter NAME=VALUE
                               job parameters specified by name
      -h,--help                Show this help text

Ls
--

If the queue is not specified, this command shows a list of queues. If queue is specified, this shows list of jobs in queue.

    Usage: batch ls ([-s|--status STATUS] | [-a|--all]) [QUEUE]
      list queues or jobs

    Available options:
      -s,--status STATUS       list only jobs of specified status
      -a,--all                 synonym for --status=all
      QUEUE                    queue to list
      -h,--help                Show this help text