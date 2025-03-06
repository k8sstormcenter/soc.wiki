# Run the stormcenter remote in a devcontainer/codespace

If you d like to try out the `kind` version of the storm center without local setup: this is for you!

<img width="409" alt="Screenshot 2025-03-06 at 11 23 17" src="https://github.com/user-attachments/assets/017398e6-50a0-43c2-8b0f-0fd2f979c20b" />
<img width="1099" alt="Screenshot 2025-03-06 at 11 18 20" src="https://github.com/user-attachments/assets/24561dc2-0a83-4b22-84a4-e0e55ce9daa1" />

## Port forwarding using k9s
You dont need to use k9s, but the workspace has it, so type k9s in your terminal for a kubernetes-UI.
Then, we recommend to port-forward Redis, the stix-visualizer and the lightening-rod.
in k9s, you can press `shift-f` , navigate using the TAB key, and once the settings are good: press `enter`.
<img width="884" alt="Screenshot 2025-03-06 at 11 43 10" src="https://github.com/user-attachments/assets/cc473952-dd5e-4dc6-97b4-8b7a149c89e0" />
<img width="460" alt="Screenshot 2025-03-06 at 11 45 38" src="https://github.com/user-attachments/assets/28971edc-1571-4034-84a7-9b59bc8175d0" />


## Add Redis-ui
```
docker run -d -p 8001:8001 --name redisinsight redislabs/redisinsight:latest
```
<img width="888" alt="Screenshot 2025-03-06 at 11 49 31" src="https://github.com/user-attachments/assets/9918436b-e620-4411-a460-f583749e70f4" />
