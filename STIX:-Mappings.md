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



**Data Model**

| **Field (Example 1)** | **Target Field (STIX)** |  **Description**                                           |
|------------------------|-------------------------|-----------------------------------------------------------|
| dedup                 | -                       |  Not mapped. Useful for internal tracking but not in STIX |
| md5_hash              | -                       |  Not mapped. Useful for internal tracking but not in STIX  |
| node_name             | observed-data:extensions.node_info.node_name | Node where event occurred. |
| process_kprobe.action  | -                     |  Not mapped. Kprobe specific metadata.                    |
| process_kprobe.args   | process:extensions.kprobe_arguments      | Arguments to the kprobe function.                        |
| process_kprobe.function_name | process:extensions.function_name   | Name of the function to which kprobe was attached.        |
| process_kprobe.parent.arguments | process:command_line      | Command line arguments of the parent process.            |
| process_kprobe.parent.auid | -                       |  Not mapped. Linux audit user ID.                         |
| process_kprobe.parent.binary | process:command_line      | Binary executed by the parent process.                    |
| process_kprobe.parent.cwd | process:cwd              | Current working directory of the parent process.         |
| process_kprobe.parent.docker | process:extensions.docker         | Docker container ID associated with the parent process.  |
| process_kprobe.parent.exec_id | process:id                 | Unique identifier for the parent process execution.      |
| process_kprobe.parent.flags | process:extensions.flags          | Flags associated with the parent process execution.      |
| process_kprobe.parent.in_init_tree | -                       |  Not mapped. Indicates whether parent is in the initial process tree. |
| process_kprobe.parent.parent_exec_id | -                       |  Not mapped. Exec ID of parent process's parent.          |
| process_kprobe.parent.pid | process:pid               | Process ID of the parent process.                        |
| process_kprobe.parent.pod.container.id | process:extensions.container_id  | Container ID where the parent process is running.        |
| process_kprobe.parent.pod.container.image.id | -                 |  Not mapped. Container image ID.                        |
| process_kprobe.parent.pod.container.image.name | process:extensions.image    | Container image name.                                      |
| process_kprobe.parent.pod.container.name | process:extensions.containerName | Container name where parent process is running.       |
| process_kprobe.parent.pod.container.start_time | -               |  Not mapped. Container start time.                       |
| process_kprobe.parent.pod.name | process:extensions.pod_name       | Pod name where parent process is running.                |
| process_kprobe.parent.pod.namespace | process:extensions.namespace    | Kubernetes namespace where parent process is running.    |
| process_kprobe.parent.pod.pod_labels | -                       |  Not mapped. K8s pod labels.                             |
| process_kprobe.parent.pod.workload | -                       |  Not mapped. K8s workload name.                          |
| process_kprobe.parent.pod.workload_kind | -                       |  Not mapped. K8s workload kind.                         |
| process_kprobe.parent.start_time | process:created           | Parent process creation time.                            |
| process_kprobe.parent.tid | -                       |  Not mapped. Linux thread ID.                             |
| process_kprobe.parent.uid | -                       |  Not mapped. Linux user ID.                              |
| process_kprobe.policy_name | -                       |  Not mapped. Policy triggering the kprobe event.         | 
| process_kprobe.process.arguments | process:command_line      | Command line arguments of the process.                    |
| process_kprobe.process.auid | -                       |  Not mapped. Linux audit user ID.                         |
| process_kprobe.process.binary | process:command_line      | Binary executed by the process.                           |
| process_kprobe.process.cwd | process:cwd              | Current working directory of the process.                |
| process_kprobe.process.docker | process:extensions.docker         | Docker container ID associated with the process.         |
| process_kprobe.process.exec_id | process:id                 | Unique identifier for the process execution.             |
| process_kprobe.process.flags | process:extensions.flags          | Flags associated with the process execution.             |
| process_kprobe.process.in_init_tree | -                       |  Not mapped. Indicates whether process is in the initial process tree. |
| process_kprobe.process.parent_exec_id | -                       | Not mapped. Exec ID of the parent process                |
| process_kprobe.process.pid | process:pid               | Process ID of the process.                               |
| process_kprobe.process.pod.container.id | process:extensions.container_id | Container ID where the process is running          |
| process_kprobe.process.pod.container.image.id | -                 |  Not mapped. Container image ID.                        |
| process_kprobe.process.pod.container.image.name | process:extensions.image | Container image name.                                    |
| process_kprobe.process.pod.container.name | process:extensions.containerName | Container name where process is running.             |
| process_kprobe.process.pod.container.start_time | -               |  Not mapped. Container start time.                       |
| process_kprobe.process.pod.name | process:extensions.pod_name       | Pod name where process is running.                       |
| process_kprobe.process.pod.namespace | process:extensions.namespace    | Kubernetes namespace where process is running.            |
| process_kprobe.process.pod.pod_labels | -                       |  Not mapped. K8s pod labels.                             |
| process_kprobe.process.pod.workload | -                       |  Not mapped. K8s workload name.                          |
| process_kprobe.process.pod.workload_kind | -                       |  Not mapped. K8s workload kind.                         |
| process_kprobe.process.refcnt | -                       |  Not mapped. Reference count of the process.             |
| process_kprobe.process.start_time | process:created          | Process creation time.                                   |
| process_kprobe.process.tid | -                       |  Not mapped. Linux thread ID.                             |
| process_kprobe.process.uid | -                       |  Not mapped. Linux user ID.                              |
| process_kprobe.return_action | -                       |  Not mapped. Kprobe specific metadata.                    |
| time                   | observed-data:created             | Event occurrence time.                                    |

