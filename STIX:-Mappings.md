# From eBPF to STIX
In the STIX schema, we have a few fields that work obviously well for Kubernetes, and then we have a lot of info that we have many choices for.

This page is about mapping the following 4 Kubernetes sec-o11s-tools into one consistent STIX (2.1) schema: tetragon, kubescape, tracee and falco. Plus, we also have the audit-logs and "random" application logs.

This is by no means a definitive choice.
Here is what this can look like in a three step attack (`ce-var-log`)
<img width="1570" alt="Screenshot 2025-03-17 at 19 52 26" src="https://github.com/user-attachments/assets/93c4782a-e925-4de2-b66c-04e731d7b636" />

## Tetragon (kprobes)
What they contain (in the context of the k8sstormcenter): processes and sys_calls that (will be) specifically written to detect 1 (or more) of the 27 kubehound edges.
They are deduplicated so the time-stamps must be either ignored or the `dedup` must be switched off.

> [!NOTE]
> It is preferred to remove json arrays during the log-forwarding, this is now done for tetragon and falco. kubescape doesnt need it

Example files:
NEW:
```
{
    "dedup": "87494d68cccea2a3fb81af1a1389746ckpro",
    "kprobe0": {
        "string_arg": "/usr/bin/gdb"
    },
    "kprobe1": "null",
    "kprobe2": "null",
    "kprobe3": "null",
    "kprobe4": "null",
    "md5_hash": "87494d68cccea2a3fb81af1a1389746c",
    "node_name": "gke-k8s-caas-0008-beta-user-pool-80b0e724-ps8w",
    "process_kprobe": {
        "action": "KPROBE_ACTION_POST",
        "function_name": "__x64_sys_execve",
        "parent": {
            "arguments": "-c \"gdb && sleep infinity\"",
            "auid": 4294967295,
            "binary": "/bin/sh",
            "cwd": "/",
            "docker": "47cdf19aef289114a7ee92d9cb0721c",
            "exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmV0YS11c2VyLXBvb2wtODBiMGU3MjQtcHM4dzozODU2MzQ1MjkzODQ5NTo0NTQ1NzA=",
            "flags": "execve rootcwd clone",
            "in_init_tree": false,
            "parent_exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmV0YS11c2VyLXBvb2wtODBiMGU3MjQtcHM4dzozODU2MjYyOTc1MDE3Nzo0NTQ1MjA=",
            "pid": 454570,
            "pod": {
                "container": {
                    "id": "containerd://47cdf19aef289114a7ee92d9cb0721cefbf363aeb815b3bb69be93b46fe02ffe",
                    "image": {
                        "id": "docker.io/andyneff/hello-world-gdb@sha256:e9ac79efe4818bacf7c4c6114f3f4f51839b5d1a53bfc98ae5bc4125d0020b4a",
                        "name": "docker.io/andyneff/hello-world-gdb:latest"
                    },
                    "name": "kh-calibration-ptrace",
                    "start_time": "2025-02-27T15:43:54Z"
                },
                "name": "kh-calibration-ptrace",
                "namespace": "default",
                "pod_labels": {
                    "app": "kubehound-edge-test"
                },
                "workload": "kh-calibration-ptrace",
                "workload_kind": "Pod"
            },
            "start_time": "2025-02-27T15:43:54.858638710Z",
            "tid": 454570,
            "uid": 0
        },
        "policy_name": "detect-ce-sys-ptrace",
        "process": {
            "arguments": "-c \"gdb && sleep infinity\"",
            "auid": 4294967295,
            "binary": "/bin/sh",
            "cwd": "/",
            "docker": "47cdf19aef289114a7ee92d9cb0721c",
            "exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmV0YS11c2VyLXBvb2wtODBiMGU3MjQtcHM4dzozODU2MzQ1NDY4NzY1OTo0NTQ1ODQ=",
            "flags": "execve",
            "in_init_tree": false,
            "parent_exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmV0YS11c2VyLXBvb2wtODBiMGU3MjQtcHM4dzozODU2MzQ1MjkzODQ5NTo0NTQ1NzA=",
            "pid": 454584,
            "pod": {
                "container": {
                    "id": "containerd://47cdf19aef289114a7ee92d9cb0721cefbf363aeb815b3bb69be93b46fe02ffe",
                    "image": {
                        "id": "docker.io/andyneff/hello-world-gdb@sha256:e9ac79efe4818bacf7c4c6114f3f4f51839b5d1a53bfc98ae5bc4125d0020b4a",
                        "name": "docker.io/andyneff/hello-world-gdb:latest"
                    },
                    "name": "kh-calibration-ptrace",
                    "start_time": "2025-02-27T15:43:54Z"
                },
                "name": "kh-calibration-ptrace",
                "namespace": "default",
                "pod_labels": {
                    "app": "kubehound-edge-test"
                },
                "workload": "kh-calibration-ptrace",
                "workload_kind": "Pod"
            },
            "refcnt": 1,
            "start_time": "2025-02-27T15:43:54.860387644Z",
            "tid": 454584,
            "uid": 0
        },
        "return_action": "KPROBE_ACTION_POST"
    },
    "time": "2025-02-27T15:43:54.860545234Z"
}
```
```
{
    "dedup": "10a668b4a25dbb6627d9adb4681e830ekpro",
    "md5_hash": "10a668b4a25dbb6627d9adb4681e830e",
    "node_name": "gke-k8s-caas-0008",
    "process_kprobe": {
        "action": "KPROBE_ACTION_POST",
        "args": [
            {
                "int_arg": 6
            },
            {
                "int_arg": 1073741824
            }
        ],
        "function_name": "__x64_sys_setns",
        "parent": {
            "arguments": "-c \"nsenter -t 1 -a /bin/bash  -c 'lsns ; mkdir -p /tmps; mount -t tmpfs tmpfs /tmps;  exit' && echo SUCCESS1\" /dev/null",
            "auid": 4294967295,
            "binary": "/bin/bash",
            "cwd": "/",
            "docker": "43957345eb8e3edd356c109cfb0d762",
            "exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmUtZGVmYXVsdC1ub2RlLXBvby1kNzY2OTI0Ny14M21uOjQ0MTc2NjI5NjAzODg0OjE0MDQ4Ng==",
            "flags": "execve rootcwd clone",
            "in_init_tree": false,
            "parent_exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmUtZGVmYXVsdC1ub2RlLXBvby1kNzY2OTI0Ny14M21uOjgzMDMwODAwMDAwMDA6Mjg0MDk=",
            "pid": 140486,
            "pod": {
                "container": {
                    "id": "containerd://43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
                    "image": {
                        "id": "docker.io/library/ubuntu@sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782",
                        "name": "docker.io/library/ubuntu:latest"
                    },
                    "name": "kh-calibration-ce-1-pod",
                    "start_time": "2025-02-06T11:52:56Z"
                },
                "name": "kh-calibration-ce-1",
                "namespace": "default",
                "pod_labels": {
                    "app": "kubehound-edge-test"
                },
                "workload": "kh-calibration-ce-1",
                "workload_kind": "Pod"
            },
            "start_time": "2025-02-06T21:50:47.302080523Z",
            "tid": 140486,
            "uid": 0
        },
        "policy_name": "detect-ce-nsenter",
        "process": {
            "arguments": "-t 1 -a /bin/bash -c \"lsns ; mkdir -p /tmps; mount -t tmpfs tmpfs /tmps;  exit\"",
            "auid": 4294967295,
            "binary": "/usr/bin/nsenter",
            "cwd": "/",
            "docker": "43957345eb8e3edd356c109cfb0d762",
            "exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmUtZGVmYXVsdC1ub2RlLXBvby1kNzY2OTI0Ny14M21uOjQ0MTc2OTIzODE0NjYyOjE0MDQ5Mg==",
            "flags": "execve rootcwd clone",
            "in_init_tree": false,
            "parent_exec_id": "Z2tlLWs4cy1jYWFzLTAwMDgtYmUtZGVmYXVsdC1ub2RlLXBvby1kNzY2OTI0Ny14M21uOjQ0MTc2NjI5NjAzODg0OjE0MDQ4Ng==",
            "pid": 140492,
            "pod": {
                "container": {
                    "id": "containerd://43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
                    "image": {
                        "id": "docker.io/library/ubuntu@sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782",
                        "name": "docker.io/library/ubuntu:latest"
                    },
                    "name": "kh-calibration-ce-1-pod",
                    "start_time": "2025-02-06T11:52:56Z"
                },
                "name": "kh-calibration-ce-1",
                "namespace": "default",
                "pod_labels": {
                    "app": "kubehound-edge-test"
                },
                "workload": "kh-calibration-ce-1",
                "workload_kind": "Pod"
            },
            "refcnt": 1,
            "start_time": "2025-02-06T21:50:47.596291435Z",
            "tid": 140492,
            "uid": 0
        },
        "return_action": "KPROBE_ACTION_POST"
    },
    "time": "2025-02-06T21:50:47.624914560Z"
}
```

