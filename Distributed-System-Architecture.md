Architecture of distributed system is always consistent, but relationships between Servant nodes depends on number of Servant nodes in the system. Every Servant node that connects to the distributed network gets is unique ID that represents his position in distributed network. 

Every Servant node has the list of his successive nodes and Servant node can directly communicate with his successive Servant nodes. Every Servant node has direct link with his first successive node (with node that has id=currentNodeID + 1) and additional direct links, that are used as shortcut links, that are further in the distributed system. Number of shortcut links depends on current number of Servant nodes that are in distributed system, every Servant node has shortcut links with (N+2)^l mod n Servant nodes, where n is total number of Servant nodes in distributed network. Number l is from interval of [0,…,N].



## Connecting Servant nodes in distributed network
Messages that are used to connect Servant node in to distributed network:
* HAIL
* NEW
* QUIT
* NewNodeMessage
* WelcomeMessage
* UpdateMessage


### HAIL Message
If Servant node wants to connect to distributed network, node first need to send HAIL message to Bootstrap node. Format of HAIL message is:

     HAIL\n
     newServentIP\n
     newServentPort\n


Example of HAIL message:
     HAIL\n
     127.0.0.1\n
     1200\n

When Bootsrap node receives HAIL message, then bootstrap node has to return IP address and port number of first and last Servent node in distributed network. Depending on number of Servent nodes in distributed network HAIL response should look:

     lastServentIpAddress:lastServentPort\n
     firstServentIpAddress:first ServentPort\n


If Servent node that wants to connect to distributed network is first Servent node in distributed network, then Bootstrap node respond with HAIL response like:

     -1\n
     -1\n

If Servent node that wants to connect to distributed network is not first Servent node in distributed network, then Bootsrap node respond HAIL response like:

     127.0.0.1:1201
     127.0.0.1:1210


### NewNodeMessage
When Servent node that wants to join distributed network receives HAIL response from Bootstrap node, then Servent node has to send NewNodeMessage to the last Servent node that was connected to distributed network. Information of last connected Servent node is provided in HAIL Message response. Servent node should put lastServentIpAddress:lastServentPort properties in NewNodeMessage and send to last connected Servent node. When last connected Servent node receives NewNodeMessage, then that Servent node has to assign new serventID for Servent node that wants to connect to distributed network. Servent ID of newly connected Servent node should be (newServentNodeID = lastServentNodeID + 1). Servent node that received NewNodeMessage sends back NewNodeMessage response that contains newServentID. And now newly connected Servent node becomes last connected Servent node.



### WelcomeMessage
As response to NewNodeMessage new serventID is assigned for Servent node that wants to join to distributed network. WelcomeMessage is sent as response to NewNodeMessage to Servent node that wants to join to distributed network as approval that he is able to join to distributed network. In WelcomeMessage new Servent node gets his serventID. New Servent node is not part of distributed network yet as he is not aware of other Servent nodes in distributed network. 

When new Servent nodes receives WelcomeMessage then he sets the last Servent node in the distributed network as his predecessor. And for his first successor, node sets the first Servent node in distributed network.

Then new Servent node sends NewMessage to Bootstrap node, to inform him that new Servent node has approval to join distributed network. When Bootstrap node receives NewMessage, he adds new Servent node in active Servent nodes list.

Then new Servent node sends UpdateMessage to his first successor in order to get information about other Servant nodes in distributed network and information about active jobs in network.










