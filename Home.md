# Welcome to the honeycluster wiki!

A honeycluster consists of the following components:
- lightening (a utility to unleash controlled attack suites)
- lightening-rod (an App that allows to calibrate the patterns and work with the observed signals)
- honey-stack (internals such as log-forwarding, ebpf instrumentation, network and app telemetry collection, baseline/anomaly)

Working with honeyclusters comes in stages

## Developing policies and detection patterns (aka 'tripwires')

At this stage, you ll likely be working on a controlled env (like kind) and use the in-mem DB (redis) to work on getting all thing configured correctly. The Calibration stack is supposed to help automate or at least provide some UX for debugging your initial setup:

1) Choose some attacks you want to test (e.g. one of the two default kubehound-inspired sets, even if they ultimately wont work, they serve as a good starting point).

Where are the attacks? 

->  1a) Platform engineering/debugging : /traces/kubehound-verify/attacks plus the corresponding /traces/kubehound-verify/calibrationtraces

What you find here is mostly to learn if tetragon is the right tool to detect an attack and how you would implement such an attack.

->  1a) Stand-in for a red-team-tool : /attacks/calibration
iterates through standard scenarios and checks if they can be executed.
This will become the standard 'lightening'



![image (12)](https://github.com/user-attachments/assets/38f0d877-bd7f-482f-bb63-912223b250e8)

While you are trying around until the tetragon tracing policies catch and the STIX patterns match, 
I extended the Stix visualizer to directly display the matches from Redis. First, you need to load (a subset of all) logs into `raw-logs`, this is like a staging layer for messing with your detected raw data. Then you select those that are not `baseline` into `active-logs`. Any analysis will use the current patterns over the `active_logs`. Currently, you can choose to either visualize a single detection (single `bundle`) by using the `tetra_bundle` table, the first integer in the bundle-name reflects the `pattern` it matched:
<img width="655" alt="Screenshot 2024-12-24 at 00 24 27" src="https://github.com/user-attachments/assets/ec9c6776-1596-45a7-bafd-19ce0059b949" />

Or, you can ask to find ALL (deduplicated) matches for any single pattern in your entire `active` dataset. This allows, to write complex patterns (combining many IoCs into an `attack tree`) and find evidence of matches all across the tree.
<img width="681" alt="Screenshot 2024-12-24 at 00 25 45" src="https://github.com/user-attachments/assets/af080b97-338c-4316-bfdd-b94cc94e68c4" />


There is a Makefile specifically for testing this:
```
make --makefile=Makefile_calibrate_kubehound calibrate
```


And whenever you want to reset everything:
```
make --makefile=Makefile_calibrate_kubehound wipe
```

### The different lists and keys in Redis 

While developping and debugging, you ll need a lot of very specific actions on the data-sets you ve produced:

- remove keys from the baseline 
- start with a bunch of logs removed from the tetragon logs to bulk-create a new baseline 
- add individual keys to the baseline 
- remove/add sets of keys for processing

The UI allows only bulk moves, i.e. assumes your tetragon/tracee policies are already working (somewhat at least). 
So, when you are working on an individual policy, I prefer to directly manipulate the elements in Redis

<img width="930" alt="Screenshot 2025-01-03 at 10 10 46" src="https://github.com/user-attachments/assets/05f4f07d-a51d-47c2-8a7f-1f9469c68226" />

