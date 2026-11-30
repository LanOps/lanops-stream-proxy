# Running the stream proxy on Windows

The proxy takes every stream published to MediaMTX and puts it in OBS as a media source, with a name label, on one scene. Only one stream is visible at a time and it rotates. You control which streams are in the rotation through a small HTTP API.

Everything runs on the OBS machine as two ordinary programs. No Docker, no WSL, no install.

## If you are streaming to this machine

The whole address is the proxy machine, a slash, and the name you were given:

```
rtmp://<proxy-machine-lan-ip>/<name>
```

There is no password. In OBS: **Settings > Stream**, Service `Custom...`, Server `rtmp://<proxy-machine-lan-ip>`, Stream Key `<name>`, then **Start Streaming**. You need to be on the same network as the proxy machine. The rest of this page is for whoever runs it; step 7 covers what happens once you are live.

## What you need

- The bundle zip, `lanops-stream-proxy-windows.zip`. It contains `stream-proxy.exe`, `mediamtx.exe`, the configs and `start.cmd`.
- OBS Studio 28 or newer. Older versions need the obs-websocket 5.x plugin installed first.
- A folder you can write to, such as `C:\lanops\stream-proxy`.

## 1. Unzip somewhere writable

Do not use `C:\Program Files`. The proxy writes `bridge.db` into its own folder and Windows will not let it.

If Windows showed "Windows protected your PC" while unzipping, clear the download flag once from PowerShell in that folder:

```powershell
Unblock-File .\stream-proxy.exe
```

## 2. Configure OBS

OBS has to be running and listening before the proxy can do anything.

### 2a. Enable the WebSocket server

**Tools > WebSocket Server Settings**

- tick **Enable WebSocket server**
- **Server Port**: 4455
- **Enable Authentication**: optional

If you tick authentication, the password you set there must also go in `OBS_WEBSOCKET_PASSWORD` in `.env`. If you leave it off, leave that value empty. The two must agree, in either direction.

### 2b. Set the canvas to 1920x1080

**Settings > Video > Base (Canvas) Resolution**: `1920x1080`

The proxy scales every media source to fit a 1920x1080 box and puts the name label at 102,47. On a 1280x720 canvas the sources are larger than the canvas and get cropped. On 2560x1440 they sit in the top left corner. Output (Scaled) Resolution does not matter, only the canvas.

## 3. Set the proxy config

Open `.env` in the same folder. From a command prompt in that folder:

```
notepad .env
```

Notepad's Open dialog filters for `.txt` and will not show the file, hence the command.

| Value | What it should be |
|---|---|
| `DB_PATH` | `bridge.db`. Leave it |
| `OBS_WEBSOCKET_ADDRESS` | `127.0.0.1:4455` when OBS is on this machine |
| `OBS_WEBSOCKET_PASSWORD` | Empty if OBS auth is off, otherwise the OBS password |
| `OBS_PROXY_SCENE_NAME` | `Proxy Scenes`. The scene the proxy creates |
| `OBS_CLOSE_WHEN_INACTIVE` | `true`. Stops OBS decoding streams that are not on screen. Only set it to `false` if the picture fails to come back after a changeover |
| `MEDIAMTX_API_ADDRESS` | `127.0.0.1:9997`. Must match `apiAddress` in `mediamtx.yml` |
| `MEDIAMTX_RTMP_ADDRESS` | `127.0.0.1:1935` when OBS is on this machine |
| `API_ADMIN_USERNAME` | The username for the API |
| `API_ADMIN_PASSWORD` | Already set to a generated value. Change it if you like |
| `API_PORT` | `8080` |

The two addresses are the ones that go wrong. They are what OBS is given, so they have to be reachable from the machine OBS runs on. If OBS is on a different PC, see "OBS on another machine" below.

## 4. Start it

Double-click **start.cmd**. It opens a window, starts MediaMTX minimised, then runs the proxy in that window.

Windows Firewall asks about both programs. Allow both. The `mediamtx.exe` rule on port 1935 is how other machines push streams in; `stream-proxy.exe` on 8080 is the API.

