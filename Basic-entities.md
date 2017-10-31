Jobs
----

The job record defines the following:

* Job type (see below)
* Queue (see below)
* Sequential number. This is integer number defining the position of job in queue. Jobs with less number are executed first. These numbers are assigned automatically when you put jobs to the queue.
* Job author user name.
* Job creation time.
* Job start time. By default this is null, which means that the job can be executed at any moment. If this is not null, then this job can not be executed until specified time comes. So, for example, you can say "execute this job today at evening".
* Job status. Following statuses exist:
  * New. This is status of job which is just created and waiting for polling process to peek it up. Jobs whose start time has not come yet also have this status.
  * Waiting. Job was picked up by polling process (dispatcher), but is waiting for free worker thread.
  * Processing. Job being processed by worker.
  * Done. Job executed successfully.
  * Failed. Job execution failed.
  * Postponed. This status can be set for new or waiting job manually, if you want to postpone execution for some time. Then you can change status to New again.
* Failed execution try count. 0 means job was not executed yet, or was executed successfully at the first try.
* Host name. If not defined, host name will be taken from queue settings. If not defined there, the job will be executed at localhost.
* List of parameters. Each parameter has name and value.

Related to the job is a list of execution results. Each item stores:

* Job execution finish time.
* Exit code.
* Process stdout text.
* Process stderr text.

Queues
------

Jobs queue defines:

* Name (string identifier).
* Title.
* Enabled flag. You can change this flag manually to (temporary) prevent jobs in the queue to be processed.
* Schedule name (see below).
* Host name. Host on which jobs in this queue should be executed. Specification in the job has priority over specification in the queue. If not defined, job will be executed at localhost.

Hosts
-----

Hosts are described by configuration files under `~/.config/batchd/hosts/name.yaml` or `/etc/batchd/hosts/name.yaml`.

Host configuration file specifies the following:

* `name`: Name of the host (a string identifier within batchd)
* `hostname`: Network hostname (by which the host is accessible through SSH). Note that AWS EC2 host controller will automatically detect actual public DNS name of started EC2 instance when it is possible.
* `controller_id`: ID by which the host is known to the host controller. For example, AWS EC2 instance ID, or docker container ID.
* `public_key`: path to the public SSH key. By default, `~/.ssh/id_rsa.pub` is used.
* `private_key`: path to the private SSH key. By default, `~/.ssh/id_rsa` is used.
* `passphrase`: Passphrase for private SSH key. By default empty passphrase is used.
* `username`: SSH user name
* `port`: SSH port. By default 22.
* `max_jobs`: maximum number of jobs that this host can execute in parallel. If not defined, it means no restriction. This can be overruled in job type settings.
* `controller`: name of host controller which controls this host. This should be a name of config file under `~/.config/batchd/controllers/` directory, without extension. If not defined, it is assumed that the host is not to be controlled by batchd (no automatic start and stop). Please refer to [[Host management|Host-management]] page for description of controllers configuration.
* `startup_time`: time, in seconds, which is required for host startup procedures to finish. After host is started, usually it takes some time to start all required daemons and so on. Default value is 5 seconds.
* `shutdown_timeout`: Only shut this host down if it is not used for specified period of time (in seconds). This is used to do not shutdown and start hosts too frequently. Default value is 5 minutes.
* `input_directory`: Directory (on the host) for input files. Default value is `"."`.
* `output_directory`: Directory (on the host) for output files. Default value is `"."`.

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
