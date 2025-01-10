# How to start (or restart after a code-change)
If you have never used this software, or you modified it non-trivially, these steps help to validate each component.

## Run one or two KH-validation attacks
(Assuming your `honey-stack` is all running)
### Makefile edit
In the `Makefile_calibrate_kubehound` , choose few attacks. Ideally ones you understand.
Example: we pick `EXPLOIT_CONTAINERD_SOCK` and `EXPLOIT_HOST_READ_TRAVERSE` and uncomment those in all four occurences:

<img width="973" alt="Screenshot 2025-01-10 at 13 29 58" src="https://github.com/user-attachments/assets/b3d69b93-d41b-46ee-8094-233111ed5b96" />

### Empty Redis
I suggest, you delete all lists and tables in Redis that you don't need. I usually delete `all` but the `benign_logs`.

### Switch off dedup
Optional:

The dedup feature that vector implements is very nifty, but it can swallow logs during debugging.
To switch if off, edit `/honeystack/vector/gkevalues.yaml`:

<img width="454" alt="Screenshot 2025-01-10 at 13 36 38" src="https://github.com/user-attachments/assets/83847d4b-82dd-4291-96e2-aa77b8815a05" />

### make calibrate
```
make --makefile=Makefile_calibrate_kubehound calibrate
```
On kind, I have approx 60-70 logs appearing (w/o dedup).

Verify, that the attack pods are green.
Now, delete the attacks again. This is too not interfere with the analysis, and because those pods are vulnerable (which may be quite relevant on clusters that are exposed in any form)
```
make --makefile=Makefile_calibrate_kubehound wipe
```

### Check Tetragon logs
If you have dedup switched on and you are missing logs, or you suspect that your tracingpolicy is somehow not working, check the `tetragon` pod logs (both `stdout` for the policy logs as well as container-logs for tetragon's behaviour)

![Screenshot 2025-01-10 at 13 37 54](https://github.com/user-attachments/assets/f55d8954-a787-49a7-b30e-1d267a75909f)

### Open the Stix-Viz (aka the UI)
Port forward it from namespace `storm` and press the `Reload Tetragon Logs from Redis` button.
<img width="381" alt="Screenshot 2025-01-10 at 13 46 25" src="https://github.com/user-attachments/assets/a0e3705c-4245-4893-b95b-67111d3621b2" />