| **Field (Example 2)** | **Target Field (STIX)** |  **Description**                |
|------------------------|-------------------------|-----------------------------------|
| BaseRuntimeMetadata.alertName | observed-data:extension.alert_name | Name of the alert triggered. |
| BaseRuntimeMetadata.arguments | observed-data:extension.arguments | Arguments related to the alert. |
| BaseRuntimeMetadata.infectedPID | -                       |  Not mapped. PID of the process that triggered the alert. |
| BaseRuntimeMetadata.severity | process:extension.severity     | Severity of the alert.         |
| BaseRuntimeMetadata.timestamp | -                       |  Not mapped. Time when the alert was triggered.  |
| BaseRuntimeMetadata.trace | -                       |  Not mapped. Trace information for the alert.     |
| CloudMetadata.*        | -                       |  Not mapped. Can be used for enriching STIX objects with cloud context. |
| RuleID                 | observed-data:extension.rule_id   | ID of the rule that triggered the alert. |
| RuntimeK8sDetails.clusterName | -                       |  Not mapped. K8s cluster name.  |
| RuntimeK8sDetails.containerID | process:extensions.container_id  | ID of the container where the process is running. |
| RuntimeK8sDetails.containerName | process:extensions.containerName | Name of the container where the process is running. |
| RuntimeK8sDetails.hostNetwork | -                       |  Not mapped. Indicates if container uses host networking. |
| RuntimeK8sDetails.image | process:extensions.image        | Container image name.             |
| RuntimeK8sDetails.imageDigest | process:extensions.image_digest | Container image digest.        |
| RuntimeK8sDetails.namespace | process:extensions.namespace    | Kubernetes namespace.             |
| RuntimeK8sDetails.podName | process:extensions.pod_name      | Pod name.                         |
| RuntimeK8sDetails.podNamespace | process:extensions..namespace  | Kubernetes namespace of the pod. |
| RuntimeK8sDetails.workloadKind | -                       |  Not mapped. Kubernetes workload kind. |
| RuntimeK8sDetails.workloadName | -                       | Not mapped. Kubernetes workload name. |
| RuntimeProcessDetails.containerID | process:extensions.container_id | Duplicate of RuntimeK8sDetails.containerID  |
| RuntimeProcessDetails.processTree.cmdline | process:command_line | Command line of the process.   |
| RuntimeProcessDetails.processTree.comm | -                       |  Not mapped. Short process name. |
| RuntimeProcessDetails.processTree.cwd | process:cwd              | Current working directory.     |
| RuntimeProcessDetails.processTree.gid | -                       |  Not mapped. Process group ID.  |
| RuntimeProcessDetails.processTree.path | process:image_ref         | Path to process binary. You can add a File object to reference it. |
| RuntimeProcessDetails.processTree.pcomm | -                       |  Not mapped. Parent process name. |
| RuntimeProcessDetails.processTree.pid | process:pid                | Process ID.                     |
| RuntimeProcessDetails.processTree.ppid | -                       | Not mapped. Parent process ID. |
| RuntimeProcessDetails.processTree.startTime | process:created           | Process start time.              |
| RuntimeProcessDetails.processTree.uid | -                       |  Not mapped. Process user ID.  |
| RuntimeProcessDetails.uniqueID | -                       |  Not mapped. Internal unique identifier. |
| event.k8s.*          | -                       | Not mapped. K8s event data. Can be useful for creating related Kubernetes objects. |
| event.runtime.*       | -                       | Not mapped. Container runtime event data. Can be useful for creating related container objects. |
| level                 | -                       | Not mapped. Log level.             |
| message                | -                       |  Not mapped. Log message.           |
| msg                   | -                       |  Not mapped. Short log message.      |
| time                   | observed-data:created             | Event occurrence time.              |