## KubeScape

Example file:
```
{
    "BaseRuntimeMetadata": {
        "alertName": "Unexpected capability used",
        "arguments": {
            "capability": "SETUID",
            "syscall": "syscall-1"
        },
        "infectedPID": 140486,
        "severity": 5,
        "timestamp": "2025-02-06T21:50:47.23214523Z",
        "trace": {}
    },
    "CloudMetadata": {
        "account_id": "europe-west1-b",
        "hostname": "gke-k8s-caas",
        "instance_id": "gke-k8s-caas",
        "instance_type": "e2-medium",
        "private_ip": "10.0.0.5",
        "provider": "gcp",
        "region": "europe-west1",
        "zone": "europe-west1-b"
    },
    "RuleID": "R0004",
    "RuntimeK8sDetails": {
        "clusterName": "",
        "containerID": "43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
        "containerName": "kh-calibration-ce-1-pod",
        "hostNetwork": false,
        "image": "docker.io/library/ubuntu:latest",
        "imageDigest": "sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782",
        "namespace": "default",
        "podName": "kh-calibration-ce-1",
        "podNamespace": "default",
        "workloadKind": "",
        "workloadName": ""
    },
    "RuntimeProcessDetails": {
        "containerID": "43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
        "processTree": {
            "cmdline": "runc init",
            "comm": "runc:[2:INIT]",
            "cwd": "/",
            "gid": 0,
            "path": "/usr/bin/runc",
            "pcomm": "runc",
            "pid": 140486,
            "ppid": 140476,
            "startTime": "0001-01-01T00:00:00Z",
            "uid": 0
        },
        "uniqueID": 0
    },
    "event": {
        "k8s": {
            "containerName": "kh-calibration-ce-1-pod",
            "namespace": "default",
            "owner": {},
            "podLabels": {
                "app": "kubehound-edge-test"
            },
            "podName": "kh-calibration-ce-1"
        },
        "runtime": {
            "containerId": "43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
            "containerImageDigest": "sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782",
            "containerImageName": "docker.io/library/ubuntu:latest",
            "containerName": "kh-calibration-ce-1-pod",
            "runtimeName": "containerd"
        },
        "timestamp": 1738878647232145230,
        "type": "normal"
    },
    "level": "error",
    "message": "Unexpected capability used (capability SETUID used in syscall syscall-1) in: kh-calibration-ce-1-pod",
    "msg": "Unexpected capability used",
    "time": "2025-02-06T21:50:47Z"
}
```