A first run against an empty OBS looks like this (trimmed, lines can interleave):

```
INF Loading API
INF Initializing Stream Proxy
INF Loading Config
INF Waiting for MediaMTX
INF Waiting for OBS
INF OBS Scene doesn't exist. Creating...
INF OBS Scene created!
INF OBS Scene Name: Proxy Scenes
INF OBS Scene UUID: 6a1f...
INF Starting API
INF Starting Stream Syncs
INF Starting Active Stream Rotation
INF Stream Found! Adding cam1 to the DB
INF Adding stream cam1 to OBS
INF Stream Found! Adding cam2 to the DB
INF Adding stream cam2 to OBS
```

`Waiting for MediaMTX` followed by errors means the proxy cannot reach MediaMTX's
API. It retries four times over about 20 seconds and then exits, so a broken
dependency stops the run instead of looking healthy. If MediaMTX failed to start,
its own window is minimised in the taskbar with the reason.

`Waiting for OBS` repeating every 5 seconds means it cannot reach OBS. Check OBS
is running, the WebSocket server is enabled, the port and password match. That one
keeps retrying rather than exiting, because OBS is opened by a person and may
come up a minute after the stack.

After the first minute the window is quiet. It has nothing to say unless something changes or breaks.

## 5. Put the proxy scene on air

The proxy creates a scene called `Proxy Scenes` and puts its sources there. **It never switches to it.** That is your job, and it is the step people miss.

Either:

- make `Proxy Scenes` the program scene, or
- in the scene you already use, **Add Source > Scene > Proxy Scenes**

Until you do this the proxy works perfectly and nothing appears on stream.

## 6. Connecting to the proxy

The proxy has no web interface. It listens on a port and answers three endpoints over HTTP, with basic auth.

### Address

| Connecting from | Address |
|---|---|
| the OBS machine | `http://127.0.0.1:8080` |
| another machine on the LAN, a phone or a laptop | `http://<proxy-machine-lan-ip>:8080` |

The port is `API_PORT` in `.env`, 8080 in the bundle.

### Credentials

`API_ADMIN_USERNAME` and `API_ADMIN_PASSWORD` from `.env`. The bundle generates the password, so read it from the file rather than guessing:

```
notepad .env
```

Every request needs them. There are no anonymous endpoints.

Windows Firewall asks about `stream-proxy.exe` on 8080 during the first run. Allow it if anyone needs the API from another machine; if only the OBS machine ever calls it, that rule can stay blocked.

### Endpoints

| Endpoint | Method | Body | What it does |
|---|---|---|---|
| `/streams` | GET | | every stream the proxy has seen, with `enabled` |
| `/streams/<name>` | GET | | one stream |
| `/streams/<name>/enable` | POST | `{"enabled": true}` or `{"enabled": false}` | puts a stream into or out of the rotation |

### From a browser

Open `http://127.0.0.1:8080/streams`. The browser asks for the username and password, then shows the raw JSON. That is the whole interface: there is nothing to click.

### From a command prompt

```
curl -u admin:PASSWORD http://127.0.0.1:8080/streams
```

```json
[{"id":1,"name":"cam1","enabled":true,"obsStreamUuid":"...","obsStreamId":5,"obsTextUuid":"...","obsTextId":6}]
```

`enabled` is whether the stream is in the rotation. New streams start enabled.

To take a stream out of the rotation, which also removes its sources from OBS:

```
curl -u admin:PASSWORD -X POST -H "Content-Type: application/json" -d "{\"enabled\":false}" http://127.0.0.1:8080/streams/cam1/enable
```

Setting it back to `true` re-adds the sources within about 7 seconds.

Those are Command Prompt commands. In PowerShell `curl` can be an alias for `Invoke-WebRequest`, which takes different arguments, so use `curl.exe` or this instead:

```powershell
$cred = Get-Credential admin
Invoke-RestMethod -Uri http://127.0.0.1:8080/streams -Credential $cred
Invoke-RestMethod -Uri http://127.0.0.1:8080/streams/cam1/enable -Method Post -Credential $cred `
  -ContentType 'application/json' -Body '{"enabled":false}'
