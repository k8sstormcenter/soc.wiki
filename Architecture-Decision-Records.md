# ADRs

2024-12-11

## 1 Separation of attacks (stateless) from honey-stack
There are two namespaces: 
- one controls all ephemeral attack related deployments and must be wipeable
- one controls all persistent elements and has statemanagement principles implemented 

## 2 Persistent DB 
MongoDB will be the persistent storage (with an independent separate collection for each of the following:
- baseline decisions: all decisions are in STIX SDO 2.1 format using the additional tag BENIGN if classified as BENIGN by human/AI/honey-stack
- patterns and pattern trees: in STIX 2.1 format patterns are persisted as 1 JSON Pattern Tree per Entry in a Collection (TODO test)
- reports 

## 3 Schema for SDOs
SDOs must contain all information to capture the uniqueness wrt to all k8s-attack moves

## 4 K8s attack moves
A move is defined as one of the (around 29) possible plays and attacker can make to get from state A to state B on the cluster. This excludes application exploits.

## 5 Development UI for Redis
I decided not to implement all dev actions into a UI, but recommend the user choose an off-the-shelf UI for redis to remove, edit, display keys and lists. I currently use both Redisinsights and DataGrip

## 6 Anomaly Profiling
Using DRY, we ll reuse Kubescapes anomaly profiling rather than implementing a new one. Raise PR and contribute if necessary. Local fork in this org exists for experimentation

## 7 Flatten data structure in vector , not in post-proc
We will remove all json arrays in the log-forwarding, not in any post-processing (currently python). Also: fields that are clearly not relevant for the analysis will be stripped in vector, to keep the database from overflowing