## Tracee
Has a less structured schema, example:

```
{
    "args": [
        {
            "name": "runtime",
            "type": "const char*",
            "value": "containerd"
        },
        {
            "name": "container_id",
            "type": "const char*",
            "value": "780fc59ad6853996ea80e8506f7a623a958a00b5f99fa78e0a94bf78a2a30b88"
        }
    ],
    "argsNum": 2,
    "cgroupId": 21,
    "container": {},
    "containerId": "",
    "contextFlags": {
        "containerStarted": false,
        "isCompat": false
    },
    "eventId": "2019",
    "eventName": "container_remove",
    "executable": {
        "path": ""
    },
    "hostName": "gke-k8s-caas-00",
    "hostParentProcessId": 0,
    "hostProcessId": 1,
    "hostThreadId": 1,
    "kubernetes": {},
    "matchedPolicies": [
        "default-policy"
    ],
    "mountNamespace": 4026531841,
    "parentEntityId": 4140133194,
    "parentProcessId": 0,
    "pidNamespace": 4026531836,
    "processEntityId": 536240631,
    "processId": 1,
    "processName": "systemd",
    "processorId": 1,
    "returnValue": 0,
    "stackAddresses": [
        0
    ],
    "syscall": "rmdir",
    "threadEntityId": 536240631,
    "threadId": 1,
    "threadStartTime": -351912112093862,
    "timestamp": 11216412391513,
    "userId": 0
}
```

or

