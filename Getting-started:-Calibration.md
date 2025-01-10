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
Port forward it from namespace `storm` and press the `Reload Tetragon Logs into Redis` button.
<img width="381" alt="Screenshot 2025-01-10 at 13 46 25" src="https://github.com/user-attachments/assets/a0e3705c-4245-4893-b95b-67111d3621b2" />

### Load Patterns into the UI
Choose the corresponding STIX 2.1 patterns, you can use the curls in this file for inspiration and/or read the grammar at https://github.com/oasis-open/cti-stix2-json-schemas/blob/master/pattern_grammar/STIXPattern.g4 
<img width="1173" alt="Screenshot 2025-01-10 at 13 48 33" src="https://github.com/user-attachments/assets/0d44ea19-b811-4133-a7bf-f8d774aa92fa" />

Once loaded, you can `edit` `add` or `delete` them in the UI, as well:

<img width="1369" alt="Screenshot 2025-01-10 at 13 50 27" src="https://github.com/user-attachments/assets/86279311-948b-47c8-86b8-96325864c6fd" />

For `EXPLOIT_HOST_READ_TRAVERSE`, which is very noisy we have the `LIKE` syntax to match on the kprobe arguments.
```
[process:extensions.function_name MATCHES 'openat'  AND process:extensions.kprobe_arguments.string_arg LIKE '%kubernetes.io~projected%token%' ]
```

For `EXPLOIT_CONTAINERD_SOCK` , we need to exclude lots of containerd-sockets that are benign, so we choose to match the socket state (which may very well not work on your machine, see details in the comments of `~/traces/kubehound-verify/calibrationtraces/1-exploit-containerd-sock.yaml`)

```
[process:extensions.function_name MATCHES 'sys_connect' AND process:command_line MATCHES 'crictl' AND process.extensions.kprobe_arguments.sock_arg.state MATCHES '110' ]
```

To simply upload all of them, use
```
./lightening-rod/testpost.sh
```

<img width="722" alt="Screenshot 2025-01-10 at 13 59 19" src="https://github.com/user-attachments/assets/63752a7b-6232-413a-84c2-3c510d9027bc" />

### Process the logs
In the UI, now press `Select All for Processing` and on the right of the two-column pane, the logs will appear. If you intend to look at the details of the logs, while this UI is unfinished, you may want to select `50` in the drop-down. The drag-n-drop feature is currently not recommended.

Now, press `Transform to STIX` and possibly toggle the dropdowns:

<img width="546" alt="Screenshot 2025-01-10 at 14 09 14" src="https://github.com/user-attachments/assets/368f2c62-7195-451a-b8a3-cb59346045eb" />

You can currently choose between 2 views (future: 4) : individually transformed matches OR all transformed matches for one pattern. (additionally planned are: all matches on one attack-tree, all matches within a given time-span)

<img width="1270" alt="Screenshot 2025-01-10 at 14 12 06" src="https://github.com/user-attachments/assets/a42a7514-6b79-42bd-9240-b84439d4e924" />

Above, we see that the pattern for `EXPLOIT_HOST_READ_TRAVERSE` is not sufficiently unique. It also gets picked by up the `EXPLOIT_HOST_READ` pattern. This may or may not be what you want. 

You can click on all the visual elements to see the details.

### Debug the processing
In case, the above didnt work, you may want to inspect the logs of the `lighteningrod` pod and compare to the file `~/lightening-rod/manual.py` 
![Screenshot 2025-01-10 at 14 24 36](https://github.com/user-attachments/assets/7483535b-490a-48dc-8e1c-a114cd17740e)

These errors are often related to patterns that match only one but not all of the conditions in an `AND` 
