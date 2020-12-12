Easy way of deploying this app is using _screen_ on Linux (e.g. Raspberry Pi).

- listing open screen-sessions
```bash
$ screen -ls
```
- connecting to open screen-session
```bash
$ screen -r [pid]    # supports tab-completion on pid
```
- killing screen-session:
  - inside session, do ctrl+a,k,(y)