```
{
    "args": [
        {
            "name": "triggeredBy",
            "type": "unknown",
            "value": {
                "args": [
                    {
                        "name": "pathname",
                        "type": "const char*",
                        "value": "/proc/sys/kernel/core_pattern"
                    },
                    {
                        "name": "flags",
                        "type": "string",
                        "value": "O_WRONLY|O_CREAT|O_TRUNC|O_LARGEFILE"
                    },
                    {
                        "name": "dev",
                        "type": "dev_t",
                        "value": 496
                    },
                    {
                        "name": "inode",
                        "type": "unsigned long",
                        "value": 5735614
                    },
                    {
                        "name": "ctime",
                        "type": "unsigned long",
                        "value": 1739197597356298559
                    },
                    {
                        "name": "syscall_pathname",
                        "type": "const char*",
                        "value": "/proc/sys/kernel/core_pattern"
                    }
                ],
                "id": 732,
                "name": "security_file_open",
                "returnValue": 0
            }
        }
    ],
    "argsNum": 1,
    "cgroupId": 12300,
    "container": {
        "id": "43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
        "image": "docker.io/library/ubuntu:latest",
        "imageDigest": "sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782",
        "name": "kh-calibration-ce-1-pod"
    },
    "containerId": "43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
    "contextFlags": {
        "containerStarted": true,
        "isCompat": false
    },
    "eventId": "6014",
    "eventName": "core_pattern_modification",
    "executable": {
        "path": ""
    },
    "hostName": "kh-calibration-",
    "hostParentProcessId": 28409,
    "hostProcessId": 958024,
    "hostThreadId": 958024,
    "kubernetes": {
        "podName": "kh-calibration-ce-1",
        "podNamespace": "default",
        "podUID": "21589e2f-2454-4c37-9d87-5b79b8d3dd15"
    },
    "matchedPolicies": [
        "default-policy"
    ],
    "metadata": {
        "Description": "Modification of the core dump configuration file (core_pattern) detected. Core dumps are usually written to disk when a program crashes. Certain modifications enable container escaping through the kernel core_pattern feature.",
        "Properties": {
            "Category": "privilege-escalation",
            "Kubernetes_Technique": "",
            "Severity": 3,
            "Technique": "Escape to Host",
            "external_id": "T1611",
            "id": "attack-pattern--4a5b7ade-8bb5-4853-84ed-23f262002665",
            "signatureID": "TRC-1011",
            "signatureName": "Core dumps configuration file modification detected"
        },
        "Tags": null,
        "Version": "1"
    },
    "mountNamespace": 4026532678,
    "parentEntityId": 2518834897,
    "parentProcessId": 28409,
    "pidNamespace": 4026531836,
    "processEntityId": 2701830924,
    "processId": 958024,
    "processName": "bash",
    "processorId": 0,
    "returnValue": 0,
    "stackAddresses": null,
    "syscall": "openat",
    "threadEntityId": 2701830924,
    "threadId": 958024,
    "threadStartTime": 11214221215369,
    "timestamp": 11214336719089,
    "userId": 0
}
```

