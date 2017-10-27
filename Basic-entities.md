Job types
---------
The job type describes how to execute jobs of specific kind:

* Shell command to be run. ${}-syntax can be used for parameters substitution.
* Types of job parameters. The following types are supported for now:
  * String - just a string.
  * InputFile - the parameter represents a path to file which should be used as
    input. If the job is run on the remote host, then before command execution
    all files specified in InputFile-parameters are copied from the host where
    batchd dispatcher is running to the remote host (via SCP protocol).
  * OutputFile - the parameter represents a path to file which should be used
    as output. If the job is run on the remote host, then after command
    execution all files specified in OutputFile-parameters are copied from the
    remote host to the host where batchd dispatcher is running (via SCP protocol).
* on_fail option specifies what should dispatcher do if command execution
  failed. The following options are available:
  * continue - the job will be marked as failed and dispatcher will just
    proceed with other jobs.
  * retry:
    * {when: now, count: n}: the job will be marked as new and will be left in
      the beginning of the queue; so dispatcher will retry execution of this
      job in short time. Maximum number of retries is specified in `count'
      parameter; default maximum is 1.
    * {when: later, count: n}: simillar to previous, but the job will be moved
      to the end of the queue; so dispatcher will retry execution of this job
      after all previous jobs are finished.

Schedules
---------
The schedule describes time periods when jobs can be executed. There are two
options of how to specify periods:

* Specify time of day period; for example, time: [{"begin": "08:00:00", "end":
  "19:00:00"}]. It is possible to specify several periods. If no periods are
  specified, it is treated as "any time of day".
* Specify week days; for example, weekdays: ["Saturday", "Sunday"]. If no week
  days are specified, it is treated as "any week day".
