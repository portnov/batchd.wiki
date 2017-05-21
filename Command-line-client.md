The most powerful of batchd clients for now is the command-line (CLI) client, called `batch`. The synopsis of its usage is:

    batch - the batchd toolset command-line client program

    Usage: batch [-M|--manager-url URL] [-U|--username NAME]
                 [-P|--password PASSWORD] COMMAND
      operate on batch jobs, queues, schedules etc.

    Available options:
      -M,--manager-url URL     batchd manager API URL
      -U,--username NAME       batchd user name
      -P,--password PASSWORD   batchd user password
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