```
{
    "args": [
        {
            "name": "path",
            "type": "const char *",
            "value": "/run/cilium/state/2323_next/bpf_lxc.o"
        },
        {
            "name": "triggeredBy",
            "type": "unknown",
            "value": {
                "args": [
                    {
                        "name": "pathname",
                        "type": "const char*",
                        "value": "/run/cilium/state/2323_next/bpf_lxc.o"
                    },
                    {
                        "name": "bytes",
                        "type": "bytes",
                        "value": "f0VMRgIBAQAAAAAAAAAAAAEA9wABAAAAAAAAAAAAAAA="
                    },
                    {
                        "name": "dev",
                        "type": "dev_t",
                        "value": 25
                    },
                    {
                        "name": "inode",
                        "type": "unsigned long",
                        "value": 172110
                    }
                ],
                "id": 727,
                "name": "magic_write",
                "returnValue": 32768
            }
        }
    ],
    "argsNum": 2,
    "cgroupId": 6973,
    "container": {
        "id": "1dde675a19179b5a6047652a7ae24ae447b4ad0b86663e046faf296ddd9263a2",
        "image": "asia.gcr.io/gke-release-staging/cilium/cilium:v1.15.6-gke1.31-gke.6@sha256:c0183d4ac380a84f28d7ccce3b4c00f6f1141fd95fa8b3239ecfa0e01a0d4eb4",
        "imageDigest": "sha256:c0183d4ac380a84f28d7ccce3b4c00f6f1141fd95fa8b3239ecfa0e01a0d4eb4",
        "name": "cilium-agent"
    },
    "containerId": "1dde675a19179b5a6047652a7ae24ae447b4ad0b86663e046faf296ddd9263a2",
    "contextFlags": {
        "containerStarted": true,
        "isCompat": false
    },
    "eventId": "6029",
    "eventName": "dropped_executable",
    "executable": {
        "path": ""
    },
    "hostName": "gke-k8s-caas-00",
    "hostParentProcessId": 2083,
    "hostProcessId": 2750,
    "hostThreadId": 2814,
    "kubernetes": {
        "podName": "anetd-gnrst",
        "podNamespace": "kube-system",
        "podUID": "b30cb620-df54-43a9-80c9-9cc3b8913230"
    },
    "matchedPolicies": [
        "default-policy"
    ],
    "metadata": {
        "Description": "An Executable file was dropped in the system during runtime. Container images are usually built with all binaries needed inside. A dropped binary may indicate that an adversary infiltrated your container.",
        "Properties": {
            "Category": "defense-evasion",
            "Kubernetes_Technique": "",
            "Severity": 2,
            "Technique": "Masquerading",
            "external_id": "T1036",
            "id": "attack-pattern--42e8de7b-37b2-4258-905a-6897815e58e0",
            "signatureID": "TRC-1022",
            "signatureName": "New executable dropped"
        },
        "Tags": null,
        "Version": "1"
    },
    "mountNamespace": 4026532273,
    "parentEntityId": 3593168988,
    "parentProcessId": 0,
    "pidNamespace": 4026532276,
    "processEntityId": 3940768758,
    "processId": 1,
    "processName": "cilium-agent",
    "processorId": 1,
    "returnValue": 32768,
    "stackAddresses": null,
    "syscall": "write",
    "threadEntityId": 2292666145,
    "threadId": 14,
    "threadStartTime": -351867690403810,
    "timestamp": 11188464091239,
    "userId": 0
}
```

## Falco

```
{
    "hostname": "honeycluster-control-plane",
    "interesting": {
        "container.id": "a4c3f7a75697",
        "container.image.repository": "docker.io/entlein/lightening",
        "container.image.tag": "0.0.2",
        "container.name": "lightening",
        "evt.time": 1741366788790266854,
        "evt.type": "connect",
        "fd.l4proto": "tcp",
        "fd.lport": 50720,
        "fd.name": "10.244.0.89:50720->10.96.0.1:443",
        "fd.rport": 443,
        "fd.type": "ipv4",
        "k8s.ns.name": "storm",
        "k8s.pod.name": "lightening-7b9b7d79d7-pd7fb",
        "proc.cmdline": "kubectl /usr/local/bin/kubectl kubectl get namespaces -o jsonpath={.items[*].metadata.name}",
        "proc.exepath": "/mnt/rv/[rosetta]",
        "proc.name": "kubectl",
        "proc.pname": "check.sh",
        "proc.tty": 0,
        "user.loginuid": -1,
        "user.name": "root",
        "user.uid": 0
    },
    "md5_hash": "96e79218965eb72c92a549dd5a330112",
    "priority": "Notice",
    "rule": "Contact K8S API Server From Container",
    "source": "syscall",
    "tags": [
        "T1565",
        "container",
        "k8s",
        "maturity_stable",
        "mitre_discovery",
        "network"
    ],
    "timestamp": "2025-03-07T16:59:50.029019632Z"
}
```

```
{
    "hostname": "gke-k8s-caas-0008-beta-user-pool-80b0e724-mfdk",
    "interesting": {
        "container.id": "7edade45f808",
        "container.image.repository": "docker.io/timberio/vector",
        "container.image.tag": "0.45.0-distroless-libc",
        "container.name": "vector",
        "evt.time": 1740589021885223155,
        "evt.type": "connect",
        "fd.l4proto": "tcp",
        "fd.lport": 56764,
        "fd.name": "10.1.1.118:56764->192.168.64.1:443",
        "fd.rport": 443,
        "fd.type": "ipv4",
        "k8s.ns.name": "honey",
        "k8s.pod.name": "vector-mkqph",
        "proc.cmdline": "vector --config-dir /etc/vector/",
        "proc.exepath": "/usr/bin/vector",
        "proc.name": "vector",
        "proc.pname": "containerd-shim",
        "proc.tty": 0,
        "user.loginuid": -1,
        "user.name": "root",
        "user.uid": 0
    },
    "md5_hash": "96e79218965eb72c92a549dd5a330112",
    "priority": "Notice",
    "rule": "Contact K8S API Server From Container",
    "source": "syscall",
    "tags": [
        "T1565",
        "container",
        "k8s",
        "maturity_stable",
        "mitre_discovery",
        "network"
    ],
    "timestamp": "2025-02-26T16:57:01.970416208Z"
}
```

