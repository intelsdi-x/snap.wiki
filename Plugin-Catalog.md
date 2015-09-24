This is the master catalog of plugins for Pulse. The plugins in this list may be written by multiple sources. Please examine the license and documentation of each plugin for more information.

## Maintained plugins

### Intel

| Name  | Type  | Description | Link |
| :------------ |:---------------:| :-----:| :--:|
| Influx | Publisher | Writes to Influx Database | [pulse-plugin-publisher-influxdb](https://github.com/intelsdi-x/pulse-plugin-publisher-influxdb) |
| Opentsdb | Publisher | Writes to Opentsdb Database | [pulse-plugin-publisher-opentsdb](https://github.com/intelsdi-x/pulse-plugin-publisher-opentsdb) |

### Third-party

TBD

## Committed plugins
These plugins are in planned/active development. This list is useful if you want to reach out and contribute to the development.

| Name  | Type  | Description | Link | Authors |
| :------------ |:---------------:| :-----:| :--: | :--:|
| Ceph | Collector | Collect from Ceph | - | izabella.raulin@intel.com |
| SMART SSD | Collector | Collect SMART SSDs | - | lukasz.mroz@intel.com |
| Perf events| Collector | HW perf events | -| andrzej.kuriata@intel.com |
| Libvirt | Collector | Collect from libvirt | -| marcin.spoczynski@intel.com |
| PostgreSQL | Publisher | Publish to PostgreSQL | -| marcin.spoczynski@intel.com |
| Nova | Collector | Collect from Nova/Libvirt | -| marcin.spoczynski@intel.com |


## Wish List
This is a wish list of plugins for Pulse. If you see one here and want to start on it please let us know.
#### Collector

- CollectD native
- Prometheus
- PCM (native)
- Pulse App Endpoint (needs event spec)
- Intel NIC
- Intel SSD
- Ceph
- Kubernetes Minion
- Mesos Slave
- Mesos Master
- OpenStack Nova

#### Processor

- Caffe
- Oslo

#### Publisher

- 0MQ
- ActiveMQ
- MySQL
- Postgres
- SQLite
- Ceilometer (possibly just OSLO proc + RMQ)