```

### If you cannot reach it from another machine

Work from the proxy machine outwards, so you know which part is broken.

**1. On the proxy machine:**

```
curl -u admin:PASSWORD http://127.0.0.1:8080/streams
```

If that answers, the proxy is listening and the credentials are right. If it
does not, the problem is here, not the network: check the proxy window for a
startup error, and that `API_PORT` matches the port you used.

**2. Still on the proxy machine, confirm it is listening on every interface and
not just loopback:**

```
netstat -ano | findstr :8080
```

The line should read `0.0.0.0:8080`, not `127.0.0.1:8080`.

**3. From the other machine:**

```powershell
Test-NetConnection <proxy-machine-lan-ip> -Port 8080
```

`TcpTestSucceeded : False` means something between the two is dropping it. In
order of likelihood:

- **Windows Firewall** on the proxy machine. Allow it from an admin prompt:

  ```
  netsh advfirewall firewall add rule name="lanops stream proxy" dir=in action=allow protocol=TCP localport=8080
  ```

- **Network profile.** If the firewall prompt was cancelled once, or the LAN is
  detected as a Public network where the app's rules do not apply, the port
  stays closed. Settings > Network & Internet > Ethernet/Wi-Fi > Network
  profile, set it to Private, or add the rule above.
- **AP or client isolation.** Many LAN-party switches and venue access points
  block wireless clients from talking to each other. Test from a wired port
  before believing anything else.

With the Windows firewall off and the port still listed, the drop is before
Windows gets the packet. Prove it with ICMP, which has nothing to do with the
application:

```
ping <this-machine-lan-ip>            # from the client
ping <client-ip>                      # from this machine
```

If either direction fails, it is addressing, VLANs or switch isolation, not the
proxy. If ping works and only TCP fails, look for a third-party security suite
that kept its own firewall when the Windows one was turned off.

`TcpTestSucceeded : True` but the request still fails means the network is fine
and it is auth: check you are using `API_ADMIN_USERNAME` and `API_ADMIN_PASSWORD`
from `.env`, not the OBS or MediaMTX password.

### This is not how viewers watch

The proxy does not serve video. It only drives OBS. Viewers watch whatever OBS outputs, to Twitch, YouTube or a file. MediaMTX on this machine is configured with RTMP and the API only, so there is no viewer page or stream here either.

## 7. How the streamers connect

Every streamer publishes to `rtmp://<proxy-machine-lan-ip>/<name>`: this machine's
address, a slash, then the name they were given. Any RTMP encoder works, and most
people will use OBS on their own machine. It needs two fields.

### In their OBS

**Settings > Stream**

```
Service     Custom...
Server      rtmp://<proxy-machine-lan-ip>
Stream Key  cam1
```

The port is left off because 1935 is RTMP's default, so the server is just the
machine. If MediaMTX's RTMP port has been changed from 1935, they need
`rtmp://<proxy-machine-lan-ip>:<port>` instead.

Replace the stream key with their own name. Then **Start Streaming**. Nothing else needs changing, and they do not need to
install anything.

The server field takes the machine and nothing else. `rtmp://<proxy-machine-lan-ip>/live`
with the key `cam1` publishes to the path `live/cam1`, which is a different
stream whose name carries the slash into OBS and onto the label.

Anything that can publish RTMP works the same way: Streamlabs, vMix, Larix on a
phone, or ffmpeg:

```
ffmpeg -re -i input.mp4 -c:v libx264 -preset veryfast -tune zerolatency \
       -g 30 -f flv rtmp://<proxy-machine-lan-ip>/cam1
```

### The stream key is the stream name

That string becomes the source name in OBS, the label on screen, and the name
in the API. Four rules, and the first two have already cost people an evening:

- **Every key must be unique.** Two publishers on the same key fight. MediaMTX
  drops the one that connected first, so the older streamer's encoder dies with
  a broken pipe, reconnects, drops the other one, and the source stutters. If
  two streams keep flickering, look for a duplicate key.
