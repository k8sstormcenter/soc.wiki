# Usecase : Practical E2E Hands-On experience of a cluster-compromise

Audience: Users who are familiar with cloud-native and kubernetes, and possibly a little bit with kubernetes-security

Desired learning:
*  Understand who one type of compromise can lead to others 
*  Understand what types of `movements` are allowed on kubernetes
*  Get an intuitive understanding of which compromises are dangerous in what context

Desired outcome:
* Be able to apply the k8sstormcenter to real clusters and translate the findings into a better defensive stance for the user's own system(s)


## 1 Getting started : create a Threat Model (or Threat Tree)

## 2 Choose a Tree Branch and create an Attack Model, Example: CE_UMH_CORE_PATTERN
The following is based on https://kubehound.io/reference/attacks/CE_UMH_CORE_PATTERN/ and the sample implementation is hopefully so noisy and bad, that no one is going to get away with it IRL.
```mermaid
flowchart TD
    A[Attacker Executes Shell Script in Container] --> B{Container Has Mounted /proc/sys/kernel or parent?};
    B -- Yes --> C{Container Has Write Access to /proc/sys/kernel/core_pattern?};
    B -- No --> N[Attack Fails - No Mount of /proc/*];
    C -- Yes --> D[Attacker Writes Malicious Path to core_pattern];
    C -- No --> O[Attack Fails - No Write Access];
    D --> E{Program Crashes and Generates Core Dump?};
    E -- Yes --> F[Kernel Executes Script at Specified Path on Host];
    E -- No --> G[Attack Remains Dormant];
    F --> H{Malicious Script Executes Successfully on Host?};
    H -- Yes --> I[Attacker Succeeds and possibly grants Attacker root on K8s-node];
    H -- No --> J[Attack Fails - Script Execution Error];
```

