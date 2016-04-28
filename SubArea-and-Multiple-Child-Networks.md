* Multiple Child Network

A Network object can contain multiple child Network objects.  

![Net-ChildNet relationship](https://github.com/InterPSS-Project/ExtendedPiecewiseAlgo/blob/master/ExtPiecewiseDocs/docs/Net_ChildNet.PNG)

In the [SubNetworkProcessor.java](https://github.com/InterPSS-Project/ipss-plugin/blob/master/ipss.plugin.multiNet/src/org/ipss/multiNet/algo/SubNetworkProcessor.java) implementation, a Network object is broken into multiple sub network objects. 

* Multiple SubArea

Also, a Network object can be broken into multiple subareas. In the [SubAreaProcessor.java](https://github.com/InterPSS-Project/ExtendedPiecewiseAlgo/blob/master/ipss.extendedPiecewiseAlgo/src/org/interpss/piecewise/SubAreaProcessor.java) implementation, an AclfNetwork could be broken into multiple subareas. Bus.intFlag is used to indicating a Bus object's subarea number. Breaking a network into multiple subareas is much more efficient than the multiple child network approach.