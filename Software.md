## Data management architecture
![Data management architecture](https://user-images.githubusercontent.com/39553131/80179552-a3014180-8622-11ea-8a28-e74b064cefb6.png)

### Mosquitto
Mosquitto is a server and client implementations of the MQTT protocol. MQTT is a simple lightweight messaging protocol that is widely used for IoT projects. It is based on the publish/subscribe model. Connection in MQTT is established by MQTT clients and MQTT broker, which might be referred to as a server. MQTT client is any device or program that uses MQTT to interchange messages. MQTT clients can be divided into 2 types: publisher and subscriber. Publishers are the ones who publish messages to the broker and subscribers to those who receive them. One MQTT client can be both publisher and subscriber. A device or program that is in charge of interchanging messages between clients is called MQTT broker. It is a central communication point between clients. Each published message should include topic. Topic serves as a routing information for broker, based on which broker forwards messages to the clients who subscribed to the topic. This model provides simplicity on the client-side allowing them to communicate over topic without any information about other clients. In addition, MQTT provides the 3 levels of Quality and Service (QoS) for reliable delivery of messages. Level 0 means that messages are delivered with no confirmation of reception in response. In level 1 messages can be delivered and acknowledgement of reception is required. Level 2 is a four-way handshake communication technique. Regarding the architecture, the base station of the system publishes all data in Mosquitto and Telegraf has the role of the subscriber receiving these data and storing them in the database.

### Telegraf
Telegraf is a plugin driven agent for gathering and sending metrics. Telegraf supports a collection of over 200 diverse plugins and integrations that can be easily configured and added. The main role of this tool is to collect metrics from various databases, APIs, containers, services and send them to other integrated systems.

### Influxdb
InfluxDB is an open-source TSDB created by InfluxData Inc. and is developed using Go programming language. The data structure of InfluxDB is unique and different from those that other TSDBs use. The format of the data structure is the following, measurement-name tag-set field-set timestamp where:
 - measurement-name is a string and might be referred to as something similar to a SQL table but not the same.
 - tag-set is a key-value pair where value is string which contains metadata about the data.
 - field-set is a key-value pair where value can be int, float, boolean or string which contains the actual measured data.
 - timestamp is a time when the data was measured, where it can be in seconds, milliseconds, microseconds or nanoseconds precision formats.
InfluxDB uses SQL-like syntax language called InfluxQL to write queries. Additionally, it supports and provides APIs and interfaces(HTTP API, etc.), command-line interface and group of client libraries.

### Chronograf/Grafana
Chronograf is a user interface tool for real-time data visualization that uses dashboards. It contains templates that provide easy experience at the beginning of the utilization. It also allows to build dashboards from scratch and customize them at will. In addition, Chronograf offers administrative and security options like dashboard and connection management and authentication controls.
Grafana is an open-source visualization tool developed by Grafana Labs and is widely used with TSDBs like InfluxDB as an altenative to Chronograf. Grafana similarly to Chronograf provides a dashboarding solution for visualising metrics.

### Kapacitor
Kapacitor is a real-time data and metrics processing engine for InfluxDB. It is capable of processing streams and batches of data and has its programming language called TICKscript. Kapacitor is used in order to perform statistical computations, advanced analyses, etc.

## Virtualization
Each component of the data management architecture runs as a separate container with the help of Docker technology. Docker is a virtualization technology that allows to build, run, manage, secure applications by using lightweight and portable containers. Containers are equivalent to the virtual machines however with the main difference being in the way they are virtualized. Containers run at the operating system level while virtual machines (VM) at the hardware level as shown in Figure 12. This difference results in containers being more efficient than hypervisors in terms of system resources utilization because multiple VMs require huge amounts of resources (RAM, CPU, etc.). Another advantage of containers over VMs is that they are easy to create, run, ship, destroy due to them being cheap and lightweight. For those reasons, it was decided to docker technology for creating, running and testing each of the components of the data management part.
![Difference of containers and virtual machines](https://user-images.githubusercontent.com/39553131/80180501-b1e8f380-8624-11ea-9d7a-124e7b1b97f9.png)
Image source[source](https://www.docker.com/resources/what-container)

## References
 -  Light, Roger. "Mosquitto: server and client implementation of the MQTT protocol." Journal of Open Source Software 2, no. 13 (2017): 265.
 - Kodali, Ravi Kishore, and SreeRamya Soratkal. "MQTT based home automation system using ESP8266." In 2016 IEEE Region 10 Humanitarian Technology Conference (R10-HTC), pp. 1-5. IEEE, 2016.
 - InfluxData Inc. “Telegraf.” URL: https://www.influxdata.com/time-series-platform/telegraf/, (2020).
 - InfluxData Inc. “InfluxDB 1.x.”.
 - InfluxData Inc. “Chronograf.” URL: https://www.influxdata.com/time-series-platform/chronograf/, (2020).
 - Grafana Labs. “The analytics platform for all your metrics.” URL: https://grafana.com/grafana/, (2020).
 - InfluxData Inc. “Kapacitor.” URL: https://www.influxdata.com/time-series-platform/kapacitor/, (2020).
 - Merkel, Dirk. "Docker: lightweight linux containers for consistent development and deployment." Linux journal 2014, no. 239 (2014): 2.
