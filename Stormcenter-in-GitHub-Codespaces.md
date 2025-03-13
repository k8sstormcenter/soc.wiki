# Run the stormcenter remote in a devcontainer/codespace

If you d like to try out the `kind` version of the storm center without local setup: this is for you!
> [!NOTE]
> If you are in a classroom or lecture, you might get different instructions
> If you are a `member` of this organization, you `don't` need to `fork` the repo
 
Start by `Forking` the Repository:

Click the "Fork" button at the top right of the repository page. This will create a copy of the repository under `your` GitHub account.

Open a Codespace:

Navigate to your forked repository. Click the "Code" button. Select the "Codespaces" tab. Click the "Create codespace on main" button (or the branch you want to work on).

Then, go do something fun for 10 minutes 🃏 

<img width="409" alt="Screenshot 2025-03-06 at 11 23 17" src="https://github.com/user-attachments/assets/017398e6-50a0-43c2-8b0f-0fd2f979c20b" />


## Port forwarding using k9s
We have put `k9s -A` as a UI into the workspace, and the most important thing to know is that `Escape` goes back, and otherwise the `vim` controls are a good starting point for guessing the syntax. 


We recommend to port-forward the redis-ui, the stix-visualizer and the lightening-rod.
First, go to `services` by 
```
:services
```
![Screenshot 2025-03-06 at 13 07 26](https://github.com/user-attachments/assets/da967d41-292c-4ef0-b52c-21c6e17b04c7)


Now, navigate with the arrow keys to the Redis-insight service
![Screenshot 2025-03-06 at 13 09 01](https://github.com/user-attachments/assets/13632c4d-f824-4915-99cb-8f9973a78951)

and can press `shift-f` , navigate using the TAB key, and once the settings are good: press `enter`.
![Screenshot 2025-03-06 at 13 10 10](https://github.com/user-attachments/assets/6cd09205-7971-4c79-8dd6-d99c1b0b84bb)


Follow the pop-up . Patience is advised 😺 

## Use the Redis-ui
After accepting the EULA, in the connection-string use
```
redis://default@redis-headless.storm.svc.cluster.local:6379
```

<img width="796" alt="Screenshot 2025-03-06 at 12 45 45" src="https://github.com/user-attachments/assets/426be1b4-ca77-4479-a7e7-7d8019828f7e" />
