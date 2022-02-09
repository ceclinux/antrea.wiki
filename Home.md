**Describe what you are trying to solve**

This proposal is to collect and expose the statistical data of multicast. antrea-controller collects NetworkPolicy metrics from antrea-agent, aggregates the data, and exposes them through the antrea metrics API.

Monitoring solutions and users can access the data via the metrics API. It can also be accessed by antctl get metrics networkpolicy, making it easier to view.

The metrics data includes total number of packets allowed or dropped for given multicast pods affected by networkpolicy. The metrics is collected asynchronously and periodically like `networkpolicystats` implementation, hence the data got from the metrics API is not real-time and may have a delay up to the collection interval.

**Describe the solution you have in mind**

The sample command outputs would be:

```bash
kubectl get podmulticaststats
```

```bash
POD          INBOUND(TOTAL/DROPPED)   OUTBOUND(TOTAL/DROPPED)   IGMP(ALLOWED/DROPPED)
mcjoin-k95gb 3394/2233                232/0                     33/22
```

```bash
kubectl get groupmulticaststats
```

```bash
GROUP         PODS
224.3.4.5     default/mcjoin-k95gb, test/mcjoin-aabbc
```

**Metrics collection by antrea-agent**

antrea-agent is responsible for collecting metrics from openflow stats.
Waiting for Bin's NetworkPolicy design to fill this section.

**Communication between antrea-agent and antrea-controller**

Same as Support NetworkPolicy statistics[https://github.com/antrea-io/antrea/issues/985]

#### APIs

##### Collection API (internal)

The data struct representing the collected metrics is listed as below. It can also be accessed by the command `antctl get nodestatssummary`.

```
type PodMulticastStats struct {
        Pod                PodReference
        // Multicast packet successfully received by the pod interface
	Inbound  	   int64
        // Multicast packet dropped by an ACL on receive by the pod interface
	InboundDropped     int64
        // Multicast packet successfully transmit by the pod interface 
	Outbound 	   int64
        // Multicast packet dropped by an ACL on transmit by the pod interface
	OutboundDropped    int64
        // IGMP/MLD packet accepted and acted upon by Antrea
	IGMPAllowed        int64
        // IGMP/MLD packet discarded
	IGMPDropped 	   int64
	GroupInterestList  []IPAddress
}

//Add field PodMulticastStats to the original NodeStatsSummary from pkg/apis/controlplane/types.go
type NodeStatsSummary struct {
	....
	// List of PodMulticast metrics.
	PodMulticastStats []PodMulticastStats
}
```


##### Metrics API (public)

The metrics API must follow the K8s convention so that it can be registered as an APIService.
```
type PodMulticastStats struct {
	metav1.TypeMeta
	metav1.ObjectMeta

	Pod             PodReference
	Inbound  				int64
	InboundDropped  int64
	Outbound 				int64
	OutboundDropped int64
	IGMPAllowed 		int64
	IGMPDropped 		int64
}

type PodMulticastStatsList struct {
	metav1.TypeMeta
	metav1.ObjectMeta

	// List of PodMulticast metrics.
	Items []PodMulticastStats
}

type GroupPodsMulticastMappingList struct {
	metav1.TypeMeta
	metav1.ObjectMeta
	
	Group  string
        // Pods registered dynamically (IGMP/MLD) interest in a specific multicast group
	Items  []PodReference
}

type PodReference struct {
	Name        string
	Namespace   string 
}
```

The API group is `stats.antrea.io` and the endpoints is `/apis/stats.antrea.io/v1alpha1/podmulticaststats` and `/apis/stats.antrea.io/v1alpha1/grouppodsmulticastmappings`.

**Describe how your solution impacts user flows**
Users can access the NetworkPolicy metrics via the metrics API and `antctl get metrics networkpolicy`.

**Describe the main design/architecture of your solution**

**Alternative solutions that you considered**

**Test plan**
TBD

**Additional context**
PRs for this feature: