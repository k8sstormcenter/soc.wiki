# Run the stormcenter remote in a devcontainer/codespace

If you d like to try out the `kind` version of the storm center without local setup: this is for you!
> [!NOTE]
> If you are in a classroom or lecture, you might get different instructions
> If you are a `member` of this organization, you dont need to `fork` the repo
 
Start it by forking the repo and opening the `codespaces` on the main branch. Then, go do something fun for 10 minutes 🃏 

<img width="409" alt="Screenshot 2025-03-06 at 11 23 17" src="https://github.com/user-attachments/assets/017398e6-50a0-43c2-8b0f-0fd2f979c20b" />


## Port forwarding using k9s
We have put `k9s` as a UI into the workspace, and the most important thing to know is that `Escape` goes back, and otherwise the `vim` controls are a good starting point for guessing the syntax.

We recommend to port-forward the redis-ui, the stix-visualizer and the lightening-rod.
First, go to `services` by 
in k9s, you can press `shift-f` , navigate using the TAB key, and once the settings are good: press `enter`.
<img width="884" alt="Screenshot 2025-03-06 at 11 43 10" src="https://github.com/user-attachments/assets/cc473952-dd5e-4dc6-97b4-8b7a149c89e0" />
<img width="460" alt="Screenshot 2025-03-06 at 11 45 38" src="https://github.com/user-attachments/assets/28971edc-1571-4034-84a7-9b59bc8175d0" />


## Use the Redis-ui
After accepting the EULA, in the connection-string use
```
redis://default@redis-headless.storm.svc.cluster.local:6379
```

<img width="796" alt="Screenshot 2025-03-06 at 12 45 45" src="https://github.com/user-attachments/assets/426be1b4-ca77-4479-a7e7-7d8019828f7e" />