- **Keys are case sensitive.** `cam1` and `Cam1` are two different streams, and
  both will appear in OBS.
- Keep them short and lowercase, with no spaces or slashes. `cam1`, `cam2`,
  `stage`, `desk-left`.
- Agree the names before the event. The label is what the audience sees, so the
  key is also the caption.

### What happens when they go live

- The stream appears in the `Proxy Scenes` scene within about 30 seconds, as a
  media source and a name label. It is enabled automatically, so it joins the
  rotation.
- Widescreen 16:9 sources fill the frame. Anything else, a phone in portrait for
  example, is centred with black bars down the sides.
- Their audio comes through with the picture. If you do not want a streamer's
  mic in the programme mix, mute the `media_source-<name>` source in OBS.
- When they stop, the stream leaves the rotation within about 10 seconds and
  their sources stay in OBS, hidden. They are removed ten minutes after the
  publisher stopped. That hold is what lets a returning encoder keep its
  `enabled` flag, its place in the rotation and its sources.

### Check it without a streamer

Before anyone arrives, publish a test pattern to the proxy from the OBS machine:

```
ffmpeg -re -f lavfi -i testsrc=size=1280x720:rate=30 -c:v libx264 -preset veryfast \
       -tune zerolatency -g 30 -f flv rtmp://127.0.0.1:1935/test
```

Within 30 seconds `test` appears in the API and in OBS. Stop it with Ctrl+C.

### If their stream does not show up

| What you see | What it means |
|---|---|
| `GET /streams` does not list their key | Nothing reached MediaMTX. Wrong IP, wrong port, key misspelled, or Windows Firewall blocking 1935 |
| It is in the API but not in OBS | Wait a full 30 seconds. If it is still missing, check the proxy window for a sync error |
| Two entries that look like the same person | Case or spelling difference. Disable the stray one with the API, or ask them to align their keys |
| Their stream keeps dropping | Duplicate key. See the first rule above |

## While it is running

- **One visible at a time.** The rotation shows one stream, then fades to the next, every 30 seconds, in the order the streams were first seen. A changeover fades over 5 seconds.
- **First appearance takes up to 30 seconds.** Sources are added on a 7 second cycle; the rotation checks every 10 seconds and holds each stream for 30.
- **Only live streams count.** A path exists in MediaMTX the moment someone publishes to it, and disappears when they stop. Paths that are listed but have no publisher, for example ones defined in `mediamtx.yml`, report as not ready and are ignored. Nothing creates a media source that can never connect.
- **A stopped stream leaves the screen, not the scene.** The rotation notices the visible stream has no publisher within about 10 seconds and moves to the next one instead of waiting out the rest of its 30. The sources stay in OBS, hidden, for ten minutes; after that the stream row and its sources are removed.
- **A stream that comes back keeps its settings.** It returns with the same `enabled` flag, rotation position and sources, so a stream you took out of the rotation stays out when its publisher reconnects.
- **Do not rename or delete `media_source-<name>` or `text-<name>`.** The proxy recreates missing ones, but the fade filters are looked up by source name.
- **Stay on one scene collection.** The proxy resolves the scene UUID when it connects and keeps using it.
- **Only the visible stream decodes.** Sources are created with `close_when_inactive`, so OBS drops an RTMP stream as soon as the rotation hides it and reopens it on the way back in. That keeps CPU flat however many streams are enabled. If a build misbehaves with it, set `OBS_CLOSE_WHEN_INACTIVE=false` in `.env`.

## OBS on another machine

Set in `.env`:

```
OBS_WEBSOCKET_ADDRESS=192.168.1.50:4455
MEDIAMTX_RTMP_ADDRESS=192.168.1.60:1935
```

The first is the OBS machine, the second is this machine's LAN address. Open port 4455 on the OBS machine, and leave `MEDIAMTX_RTMP_ADDRESS` at `127.0.0.1` only when OBS is local. If OBS is elsewhere and this is left at `127.0.0.1`, the sources are created, OBS cannot open them, and they stay black.

