# Using Kubescape's Application Profiles to record known behaviour

We currently have two ways of detecting anomaly: one is unknown hashes in the `kprobes` and the second is the `inspector-gadget` functionality to profile sys-calls and file-access.
This page describes the settings and setup to use them in conjunction with maximal efficiency.

First, we don't directly use inspector-gadget but kubescape, as it has other wonderful usability functions ( Many Thanks to all upstream maintainers)

## Timing
In order to record the baselines, we ensure that all profiling is done during the waiting time and `not` thereafter. So, any dynamic updates to the application profiles must be done by a human, else the analysis gets messed up.

### Honey-up
Not repeated here, use the main `Makefile` to deploy `honey-up` , this includes kubescape with `runtimeDetection` enabled. You might need to play with the `honeystack/kubescape/values**.yaml` specifically the path to `runc` (Docker-Desktop is not supported btw) and the memory usage of the `kubescape-operator`. The two examples work for a 4-node GKE and a kind , both 1.31.xx

We are using `Harbor` as a sample-application, that we profile as long with the other components (note that most namespaces are excluded from the `kubescape` scanning, which in a real `lightening attack` you might want to include for maximal attack-path testing). If you include a lot of apps, make sure you have enough mem and storage.

