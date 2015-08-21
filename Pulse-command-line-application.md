The Pulse command line application (pulsectl) is designed for interacting with local or remote running Pulse daemon (pulsed) instances through the pulsed rest api.

## Using pulsectl

```
./pulsectl metric list
./pulsectl task list
./pulsectl task start 1
./pulsectl task export 5
./pulsectl plugin list
./pulsectl plugin load /path/to/plugin/foo
./pulsectl plugin unload --plugin-type collector --plugin-name foo --plugin-version 1
```

## pulsectl options

--url, -u - Url for the pulsed instance to connect to. (**default: http://localhost:8181**)

--help, -h - Print the usage for pulsectl

--version, -v - Print the version of pulsectl

## pulsectl commands

### task

task create - Create task from either a task manifest or a workflow manifest. The task or workflow manifest can be in either yaml or json format. (_**Add more details here on task create options**_)

task list - List all current tasks loaded in the pulsed instance

task start (task_id) - Start the task specified by task_id

task stop (task_id) - Stop the task specified by task_id

task remove (task_id) - Remove the task specified by task_id from the pulsed instance

task export (task_id) - Export the task specified by task_id in json string format

task watch (task_id) - Streams the metrics collected by the task to stdout

### metric

metric list - Display metrics known by the pulsed instance

### plugin

plugin list - List plugins loaded in the pulsed instance

plugin list --running - Display only running plugins in the pulsed instance

plugin load (path) - Load plugin specified by path

plugin unload - Unload the plugin specified by the command options
* --plugin-type, -t - type of plugin to unload
* --plugin-name, -n - name of plugin to unload
* --version, -v - Version of plugin to unload