This is the master catalog of plugins for snap. The plugins in this list may be written by multiple sources. Please examine the license and documentation of each plugin for more information.

## Maintained plugins

### Intel

| Name  | Type  | Description | Link |
| :------------ |:---------------:| :-----:| :--:|
| Facter | Collector | Collects from Facter | [snap-plugin-collector-facter](https://github.com/intelsdi-x/snap-plugin-collector-facter) |
| PCM | Collector | Collects from PCM.x | [snap-plugin-collector-pcm](https://github.com/intelsdi-x/snap-plugin-collector-pcm)|
| Perfevents | Collector | Collects perfevents from Linux | [snap-plugin-collector-perfevents](https://github.com/intelsdi-x/snap-plugin-collector-perfevents)|
| PSUtil | Collector | Collects from psutil | [snap-plugin-collector-psutil](https://github.com/intelsdi-x/snap-plugin-collector-psutil) |
| SMART | Collector | Collects SMART metrics from Intel SSDs | [snap-plugin-collector-smart](https://github.com/intelsdi-x/snap-plugin-collector-smart) |
| Movingaverage | Processor | Processes data and outputs movingaverage | [snap-plugin-processor-movingaverage](https://github.com/intelsdi-x/snap-plugin-processor-movingaverage) |
| HANA | Publisher | Writes to SAP HANA Database | [snap-plugin-publisher-hana](https://github.com/intelsdi-x/snap-plugin-publisher-hana) | 
| InfluxDB | Publisher | Writes to Influx Database | [snap-plugin-publisher-influxdb](https://github.com/intelsdi-x/snap-plugin-publisher-influxdb) |
| Kafka | Publisher | Writs to Kafka messaging system | [snap-plugin-publisher-kafka](https://github.com/intelsdi-x/snap-plugin-publisher-kafka) |
| MySQL | Publisher | Writes to MySQL Database | [snap-plugin-publisher-mysql](https://github.com/intelsdi-x/snap-plugin-publisher-mysql) |
| OpenTSDB | Publisher | Writes to Opentsdb Database | [snap-plugin-publisher-opentsdb](https://github.com/intelsdi-x/snap-plugin-publisher-opentsdb) |
| PostgreSQL | Publisher | Writes to PostgreSQL Database | [snap-plugin-publisher-postgresql](https://github.com/intelsdi-x/snap-plugin-publisher-postgresql) |
| RabbitMQ | Publisher | Writes to RabbitMQ | [snap-plugin-publisher-rabbitmq](https://github.com/intelsdi-x/snap-plugin-publisher-rabbitmq) |
| Riemann | Publisher | Writes to Riemann monitoring system | [snap-plugin-publisher-riemann](https://github.com/intelsdi-x/snap-plugin-publisher-riemann) |
| OSv | Collector | Collect from OSv |  [snap-plugin-collector-osv](https://github.com/intelsdi-x/snap-plugin-collector-osv)|
| Libvirt | Collector | Collect from libvirt | [snap-plugin-collector-libvirt](https://github.com/intelsdi-x/snap-plugin-collector-libvirt) |
### Third-party

TBD

## Committed plugins
These plugins are in planned/active development. This list is useful if you want to reach out and contribute to the development.

| Name  | Type  | Description | Link | Authors |
| :------------ |:---------------:| :-----:| :--: | :--:|
| EMON | Collector | Collect data from EMON | -| lukasz.mroz@intel.com |
| IPMI | Collector | Collects NM data using IPMI | [snap-plugin-collector-ipmi](https://github.com/intelsdi-x/snap-plugin-collector-ipmi) | lukasz.mroz@intel.com <br/> matyjasek.patryk@intel.com |
| Ceph | Collector | Collect from Ceph | [snap-plugin-collector-ceph](https://github.com/intelsdi-x/snap-plugin-collector-ceph) | izabella.raulin@intel.com |
| SMART SSD | Collector | Collect SMART SSDs | [snap-plugin-collector-smart](https://github.com/intelsdi-x/snap-plugin-collector-smart) | lukasz.mroz@intel.com |
| Perf events| Collector | HW perf events | -| andrzej.kuriata@intel.com |
| Nova | Collector | Collect from Nova/Libvirt | -| marcin.spoczynski@intel.com |
| Open vSwitch | Collector | Collect Open vSwitch performance data | -| marcin.spoczynski@intel.com |
| Anomaly Detection Tukey | Processor | Anomaly Detection Tukey | [snap-plugin-processor-anomalydetection-tukey](https://github.com/intelsdi-x/snap-plugin-processor-anomalydetection-tukey)| marcin.spoczynski@intel.com |
## Wish List
This is a wish list of plugins for snap. If you see one here and want to start on it please let us know.
#### Collector

- CollectD native
- Prometheus
- PCM (native)
- Snap App Endpoint (needs event spec)
- Intel NIC
- Intel SSD
- Kubernetes Minion
- Mesos Slave
- Mesos Master

#### Processor

- Caffe
- Oslo

#### Publisher

- 0MQ
- ActiveMQ
- SQLite
- Ceilometer (possibly just OSLO proc + RMQ)