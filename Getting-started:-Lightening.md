# Scan your honeycluster and create a first threat-model

Assuming you have a k8s-cluster with the `honey-stack` running AND at least one pod that represents `your app`.
```
kubectl config current-context # this MUST be a non-prod, isolated, expendable cluster!
make honey-up
```
Now, you have the detection-stack. Might wanna port-forward the `stix-visualizer` and have a redis-UI at hand (optional but very useful).

## Mark as baseline
Before you attack yourself:
<img width="1067" alt="Screenshot 2025-01-19 at 21 19 00" src="https://github.com/user-attachments/assets/56b6f095-5774-4d36-8f40-38b459f9cfd0" />

## Deploy lightening
<img width="721" alt="Screenshot 2025-01-19 at 21 10 22" src="https://github.com/user-attachments/assets/e1df563f-1d59-42d8-a4c8-fcd5cd572660" />

In above `Makefile`, deploy `your app` . I'm using the CE_NSENTER.yaml pod as a standin for `your app`.

Note: The lightening deployment is `highly overpriviledged` , remove it immediately once you have the scan report. It is literally an attack on your system

Thus, in the `Makefile` , symmetrizice the `lightening-off` instructions and be ready to run
```
make lightening
.... do things...e.g. download logs from `lightening-pod`
make lightening-off
```


## Download report 
WIP: lightening-pod should create a report that is persistent, currently you have to read the logs
![Screenshot 2025-01-19 at 21 35 20](https://github.com/user-attachments/assets/b54b99a1-7fe1-4693-b3fa-d31221877165)

## Add Patterns
You can start by port-forwarding the lightening-rod and then uploading these sample patterns
```
./lightening-rod/testpost.sh
```
Modify to taste.

## Transform into STIX and visualize
`Reload Tetragon Logs into Redis` for above config that should be about 1Mb of logs now.
Then `Select All for Processing`
and `Transform to STIX`

Here, you can now see how your pattern is interpreted: This is the sample pattern `3 CE_PRIV_MOUNT` , this one only collect indicators of `mounting` , checking if you get something similar . If not, the patterns might need to be adapted (or see the `Getting Started: Calibration` page for further debugging)

<img width="1418" alt="Screenshot 2025-01-19 at 21 53 27" src="https://github.com/user-attachments/assets/cd0d8e2f-d167-47ef-9ba7-78f44cb94c27" />

# Build a ThreatModel
