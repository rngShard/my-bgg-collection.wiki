## Using Screen

Easy way of deploying this app is using _screen_ on Linux (e.g. Raspberry Pi).

- listing open screen-sessions
```bash
$ screen -ls
```
- connecting to open screen-session
```bash
$ screen -r [pid]    # supports tab-completion on pid
```
- detaching screen-session
  - inside session, do: Ctrl + a, d
- killing screen-session:
  - inside session, do: Ctrl + a, k (y)


## Building app

- Within screen-session, retrieve latest version from git
```bash
$ git checkout master
$ git pull
```
- Build app
```bash
$ cd ..    # root of project
$ ng build --prod    # this may take a while
```

## Deploying with Python

- Start python webserver in dist-directory
```bash
$ cd dist
$ python3 -m http.server
```