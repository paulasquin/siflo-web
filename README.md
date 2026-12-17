# Siflo Web

The page served at https://web.siflo.app: the built bundle only. Source: `web/` of the Siflo repository at commit
`9394c46b844c116c95f13efa48caad3aa4151d39`. `build.txt` lists what the bundle bakes in besides `web/` (the pipe, its pipe.txt's `issued`, the
relays, the floor of pipes.txt) and the SHA-256 of every file. To check it, rebuild that commit with those values and
compare (Node 22.18 or later):

```sh
git checkout 9394c46b844c116c95f13efa48caad3aa4151d39 && cd web && npm ci
curl -fsS https://web.siflo.app/build.txt -o /tmp/build.txt
SIFLO_WEB_BUILD_TXT=/tmp/build.txt node scripts/build.ts >/dev/null && diff /tmp/build.txt dist/build.txt && echo identical
```
