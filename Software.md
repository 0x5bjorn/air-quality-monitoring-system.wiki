## Data management architecture
![Data management architecture](https://user-images.githubusercontent.com/39553131/80179552-a3014180-8622-11ea-8a28-e74b064cefb6.png)
### Telegraf

Telegraf is a plugin driven agent for gathering and sending metrics. Telegraf supports a collection of over 200 diverse plugins and integrations that can be easily configured and added. The main role of this tool is to collect metrics from various databases, APIs, containers, services and send them to other integrated systems.

### Influxdb

InfluxDB is an open-source TSDB created by InfluxData Inc. and is developed using Go programming language. The data structure of InfluxDB is unique and different from those that other TSDBs use. The format of the data structure is the following, measurement-name tag-set field-set timestamp where:
 - measurement-name is a string and might be referred to as something similar to a SQL table but not the same.
 - tag-set is a key-value pair where value is string which contains metadata about the data.
 - field-set is a key-value pair where value can be int, float, boolean or string which contains the actual measured data.
 - timestamp is a time when the data was measured, where it can be in seconds, milliseconds, microseconds or nanoseconds precision formats.
InfluxDB uses SQL-like syntax language called InfluxQL to write queries. Additionally, it supports and provides APIs and interfaces(HTTP API, etc.), command-line interface and group of client libraries.

### Grafana/Chronograf

Chronograf is a user interface tool for real-time data visualization that uses dashboards. It contains templates that provide easy experience at the beginning of the utilization. It also allows to build dashboards from scratch and customize them at will. In addition, Chronograf offers administrative and security options like dashboard and connection management and authentication controls.


### Kapacitor

## References