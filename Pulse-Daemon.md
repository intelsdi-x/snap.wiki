# pulsed
The Pulse daemon (pulsed) is a modular application that consists of a control module, a scheduler module, and a rest api. The control module is responsible for loading and unloading plugins, managing loaded plugins, and maintaining an available pool of running plugins for running tasks. The scheduler module is responsible for running the workflows in created tasks per the schedule stated. The rest api provides an interface for loading and unloading plugins, creating and removing tasks, starting and stopping tasks, and listing metrics available for collection.

## Running pulsed

```
./pulsed
```

## Command line options for pulsed

--api-port, -p - This setting configures the REST API port (**default: 8181**)

--auto-discover, -a - Path for plugins to autoload into pulsed on start.

--disable-api, -d - This setting will disable the REST API for pulsed.

--help, -h - Prints the command line options for pulsed

--log-level, -l - Set the log level for pulsed logging (**default: 3 (warning)**) Valid levels are 1 (Debug), 2 (Info), 3 (Warning), 4 (Error), 5 (Fatal)

--log-path, -o - Path to store log files for pulsed (**default: log to stdout**)

--max-procs, -c - This setting configures GOMAXPROCS runtime setting for pulsed (**default: 1**). This flag will also be set if an env variable named GOMAXPROCS is set but the flag on the command line is not passed. Setting the flag on the command line will override the env variable GOMAXPROCS. The max number of CPUs allowed to be set either through the env variable or the command line flag equals the max number of CPUs in the system.

--version, -v - Prints the version of pulsed

## Components

[Plugin Control](https://github.com/intelsdi-x/pulse/wiki/Plugin-Control)