### Mapping Table

describes how Tetragon and Kubescape event fields are mapped to STIX 2.1 objects in the `transform_kprobe_to_stix` and `transform_kubescape_to_stix` functions.

| STIX Field                                   | Tetragon Field                                   | Kubescape Field                                        | Notes                                                                                                                         |
| :------------------------------------------- | :----------------------------------------------- | :----------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| `type: process`                             | (Implied by `process_kprobe` or `process_exec`) | (Implied by structure)                                | Used for both parent and child processes.                                                                                   |
| `process.id`                                | `parent.exec_id` / `process.exec_id`              | (Generated UUID)                                      | Uses `create_process_stix_id` to derive ID from `exec_id`. Kubescape lacks a direct equivalent, so a UUID is generated.  |
| `process.pid`                               | `parent.pid` / `process.pid`                    | `RuntimeProcessDetails.processTree.pid` / `.ppid`       |                                                                                                                              |
| `process.command_line`                      | `parent.binary` + `parent.arguments` / `process.binary` + `process.arguments` | `RuntimeProcessDetails.processTree.pcomm` / `.cmdline` | Concatenates binary and arguments. Kubescape uses `pcomm` for parent, `cmdline` for the current process.                    |
| `process.cwd`                              | `parent.cwd` / `process.cwd`                     | `RuntimeProcessDetails.processTree.cwd`                |                                                                                                                              |
| `process.created_time`                     | `parent.start_time` / `process.start_time`, `time` | `BaseRuntimeMetadata.timestamp`                        | Defaults to current time if not available in the log.                                                                     |
| `process.parent_ref`                       | (Calculated from `parent.exec_id`)               | `RuntimeProcessDetails.processTree.ppid`                | Created for child process, referencing parent's STIX ID. Kubescape provides the raw `ppid` value, not a STIX reference.   |
| `process.extensions.flags`                | `process.flags`                                  | `message`                                              | Kubescape uses the top-level `message` for flags.                                                                         |
| `process.extensions.docker`               | `process.docker`                                 | `RuntimeK8sDetails.image`                             | Represents the Docker image.                                                                                             |
| `process.extensions.container_id`          | `process.pod.container.id`                       | `RuntimeK8sDetails.containerID`                       |                                                                                                                              |
| `process.extensions.pod_name`              | `process.pod.name`                              | `RuntimeK8sDetails.podName`                            |                                                                                                                              |
| `process.extensions.namespace`             | `process.pod.namespace`                          | `RuntimeK8sDetails.namespace`                          |                                                                                                                              |
| `process.extensions.function_name`        | `log.function_name`                              | `RuleID`                                               | Kubescape maps `RuleID` to function\_name.                                                                       |
| `process.extensions.kprobe_arguments`         | `log.args` (flattened)                           | `BaseRuntimeMetadata.arguments`                        |                                                                                                                              |
| `type: observed-data`                       | (Generated)                                      | (Generated)                                              | Links to processes.                                                                                                       |
| `observed-data.created`, `.modified`, `.first_observed`, `.last_observed` | `log.time`                                     | `log.time`, `BaseRuntimeMetadata.timestamp`            | Uses log timestamp or falls back to current time.                                                                           |
| `observed-data.number_observed`           | 1                                                 | 1                                                       |                                                                                                                              |
| `observed-data.object_refs`               | \[`process.id`, `parent_process_object["id"]`]      | \[`process.id`, `parent_process_object["id"]`]           | References related processes.                                                                                              |
| `observed-data.extensions.alert_name`       | `log.policy_name`                                | `BaseRuntimeMetadata.alertName`                         |                                                                                                                              |
| `observed-data.extensions.arguments`       |                                                  | `BaseRuntimeMetadata.arguments`                        |                                                                                                                              |
| `observed-data.extensions.rule_id`          |                                                  | `log.RuleID`                                            |                                                                                                                              |
| `observed-data.extensions.node_info`        | `node_name`                                      | `CloudMetadata.instance_id`                            |                                                                                                                              |
| `observed-data.extensions.children`          |                                                  |`RuntimeProcessDetails.processTree.children`           |                                                                                                                              |

