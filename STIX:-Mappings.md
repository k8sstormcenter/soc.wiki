# From eBPF to STIX
In the STIX schema, we have a few fields that work obviously well for Kubernetes, and then we have a lot of info that we have many choices for.

This page is about mapping the following 4 Kubernetes sec-o11s-tools into one consistent STIX (2.1) schema: tetragon, kubescape, tracee and falco. Plus, we also have the audit-logs and "random" application logs.

This is by no means a definitive choice

## Tetragon (kprobes)
What they contain (in the context of the k8sstormcenter): processes and sys_calls that (will be) specifically written to detect 1 (or more) of the 27 kubehound edges.
They are deduplicated so the time-stamps must be either ignored or the `dedup` must be switched off.

Example file:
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

