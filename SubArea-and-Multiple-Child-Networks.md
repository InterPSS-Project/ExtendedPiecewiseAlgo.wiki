* Child Network

A Network object can contain multiple child Network objects, as shown in the following UML diagram:  

![Net-ChildNet relationship](https://github.com/InterPSS-Project/ExtendedPiecewiseAlgo/blob/master/ExtPiecewiseDocs/docs/Net_ChildNet.PNG)

Based on the Network and Child Network relationship, an [Integrated Power System Simulation](https://docs.google.com/document/d/1YLWWFBviV2bDJeeB6YrQ0fFGZbuxJkR-oL_U6jkRcCM/edit) has been implemented.

In the [SubNetworkProcessor.java](https://github.com/InterPSS-Project/ipss-plugin/blob/master/ipss.plugin.multiNet/src/org/ipss/multiNet/algo/SubNetworkProcessor.java) implementation, a Network object could broken into multiple sub network objects based on a set of interface branches. 

* SubArea

Also, a Network object can be broken into multiple subareas. In the [SubAreaProcessor.java](https://github.com/InterPSS-Project/ExtendedPiecewiseAlgo/blob/master/ipss.extendedPiecewiseAlgo/src/org/interpss/piecewise/SubAreaProcessor.java) implementation, an AclfNetwork could be broken into multiple subareas. Bus.intFlag is used to indicating a Bus object's subarea number. Breaking a network into multiple subareas is much more efficient than the multiple child network approach.