## Starting it automatically

Point Task Scheduler at `start.cmd`, with **Run whether user is logged on or not** and the start-in folder set to this folder.

OBS still has to be running for anything to happen. Start OBS first, or let the proxy wait: it retries every 5 seconds.

## Troubleshooting

| What you see | What it means |
|---|---|
| `Waiting for OBS` repeating every 5s | OBS unreachable: not running, WebSocket server off, wrong port, wrong password, or its firewall |
| Sources in OBS but the picture is black | OBS cannot open the RTMP URL. Check `MEDIAMTX_RTMP_ADDRESS` is reachable from the OBS machine, and that something is publishing that stream name |
| Everything looks right, nothing on stream | The `Proxy Scenes` scene is not on air. See step 5 |
| Only some streams rotate | Only enabled streams rotate. The rest are in OBS and hidden |
| `no supported text source found in OBS` | OBS has neither text source plugin. A stock OBS install has both |
| Exits immediately | A required value is missing from `.env`. The log names it |
| Exits at startup with a database error | The folder is not writable. Move it out of `Program Files` |
| MediaMTX exits with `bind: An attempt was made to access a socket in a way forbidden by its access permissions` | Windows has reserved the port. Not a permissions problem with the file, and not something unblocking the exe fixes. See below |

### Nobody can push streams to this machine

The proxy window is clean, nothing appears in `GET /streams`, and streamers
report that `rtmp://<this-machine>:1935` times out.

A timeout is not the same as "connection refused". A closed port on the same
subnet answers with a reset. A timeout means the packets are being dropped
before they reach the program, and Windows Firewall drops by default. If
MediaMTX were not running, or were on another port, you would get refused
instead.

**0. Check nothing else is holding the port.** Two processes listening on the
same port silently split incoming connections: you get a port that says
LISTENING, a service that logs nothing, and a client that cannot connect.

```
netstat -ano | findstr ":1935"
```

Every line should show the same PID. More than one means a leftover from an
earlier attempt, or a `netsh interface portproxy` rule hosted by `svchost.exe`.
The section on MediaMTX failing to bind covers identifying and removing both.

**1. Confirm MediaMTX is running at all.** A MediaMTX that could not bind its
API port exits, and its window is minimised, so the proxy can still be up while
nothing is listening on 1935. Start it in a normal console to read the error
rather than a minimised one:

```
mediamtx.exe mediamtx.yml
```

**2. Confirm it is listening on every interface, not just loopback:**

```
netstat -ano | findstr ":1935 :9997"
```

Expect `0.0.0.0:1935` for RTMP and `127.0.0.1:<api port>` for the API both
listed against `mediamtx.exe`. Nothing at all on the RTMP port means the
service is not running, and no amount of firewall work will help.

**3. Allow the port, from an admin prompt.** This adds a rule for every network
profile, which matters because rules created by the first-run prompt only cover
the profile that was active at the time:

```
netsh advfirewall firewall add rule name="MediaMTX RTMP" dir=in action=allow protocol=TCP localport=1935 profile=any
netsh advfirewall firewall add rule name="Stream Proxy API" dir=in action=allow protocol=TCP localport=8080 profile=any
```

**4. Check which profile Windows thinks the LAN is:**

```powershell
Get-NetConnectionProfile
```

If `NetworkCategory` is `Public`, Windows treats the LAN as hostile and inbound
rules for apps do not apply. Set it to Private:

