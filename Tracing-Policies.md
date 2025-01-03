# Generic vs specific traces
The k8sstormcenter relies on eBPF for tracing, this is because it translates across various Linux'es (like distros and multiple Kernel versions)


## File access
Given that everything under Linux is (sort-of) a file, tracing file descriptors, and the security-checks on them is almost universal.
This one is quite robust and easy to change for an end-user. So, if possible, it should be used.
However, there are also examples, when treating a kernel object as a file is a desaster. So I'll list a few examples below:

Good examples:


Bad examples:



## Network


https://medium.com/@dipakkrdas/tcp-handling-in-linux-cc864f35818b

## Misc
Generally, we want to use tracingpolicies that are as stable and reliable as possible. Some may argue we should switch to `tracepoints`. For now, we use `kprobes` because the upstream documentation is more abundant on them.

In general, I try to add as many arguments `args` as possible to a `kprobe` trace