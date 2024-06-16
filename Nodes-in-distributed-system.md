Two types of nodes exists in distributed system:
* Bootstrap node
* Servant node

## Bootstrap node
There is only one bootstrap node in the distributed system. Bootstrap node is used to support new Servant nodes to connect to the distributed network. Communication between Bootstrap node and Servant nodes are minimal and they communicate with each other only when Servant node has to join or leave distributed network. Bootstrap node don’t know the architecture of distributed and the way Servant nodes communicate with each other. Bootstrap node has to be always online in order to support new Servant node to join or leave distributed network.

### Bootstrap node configuration
To function properly we need to supply configuration file to Bootstrap node. Configuration file path should be passed as argument in command-line during startup of Bootstrap node. Configuration parameters in configuration file:


* bs.ip = ip address of Bootstrap node.
* bs.port = port number of Bootstrap node.