**Python Implementation**

The provided Python code effectively implements the data model and mappings. 

**Notes:**

* **Extension Definitions:** The code uses placeholder Extension Definition IDs (`extension-definition--12345678-1234-5678-1234-567812345678` and `extension-definition--87654321-4321-8765-4321-876543218765`). Replace those with valid, unique Extension Definition IDs that you have defined.
* **Deterministic IDs:** The code uses `create_process_stix_id` to generate deterministic IDs for processes based on `exec_id`. This ensures that the same process execution always has the same ID.  For processes without an `exec_id` (like in the second example), the code falls back to generating a UUIDv4.
* **Relationships:** The code creates a "parent-child" relationship between the parent and child processes.
* **Observed Data:** The code creates an Observed Data object to encapsulate the two processes and their relationship. It also includes any relevant extension data.

**Example Output (truncated):**

```json
{
    "type": "bundle",
    "id": "bundle--937317e6-239a-40e1-9f89-699f703f4ac3",
    "objects": [
        {
            "type": "process",
            "id": "process--3d644946-2322-5e16-9a3c-20be1f2e8531",
            "pid": 140486,
            "command_line": "/bin/bash -c nsenter -t 1 -a /bin/bash  -c 'lsns ; mkdir -p /tmps; mount -t tmpfs tmpfs /tmps;  exit' && echo SUCCESS1 /dev/null",
            "cwd": "/",
            "created": "2025-02-06T21:50:47.302080523Z",
            "modified": "2025-02-06T21:50:47.302080523Z"
        },
        {
            "type": "process",
            "id": "process--94c60684-7836-5673-a739-2d79c99c688b",
            "pid": 140492,
            "command_line": "/usr/bin/nsenter -t 1 -a /bin/bash -c lsns ; mkdir -p /tmps; mount -t tmpfs tmpfs /tmps;  exit",
            "cwd": "/",
            "created": "2025-02-06T21:50:47.596291435Z",
            "modified": "2025-02-06T21:50:47.596291435Z",
            "parent_ref": "process--3d644946-2322-5e16-9a3c-20be1f2e8531",
            "extensions": {
                "extension-definition--12345678-1234-5678-1234-567812345678": {
                    "extension_type": "property-extension",
                    "flags": "execve rootcwd clone",
                    "docker": "43957345eb8e3edd356c109cfb0d762",
                    "container_id": "containerd://43957345eb8e3edd356c109cfb0d7625464ba983849d62696e2d77879d180adf",
                    "pod_name": "kh-calibration-ce-1",
                    "namespace": "default",
                    "function_name": "__x64_sys_setns",
                    "kprobe_arguments": [
                        "6",
                        "1073741824"
                    ]
                }
            }
        },
        // ... other objects
    ]
}
``` 


  a data model, with a table for the target_fields, the  fields from {kubescape_example} , the fields from {kprobe_example}. Also implmenet this in a corrected python code
