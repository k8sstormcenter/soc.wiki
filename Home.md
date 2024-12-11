# Welcome to the honeycluster wiki!

A honeycluster consists of the following components:
- lightening (a utility to unleash controlled attack suites)
- lightening-rod (an App that allows to calibrate the patterns and work with the observed signals)
- honey-stack (internals such as log-forwarding, ebpf instrumentation, network and app telemetry collection, baseline/anomaly)

Working with honeyclusters comes in stages

## Developing policies and detection patterns (aka 'tripwires')

WIP!

![image (12)](https://github.com/user-attachments/assets/38f0d877-bd7f-482f-bb63-912223b250e8)

While you are trying around until the tetragon tracing policies catch and the STIX patterns match, 
I extended the Stix visualizer to directly display the matches from Redis.
I ll add functionality to the visualizer to make the development and fine-tuning of attack-patterns as user-friendly as possible.

There is a Makefile specifically for testing this:
```
make --makefile=Makefile_calibrate_kubehound calibrate
```

<img width="688" alt="Screenshot 2024-10-30 at 23 46 19" src="https://github.com/user-attachments/assets/de041e7a-950d-4aa4-a465-5b28a7672f33">

And whenever you want to reset everything:
```
make --makefile=Makefile_calibrate_kubehound wipe
```

