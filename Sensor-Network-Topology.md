## Wireless Sensor Network

WSNs consist of sensor nodes which are embedded devices that include a sensor, microcontroller or microprocessor, transceiver module, battery and memory. The main purpose of the sensor nodes is to collect environmental data and communicate with other sensor nodes in the network to transmit data. Additionally, depending on the central unit (microcontroller or microprocessor), the sensor node is able to perform data processing operations. WSN is widely used for various purposes such as environmental monitoring, surveillance, climate control, medical telemetry, etc, . WSN main advantages are the following:
 - Cost-effectiveness, one of the advantages of sensor nodes is the fact that they are inexpensive and small in size.
 - Flexibility and scalability, WSNs can be reconfigured with ease. Moreover, some WSNs can be installed with self-configuration options. WSNs provide the opportunity to expand the network without any major negative impacts on the network itself and its costs.
 - Accuracy, the opportunity to use a large number of diverse sensors leads to the coverage of large areas improving the accuracy in data.
Other key features of WSN utilization involve the ability to schedule work of the WSN system, mitigation of human interaction with the system to lower the rate of failures and problems related to human interruption, the ability to function in harsh environments if applicable and necessary.

## Topology and Routing algorithm/protocol

The goal of the communication system was to implement a mesh network structure for sensor nodes. Mesh network has an interlaced structure which means that nodes in the network have many or all connections with other nodes depending on the type of the mesh network. Full mesh is a type where each node is directly connected to other nodes while partial mesh refers to the one where some nodes might have only a few or one connections. Multiple interconnections enable the ability of multihop data transmission where a node in the case of being in a further distance from the destination than the communication range would forward data to another node, an intermediate one, that is in a closer distance to the destination. This scenario would repeat until the data would not reach the desired point. The main advantages of the mesh network topology are redundancy and scalability. Redundancy refers to the ability of a network to work when one of the nodes would fail. In that case the nodes that used the failed one as an intermediate node, would use other nodes that they connected to for data forwarding. This is possible because of multiple interconnections of nodes. The scalability option provided by the mesh structure allows the network to extend by increasing the number of nodes in it without damaging the network itself.
![Mesh network](https://user-images.githubusercontent.com/39553131/80181009-d0032380-8625-11ea-94aa-337e34b68b9b.png)

## References

 - Galar, Diego, and Uday Kumar. EMaintenance: Essential electronic tools for efficiency. Academic Press, 2017.
Martinez, Kirk, Jane K. Hart, and Royan Ong. "Environmental sensor networks." Computer 37, no. 8 (2004): 50-56.
 - Mainwaring, Alan, David Culler, Joseph Polastre, Robert Szewczyk, and John Anderson. "Wireless sensor networks for habitat monitoring." In Proceedings of the 1st ACM international workshop on Wireless sensor networks and applications, pp. 88-97. 2002.
 - Pathan, A-SK, Choong Seon Hong, and Hyung-Woo Lee. "Smartening the environment using wireless sensor networks in a developing country." In 2006 8th International Conference Advanced Communication Technology, vol. 1, pp. 5-pp. IEEE, 2006.

 - Matin, Mohammad Abdul, and M. M. Islam. "Overview of wireless sensor network." Wireless Sensor Networks-Technology and Protocols (2012): 1-3.