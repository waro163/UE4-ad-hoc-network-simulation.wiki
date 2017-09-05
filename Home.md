Welcome to the UE4-ad-hoc-network-simulation wiki!
This document is UE4 mesh network simulation instruction manual.
## Game State
First, we can change the mesh network parameter in the game state, in this foler .. \Content\TopDownBP\Blueprints\TopDownGameState, in this file, all the actor can call the game state, so sending function interface and configure parameter is here
Choose the total node numbers of the simulation network, range of node transmission, and period time that main node request nodes and ect..
Also all the send message function be putted in here, those functions all be realized by blueprint Event dispatcher.
### Variables:
	TotalNodesNum: total nodes number
	TransRange: the range of node transmission
	PollingPeriod: the period that main node request the normal node
	MainNodeId: the ip address of the main node, usually One
	NodeOriginNum: the first ip address that main node will request
	BoxExtend: the total range of all the node be putted inside(box spawn all the nodes in the range)
	LastBroadcastNum: mark the broadcast number last time in order to update or reset some variables
### Functions:
	SendRreq(): call the BroadcastEventDispatcher, and all the other actor that bind to this event dispatcher will be done
	SendRrep(): call the RespondEventDispatcher, and all the other actor that bind to this event dispatcher will be done
	SendRMSG(): call the RouteMSGEventDispatcher, and all the other actor that bind to this event dispatcher will be done
	BoxInitComplete(): call the BoxInitCompleteED; when the box had already spawned all the nodes actor, the box will call the function, and the level blueprint the do some things, for example, get all the nodes had spawned, set the main node position and show the UMG to users…
	MainNodeSetComplete(): call the MainNodeSetCompleteED; level blueprint will call this function and main node will bind to this event dispatcher. At first, it is designed for the level blueprint, when the position of the main node is set up, the main node will begin to loop the timer to send route request or route message to normal node, Not Used it in the version.
	ResetBroadcastRoundMark(): reset the round mark, Not Used
	ResetBroadcastQueueMark(): reset the queue mark, Not Used


## BOX
In this folder.. \Content\Box
This actor is mainly for spawn the nodes actor, set the position of the nodes, and save all the nodes in array etc…
### Variables:
	Nodes: this is a data structure array, storage the id\position\node actor inside that box spawn
	TotalNodesNum: get the game state total nodes number, the spawn the same number nodes.
	
### Functions:
	GenerateRandomPositionInBox(): random get one position in the box, set the node position and set the main node position(in the level blueprint)
	

## LEVEL
..\Content\TopDownBP\Maps\ TopDownExampleMap, this file is level blueprint. In this file, we can get all the actors in the game and call other actors function, so realize sending broadcast or respond to nodes function is here.
### Variables:


### Functions:




## NODE
in the .. \Content\Node folder, nodeBlueprint.
### Variables:
        LastBroadcastNum: storage the last time receiving broadcast number, if receive same the broadcast number again, the node will not deal this route request , only add to route table.
        RoutingTable:  route tables that be storage in this node
        MyId: the ip address of this node
        MinHopCount: the temporary variables when find the next hop in the FindNextHopByHopCount() function.
        NextHop: same as above
        MyPOS: the position of the node

### Functions:
	ReceiveRreq(): receive the route request from main node or other node, when receive the request, add to the route table and make the respond back or request again to its neighbor
	ReceiveRrep(): receive the route respond and add to route table, the find the next hop in the route table to the destination then sent respond to next hop
	ReceiveMSG(): NOT USED
	AddRoutingTable(): add route request or respond to route table
	CheckRreqIsValid(): NOT USED(instead by last broadcast number to check)
	FindNextHopByHopCount(): find the next hop
	AddRoutingTable2(): NOT USED, parameter is route request(rreq), different parameter with other function add to table




## MAIN NODE
.. \Content\Node folder, mainnodeBlueprint, main node will send route request to nodes, there is a software timer to request the node id inside.

### Variables:
	RoutingTable: route tables that be storage in this node
        MinHopCount: the temporary variables when find the next hop in the FindNextHopByHopCount() function.
        NextHop: same as above
        RequestNodeId: the main node will request node id number
        TotalNodesNum: get the total nodes number from the game state
        PollInterval: get the time period of polling from the game state, then main node will request the node every poll interval time
        MainNodeId: get the main node id (ip address) from game state
        NodeOriginNum: get the origin node id(ip address) from game state, the first id number that main node will request
        RreqNum: broadcast number, this number will be added one every time when main node send broadcast.
        MainNodePOS: the position of the main node. In the level blueprint, after getting the random position form the box, then set the main node position, call the SetMainNodePOS() function of this blueprint.


### Functions:
	FindNextHopByHopCount(): find next hop in the routing table
	AddRequestNodeId():after request one node, add request node id number to request next node(request next node ip)
	AddRreqNum(): add broadcast number after main node send broadcast
	SetMainNodePOS(): the level blueprint will call this function, set the position of the main node in the box extend
	LoopRequestTimerTimer():the main function in the main node, the main node will request the node every polling period time.
	AddRoutingTable():add route respond to route table
	ReceiveRrep():
	ReceiveMSG():