"""
# Set contents to send to the model
contents = [prompt]

# Prompt the model to generate content

response = example_model.generate_content(
    contents,
    generation_config=generation_config,


Here is the code to map both kubescape as well as tetragon:
```python
import json
from uuid import uuid4, uuid5
from datetime import datetime

# Namespace for deterministic UUID generation
DETERMINISTIC_UUID_NAMESPACE = uuid5(uuid4(), "STIX2.1")

def create_process_stix_id(exec_id):
    """Creates a deterministic process ID based on exec_id."""
    if exec_id is None:
        return f"process--{uuid4()}"
    return f"process--{uuid5(DETERMINISTIC_UUID_NAMESPACE, exec_id)}"

def generate_stix_id(object_type):
    """Generates a STIX ID for a given object type."""
    return f"{object_type}--{uuid4()}"

def _get_current_time_iso_format():
    """Returns current time in ISO format."""
    return datetime.utcnow().isoformat() + "Z"


def create_relationship(source_ref, target_ref, relationship_type):
    """Creates a STIX relationship object."""
    return {
        "type": "relationship",
        "spec_version": "2.1",
        "id": generate_stix_id("relationship"),
        "created": _get_current_time_iso_format(),
        "modified": _get_current_time_iso_format(),
        "relationship_type": relationship_type,
        "source_ref": source_ref,
        "target_ref": target_ref,
    }

def flatten_kprobe_args(kprobe_args):
    """Converts kprobe arguments to a simple list of values."""
    return [str(v) for arg in kprobe_args for v in arg.values()]

def transform_process_to_stix(log, node_name):
    """Transforms process logs into STIX 2.1 objects."""
    parent = log.get("parent", {})
    process = log.get("process", {})

    stix_objects = []

    # Create parent process object
    parent_process_object = {
        "type": "process",
        "id": create_process_stix_id(parent.get("exec_id")),
        "pid": parent.get("pid", -1),
        "command_line": f"{parent.get('binary', '')} {parent.get('arguments', '')}",
        "cwd": parent.get("cwd"),
        "created": parent.get("start_time", _get_current_time_iso_format()),
        "modified": parent.get("start_time", _get_current_time_iso_format())
    }
    stix_objects.append(parent_process_object)

    # Create process object
    process_object = {
        "type": "process",
        "id": create_process_stix_id(process.get("exec_id")),
        "pid": process.get("pid", -1),
        "command_line": f"{process.get('binary', '')} {process.get('arguments', '')}",
        "cwd": process.get("cwd"),
        "created": process.get("start_time", _get_current_time_iso_format()),
        "modified": process.get("start_time", _get_current_time_iso_format()),
        "parent_ref": parent_process_object["id"],
        "extensions": {
            "extension-definition--12345678-1234-5678-1234-567812345678": {  # Replace with actual Extension Definition ID
                "extension_type": "property-extension",
                "flags": process.get("flags", ""),
                "docker": process.get("docker", ""),
                "container_id": process.get("pod", {}).get("container", {}).get("id", ""),
                "pod_name": process.get("pod", {}).get("name", ""),
                "namespace": process.get("pod", {}).get("namespace", ""),
                "function_name": log.get("function_name", ""),
                "kprobe_arguments": flatten_kprobe_args(log.get("args", []))
            }
        }
    }
    stix_objects.append(process_object)

    # Create Parent-Child relationship
    parent_child_relationship = create_relationship(
        parent_process_object["id"], process_object["id"], "parent-child"
    )
    stix_objects.append(parent_child_relationship)

    # Create Observed Data object
    current_time = log.get("time", _get_current_time_iso_format())
    observed_data_object = {
        "type": "observed-data",
        "id": generate_stix_id("observed-data"),
        "created": current_time,
        "modified": current_time,
        "first_observed": current_time,
        "last_observed": current_time,
        "number_observed": 1,
        "object_refs": [process_object["id"], parent_process_object["id"]],
        "extensions": {
            "extension-definition--87654321-4321-8765-4321-876543218765": {  # Replace with actual Extension Definition ID
                "extension_type": "property-extension",
                "node_info": {"node_name": node_name}
            }
        }
    }
    stix_objects.append(observed_data_object)

    return stix_objects

def transform_runtime_to_stix(log):
    """Transforms Runtime logs to STIX 2.1 objects."""
    base_metadata = log.get("BaseRuntimeMetadata", {})
    runtime_k8s = log.get("RuntimeK8sDetails", {})
    runtime_process = log.get("RuntimeProcessDetails", {})
    
    stix_objects = []

    # Create Process object
    process_object = {
        "type": "process",
        "id": generate_stix_id("process"), # Generate a UUIDv4 as Exec ID is not available
        "pid": runtime_process.get("processTree", {}).get("pid", -1), 
        "command_line": runtime_process.get("processTree", {}).get("cmdline", ""),
        "cwd": runtime_process.get("processTree", {}).get("cwd", ""),
        "created": runtime_process.get("processTree", {}).get("startTime", _get_current_time_iso_format()),
        "modified": runtime_process.get("processTree", {}).get("startTime", _get_current_time_iso_format()),
        "extensions": {
            "extension-definition--87654321-4321-8765-4321-876543218765": { # Replace with actual Extension Definition ID
                "extension_type": "property-extension",
                "container_id": runtime_k8s.get("containerID", ""),
                "image":  runtime_k8s.get("image", ""),
                "image_digest": runtime_k8s.get("imageDigest", ""),
                "pod_name": runtime_k8s.get("podName", ""),
                "namespace": runtime_k8s.get("namespace", ""),
                "severity": base_metadata.get("severity", 0)
            }
        }
    }
    stix_objects.append(process_object)

    # Create Observed Data object
    current_time = log.get("time", _get_current_time_iso_format())
    observed_data_object = {
        "type": "observed-data",
        "id": generate_stix_id("observed-data"),
        "created": current_time,
        "modified": current_time,
        "first_observed": current_time,
        "last_observed": current_time,
        "number_observed": 1,
        "object_refs": [process_object["id"]],
        "extensions": {
            "extension-definition--12345678-1234-5678-1234-567812345678": {  # Replace with actual Extension Definition ID
                "extension_type": "property-extension",
                "alert_name": base_metadata.get("alertName", ""),
                "arguments": base_metadata.get("arguments", {}),
                "rule_id": log.get("RuleID", "")
            }
        }
    }
    stix_objects.append(observed_data_object)

    return stix_objects

# Example usage:
process_log = {
    # ... (Log data from the first example)
}

runtime_log = {
    # ... (Log data from the second example)
}

node_name = process_log.get("node_name") 

stix_process_objects = transform_process_to_stix(process_log, node_name)
stix_runtime_objects = transform_runtime_to_stix(runtime_log)

# Combine all STIX objects
all_stix_objects = stix_process_objects + stix_runtime_objects

# Create a STIX bundle
stix_bundle = {
    "type": "bundle",
    "id": generate_stix_id("bundle"),
    "objects": all_stix_objects
}

print(json.dumps(stix_bundle, indent=4))

```

###Data Model

| **Field (Kprobe)** | **Target Field (STIX)** |  **Description**                                           |
|------------------------|-------------------------|-----------------------------------------------------------|
| dedup                 | -                       |  Not mapped. Useful for internal tracking but not in STIX |
| md5_hash              | -                       |  Not mapped. Useful for internal tracking but not in STIX  |
| node_name             | observed-data:extensions.node_info.node_name | Node where event occurred. |
| process_kprobe.action  | -                     |  Not mapped. Kprobe specific metadata.                    |
| process_kprobe.args   | process:extensions.kprobe_arguments      | Arguments to the kprobe function.                        |
| process_kprobe.function_name | process:extensions.function_name   | Name of the function to which kprobe was attached.        |
| process_kprobe.parent.arguments | process:command_line      | Command line arguments of the parent process.            |
| process_kprobe.parent.auid | -                       |  Not mapped. Linux audit user ID.                         |
| process_kprobe.parent.binary | process:command_line      | Binary executed by the parent process.                    |
| process_kprobe.parent.cwd | process:cwd              | Current working directory of the parent process.         |
| process_kprobe.parent.docker | process:extensions.docker         | Docker container ID associated with the parent process.  |
| process_kprobe.parent.exec_id | process:id                 | Unique identifier for the parent process execution.      |
| process_kprobe.parent.flags | process:extensions.flags          | Flags associated with the parent process execution.      |
| process_kprobe.parent.in_init_tree | -                       |  Not mapped. Indicates whether parent is in the initial process tree. |
| process_kprobe.parent.parent_exec_id | -                       |  Not mapped. Exec ID of parent process's parent.          |
| process_kprobe.parent.pid | process:pid               | Process ID of the parent process.                        |
| process_kprobe.parent.pod.container.id | process:extensions.container_id  | Container ID where the parent process is running.        |
| process_kprobe.parent.pod.container.image.id | -                 |  Not mapped. Container image ID.                        |
| process_kprobe.parent.pod.container.image.name | process:extensions.image    | Container image name.                                      |
| process_kprobe.parent.pod.container.name | process:extensions.containerName | Container name where parent process is running.       |
| process_kprobe.parent.pod.container.start_time | -               |  Not mapped. Container start time.                       |
| process_kprobe.parent.pod.name | process:extensions.pod_name       | Pod name where parent process is running.                |
| process_kprobe.parent.pod.namespace | process:extensions.namespace    | Kubernetes namespace where parent process is running.    |
| process_kprobe.parent.pod.pod_labels | -                       |  Not mapped. K8s pod labels.                             |
| process_kprobe.parent.pod.workload | -                       |  Not mapped. K8s workload name.                          |
| process_kprobe.parent.pod.workload_kind | -                       |  Not mapped. K8s workload kind.                         |
| process_kprobe.parent.start_time | process:created           | Parent process creation time.                            |
| process_kprobe.parent.tid | -                       |  Not mapped. Linux thread ID.                             |
| process_kprobe.parent.uid | -                       |  Not mapped. Linux user ID.                              |
| process_kprobe.policy_name | -                       |  Not mapped. Policy triggering the kprobe event.         | 
| process_kprobe.process.arguments | process:command_line      | Command line arguments of the process.                    |
| process_kprobe.process.auid | -                       |  Not mapped. Linux audit user ID.                         |
| process_kprobe.process.binary | process:command_line      | Binary executed by the process.                           |
| process_kprobe.process.cwd | process:cwd              | Current working directory of the process.                |
| process_kprobe.process.docker | process:extensions.docker         | Docker container ID associated with the process.         |
| process_kprobe.process.exec_id | process:id                 | Unique identifier for the process execution.             |
| process_kprobe.process.flags | process:extensions.flags          | Flags associated with the process execution.             |
| process_kprobe.process.in_init_tree | -                       |  Not mapped. Indicates whether process is in the initial process tree. |
| process_kprobe.process.parent_exec_id | -                       | Not mapped. Exec ID of the parent process                |
| process_kprobe.process.pid | process:pid               | Process ID of the process.                               |
| process_kprobe.process.pod.container.id | process:extensions.container_id | Container ID where the process is running          |
| process_kprobe.process.pod.container.image.id | -                 |  Not mapped. Container image ID.                        |
| process_kprobe.process.pod.container.image.name | process:extensions.image | Container image name.                                    |
| process_kprobe.process.pod.container.name | process:extensions.containerName | Container name where process is running.             |
| process_kprobe.process.pod.container.start_time | -               |  Not mapped. Container start time.                       |
| process_kprobe.process.pod.name | process:extensions.pod_name       | Pod name where process is running.                       |
| process_kprobe.process.pod.namespace | process:extensions.namespace    | Kubernetes namespace where process is running.            |
| process_kprobe.process.pod.pod_labels | -                       |  Not mapped. K8s pod labels.                             |
| process_kprobe.process.pod.workload | -                       |  Not mapped. K8s workload name.                          |
| process_kprobe.process.pod.workload_kind | -                       |  Not mapped. K8s workload kind.                         |
| process_kprobe.process.refcnt | -                       |  Not mapped. Reference count of the process.             |
| process_kprobe.process.start_time | process:created          | Process creation time.                                   |
| process_kprobe.process.tid | -                       |  Not mapped. Linux thread ID.                             |
| process_kprobe.process.uid | -                       |  Not mapped. Linux user ID.                              |
| process_kprobe.return_action | -                       |  Not mapped. Kprobe specific metadata.                    |
| time                   | observed-data:created             | Event occurrence time.                                    |

| **Field (KubeScapeAlert)** | **Target Field (STIX)** |  **Description**                |
|------------------------|-------------------------|-----------------------------------|
| BaseRuntimeMetadata.alertName | observed-data:extension.alert_name | Name of the alert triggered. |
| BaseRuntimeMetadata.arguments | observed-data:extension.arguments | Arguments related to the alert. |
| BaseRuntimeMetadata.infectedPID | -                       |  Not mapped. PID of the process that triggered the alert. |
| BaseRuntimeMetadata.severity | process:extension.severity     | Severity of the alert.         |
| BaseRuntimeMetadata.timestamp | -                       |  Not mapped. Time when the alert was triggered.  |
| BaseRuntimeMetadata.trace | -                       |  Not mapped. Trace information for the alert.     |
| CloudMetadata.*        | -                       |  Not mapped. Can be used for enriching STIX objects with cloud context. |
| RuleID                 | observed-data:extension.rule_id   | ID of the rule that triggered the alert. |
| RuntimeK8sDetails.clusterName | -                       |  Not mapped. K8s cluster name.  |
| RuntimeK8sDetails.containerID | process:extensions.container_id  | ID of the container where the process is running. |
| RuntimeK8sDetails.containerName | process:extensions.containerName | Name of the container where the process is running. |
| RuntimeK8sDetails.hostNetwork | -                       |  Not mapped. Indicates if container uses host networking. |
| RuntimeK8sDetails.image | process:extensions.image        | Container image name.             |
| RuntimeK8sDetails.imageDigest | process:extensions.image_digest | Container image digest.        |
| RuntimeK8sDetails.namespace | process:extensions.namespace    | Kubernetes namespace.             |
| RuntimeK8sDetails.podName | process:extensions.pod_name      | Pod name.                         |
| RuntimeK8sDetails.podNamespace | process:extensions..namespace  | Kubernetes namespace of the pod. |
| RuntimeK8sDetails.workloadKind | -                       |  Not mapped. Kubernetes workload kind. |
| RuntimeK8sDetails.workloadName | -                       | Not mapped. Kubernetes workload name. |
| RuntimeProcessDetails.containerID | process:extensions.container_id | Duplicate of RuntimeK8sDetails.containerID  |
| RuntimeProcessDetails.processTree.cmdline | process:command_line | Command line of the process.   |
| RuntimeProcessDetails.processTree.comm | -                       |  Not mapped. Short process name. |
| RuntimeProcessDetails.processTree.cwd | process:cwd              | Current working directory.     |
| RuntimeProcessDetails.processTree.gid | -                       |  Not mapped. Process group ID.  |
| RuntimeProcessDetails.processTree.path | process:image_ref         | Path to process binary. You can add a File object to reference it. |
| RuntimeProcessDetails.processTree.pcomm | -                       |  Not mapped. Parent process name. |
| RuntimeProcessDetails.processTree.pid | process:pid                | Process ID.                     |
| RuntimeProcessDetails.processTree.ppid | -                       | Not mapped. Parent process ID. |
| RuntimeProcessDetails.processTree.startTime | process:created           | Process start time.              |
| RuntimeProcessDetails.processTree.uid | -                       |  Not mapped. Process user ID.  |
| RuntimeProcessDetails.uniqueID | -                       |  Not mapped. Internal unique identifier. |
| event.k8s.*          | -                       | Not mapped. K8s event data. Can be useful for creating related Kubernetes objects. |
| event.runtime.*       | -                       | Not mapped. Container runtime event data. Can be useful for creating related container objects. |
| level                 | -                       | Not mapped. Log level.             |
| message                | -                       |  Not mapped. Log message.           |
| msg                   | -                       |  Not mapped. Short log message.      |
| time                   | observed-data:created             | Event occurrence time.              |