```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

**5. Rule exists but the app is still blocked.** Windows matches rules to the
executable's full path. If the exe was ever run from a different folder, or the
folder was copied or unzipped again, the old rule points somewhere that no
longer exists and the new copy is blocked without a prompt. List what is there:

```
netsh advfirewall firewall show rule name=all | findstr /i "mediamtx stream-proxy"
```

and delete anything pointing at an old path before adding the rules above.

### MediaMTX cannot open its port

MediaMTX exits at startup with:

```
listen tcp 127.0.0.1:9997: bind: An attempt was made to access a socket in a way forbidden by its access permissions
```

That message reads like a file permission problem. It is not, and running as
administrator does not help.

The proxy does not sit there when this happens. It waits about 20 seconds for
MediaMTX's API, then exits with `Cannot reach the MediaMTX API at <address>` in
its window, so a failed dependency stops the run instead of looking healthy. On Windows that error (`WSAEACCES`) is what you get
when **the port is already held by something else**, not when the exe lacks
rights. Windows reports "already in use" this way often enough that it wastes
people's evenings.

MediaMTX opens two ports, and either can hit this:

| Port | What it is | Where it is set |
|---|---|---|
| 9997 | the API the proxy polls | `apiAddress` in `mediamtx.yml`, `MEDIAMTX_API_ADDRESS` in `.env` |
| 1935 | RTMP, where streamers publish | `rtmpAddress` in `mediamtx.yml`, `MEDIAMTX_RTMP_ADDRESS` in `.env` |

**Find what is holding it**, in an admin Command Prompt, using the port from
MediaMTX's error:

```
netstat -ano | findstr :9997
```

Any line comes back with a PID. Name it:

```powershell
Get-Process -Id <pid> | Select-Object Id, ProcessName, Path, StartTime
```

What that PID is tells you what to do:

- **`svchost.exe`** is almost always IP Helper, which hosts `netsh interface
  portproxy` rules. Someone forwarded the port once, probably while trying WSL,
  and the rule outlived the reason. List and delete them:

  ```
  netsh interface portproxy show all
  netsh interface portproxy delete v4tov4 listenport=<port> listenaddress=0.0.0.0
  ```

  Use the `listenaddress` that `show all` prints.

- **Another `mediamtx.exe`**, often from a different folder, is a second copy
  still running from an earlier attempt. Close it, or
  `Stop-Process -Id <pid> -Force`.

- **Anything else** owns that port legitimately. Move MediaMTX, below.

**If nothing is holding it**, the port may be inside a range Windows reserves
for Hyper-V, WSL or Docker:

```
netsh int ipv4 show excludedportrange protocol=tcp
```

If a range covers it, either reserve the port for MediaMTX first, from an admin
prompt:

```
net stop winnat
netsh int ipv4 add excludedportrange protocol=tcp startport=9997 numberofports=1
net start winnat
```

or move it. Moving the **API** port is the smaller change, because nothing
outside this folder refers to it. Change both lines and leave everything else
alone:

```
mediamtx.yml        apiAddress: 127.0.0.1:<port>
.env                MEDIAMTX_API_ADDRESS=127.0.0.1:<port>
```

**MediaMTX reads `mediamtx.yml` and nothing else.** Changing
`MEDIAMTX_API_ADDRESS` in `.env` does not move MediaMTX's port, it only tells the
proxy where to look. Move one without the other and MediaMTX keeps trying the
old port while the proxy asks the new one, which looks like a dead service. A
mismatch shows up in the proxy window as `Cannot reach the MediaMTX API at
<address>`.

Moving the **RTMP** port also changes what the streamers type, so three places
have to agree:

```
mediamtx.yml        rtmpAddress: :1936
.env                MEDIAMTX_RTMP_ADDRESS=127.0.0.1:1936
the streamers        rtmp://<this-machine>:1936/<key>
```

`start.cmd` reads the API port out of `MEDIAMTX_API_ADDRESS` when it checks that
MediaMTX came up, so it follows whichever port you choose. The Windows Firewall
rule follows the RTMP port, so moving that one asks again.

## Building the bundle yourself

Only needed if you are changing the code. The script needs `go`, `curl`, `unzip` and `zip`, so run it in WSL, Git Bash or Linux:

```bash
./resources/windows/build-bundle.sh
# dist/lanops-stream-proxy-windows.zip
```

It builds the proxy for windows/amd64, downloads the MediaMTX version pinned in the script, and assembles the same layout that ships in the zip. `MEDIAMTX_VERSION` overrides the version.
