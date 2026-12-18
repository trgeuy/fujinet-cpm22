# TNFSD: a TNFS server that runs on CP/M

`TNFSD` turns a CP/M machine with a FujiNet into a TNFS server. Another machine
with a FujiNet can then list, get and put files on it with `FUJIDIR`, `FUJIGET`
and `FUJIPUT`. That gives you CP/M-to-CP/M file transfer over a LAN.

```
TNFSD                           serve the current drive, current user area
```

Current version: `TNFSD` v0.6.

## Read the limits first

- **No security.** TNFSD has no password. Any machine that can reach the server's
  FujiNet can read every file on the served drive. It can also write new files
  and replace existing files. Use TNFSD only on a network you trust. Stop it
  (Ctrl-C) when you do not need it.
- **The machine does nothing else.** CP/M runs one program at a time. While
  TNFSD runs, the server machine only serves files.
- **One drive, one user area, no folders.** The TNFS root `/` is the drive and
  user area that TNFSD starts from. Clients cannot see other drives or other user
  areas. TNFSD uses BDOS file calls only. BDOS has no safe way to find the other
  drives, and BIOS calls differ between the many home-made BIOSes.
- **TCP only.** A TNFS client that uses only UDP cannot connect. FujiNet's own
  TNFS client tries TCP first, so `FUJIGET`, `FUJIPUT` and `FUJIDIR` work.
- **One client at a time.** TNFSD serves one TCP connection at a time. A second
  client waits until the first one disconnects. If the first client sends
  nothing (its machine lost power, for example), TNFSD drops it and serves the
  next one. This takes about 1 minute with FujiNet firmware from after October
  2026, and about 1 second with older firmware. The waiting client can give up
  first: run its command again.
- **Uploads replace existing files.** An upload to an existing name replaces the
  old file. `FUJIPUT` asks `Replace? (Y/N)` first. Other clients may not ask.
  TNFSD writes an upload to a temporary file (the name with the type `$$$`). It
  replaces the old file only when the client closes the upload. If the client
  disconnects first, or you press Ctrl-C on the server, TNFSD erases the
  temporary file and keeps the old one: the console then shows `upload not
  finished, the old file is kept`. **A Ctrl-C on the client is different:**
  FUJIPUT then closes the file normally, and TNFS has no way to say "abort". So
  TNFSD keeps the part that arrived, and FUJIPUT says `The remote file is
  incomplete`.
- **No delete, rename or new folders.** TNFSD answers these requests with "not
  implemented".
- **CP/M file sizes.** Every size is a multiple of 128 bytes (one CP/M record).
  Text files usually end with `^Z` padding. CP/M 2.2 keeps no file dates, so
  every date is 0.
- **CP/M file names.** Names are 8.3 and match without regard to case. TNFSD
  refuses an upload with a name that CP/M cannot use.
- **Directory listings.** TNFSD lists at most 255 files. A listing shows at most
  512 KB for a larger file. A file transfer uses the real size.
- **If FujiNet stops answering** (power off, reset, a cable pulled), TNFSD
  waits about 20 s (at 2 MHz), then shows `TNFSD: FujiNet stopped answering.
  Closed.` and exits to CP/M. Versions before v0.5 waited for ever, and Ctrl-C
  could not stop them.
- **Changed disks.** TNFSD reads the directory when it starts. If you change the
  disk while it runs, stop TNFSD and start it again.
- **FujiNet-PC.** On FujiNet-PC, TNFSD shows the wrong address, and only one
  copy can serve at a time. See [With FujiNet-PC](#with-fujinet-pc).
- **Serial port.** TNFSD talks to the FujiNet through the 88-2SIO, unit b, at
  ports `12H`/`13H`, like the other tools here. To change this, see
  [Adapting the tools to other serial hardware](../docs/adapting-to-hardware.md).

## Use it

### On the server machine

1. Go to the drive and user area that you want to serve.
2. Type `TNFSD`.
3. Press Ctrl-C to stop. TNFSD closes any open files first.

TNFSD shows what it does on the console:

```
TNFSD v0.6: serving drive A: (user 0) on TCP port 16384.
Connect to N1:TNFS://192.168.1.30/
40 files cached. Ctrl-C quits.
Client connected.
  Directory listed: 40 files.
Client disconnected.
Client connected.
  Sending TCPECHO.COM . 1408 bytes.
Client disconnected.
Client connected.
  NEWUP3.COM: not found.
Client disconnected.
Client connected.
  Receiving NEWUP3.COM . 1408 bytes.
Client disconnected.
```

- The `Connect to` line shows the server's address, which clients use. TNFSD
  gets it from the FujiNet adapter when it starts. If the adapter has no WiFi
  connection, TNFSD shows `FujiNet has no IP address` instead.
- A transfer line shows a dot for each KB, then the byte count.
- `FUJIPUT` first checks if the file exists. That shows as `NAME: not found.`
  just before the upload.
- After a failed `FUJIGET`, the client lists the folder to find the cause. That
  shows as an extra `Directory listed` line.

### On the client machine

Use the address from the server's `Connect to` line:

```
FUJIDIR N1:TNFS://192.168.1.30/
FUJIGET N1:TNFS://192.168.1.30/NAME.EXT NAME.EXT
FUJIPUT NAME.EXT N1:TNFS://192.168.1.30/NAME.EXT
```

### With FujiNet-PC

FujiNet-PC is the FujiNet program for a computer. It is what an emulator such
as `altairsim` connects to. TNFSD works with it, but with these differences:

- **The `Connect to` line shows `127.0.0.1`.** FujiNet-PC does not get the
  host's IP address. It always reports `127.0.0.1`, the host's own loopback
  address. A client on another machine cannot use that address.
- **Clients connect to the host's IP address.** FujiNet-PC accepts
  connections on all the host's network interfaces. Use the IP address of the
  computer that runs FujiNet-PC:

  ```
  FUJIDIR N1:TNFS://<IP address of the host>/
  ```

- **Only the first TNFSD on a host accepts connections.** Each TNFSD tells
  its FujiNet-PC to listen on TCP port 16384. Only one program on a host can
  listen on a port. The first TNFSD that starts gets it. A TNFSD on a second
  FujiNet-PC instance on the same host then shows
  `TNFSD: FujiNet refused to listen (NAK).` It then stops. FujiNet's TNFS
  client always uses port 16384, so a second port does not help.

## Build it

Assemble it inside the machine, like the other tools:

```
ASM TNFSD                       -> TNFSD.HEX
LOAD TNFSD                      -> TNFSD.COM
```

`TNFSD.COM` is 5376 bytes.

## How it works

- At startup, TNFSD sends `GET_ADAPTERCONFIG` (`0E8H`) to the Fuji device
  (`70H`) and prints the IP address from the reply.
- TNFSD opens FujiNet's `N:` device as a TCP server: `N1:TCP://:16384/`. When a
  client connects, TNFSD accepts it with the `NET_CONTROL` command (`41H`).
- TCP does not keep packet boundaries. TNFSD finds the end of each TNFS request
  from the request's own structure.
- TNFSD answers the ten TNFS commands that a real FujiNet client sends for
  `FUJIGET`, `FUJIDIR` and `FUJIPUT`: MOUNT, UNMOUNT, STAT, OPEN, READ, WRITE,
  CLOSE, OPENDIRX, READDIRX and CLOSEDIR.
- File access uses BDOS random-record reads and writes.
- TNFSD scans the directory once when it starts. It scans again only after a
  client closes a file that it wrote. While TNFSD runs, nothing else can change
  the drive. So a directory listing needs no disk access.
- TNFSD answers a retried request with the same reply again. FujiNet's TNFS
  client retries after 2 seconds with no answer.
- FujiNet's TCP server reports "connected" both while the client is there and,
  after it has gone, when a new client is already waiting. So when nothing has
  arrived for a few polls, TNFSD sends `NET_CONTROL` (accept). A NAK means the
  client is still there. An ACK means a new client has taken over: TNFSD ends
  the old session and starts the new one. Before v0.5, a client that connected
  again at once could leave TNFSD waiting for ever on the old connection.
- Newer FujiNet firmware refuses `NET_CONTROL` while the old client looks
  connected, also when a new client waits
  ([fujinet-firmware #1993](https://github.com/FujiNetWIFI/fujinet-firmware/pull/1993)).
  STATUS then shows error 205. A machine that lost power can look connected for
  hours. So TNFSD counts these refusals. After 600 of them with nothing received,
  it sends `NET_CLOSE_CLIENT` (`63H`) and shows `Client silent too long --
  dropped.` A FujiNet client that was only idle connects again by itself, but
  any file that it had open is closed.
- Every reply from FujiNet is checked: its length, its checksum, a time limit
  between bytes, and the most bytes it can hold.

Why not UDP, the usual TNFS transport? On the RS232 `N:` device, UDP does not keep
datagram boundaries. Live tests in September 2026 showed this on a real adapter.
TCP works, and FujiNet's TNFS client tries it first.

## What was tested

- **Server:** a real Altair 8800c with a FujiNet RS232 adapter, serving drive A.
  The adapter ran a firmware build from `fujinet-firmware` source, September 2026.
- **Client:** `altairsim` with FujiNet-PC, running `FUJIDIR`, `FUJIGET` and
  `FUJIPUT`.
- **v0.4 (the IP address line):** the real 8800c, and also `altairsim` with
  FujiNet-PC as the server.

| Test | Result |
|---|---|
| `FUJIDIR` of the root | all 40 files, with sizes |
| `FUJIGET` of a 76160-byte file (several directory extents) | same data as a direct TNFS read |
| `FUJIPUT` of a 56494-byte file, then a read back | byte-identical, then `^Z` padding |
| `FUJIGET` of a missing file | `not found` on the client |
| Directory listing of 37 files | 42 ms |
| Read speed | about 145 ms for each 512 bytes |
| v0.4 `Connect to` line, real adapter | its real IP address |
| v0.4 `Connect to` line, FujiNet-PC | `127.0.0.1` |
| Real 8800c `FUJIDIR` to a TNFSD on FujiNet-PC, through the host's IP address | all files listed |
| Two FujiNet-PC instances on one host, TNFSD on each | the second gets `refused to listen` |

A scripted TNFS client on a Mac also tested each command on its own, and the
error replies.

**v0.5 (2026-10-13)**, on `altairsim` with FujiNet-PC and on the real 8800c
(FujiNet RS232 adapter, upstream firmware `3d9722fc1`, 76800 baud):

| Test | Result |
|---|---|
| The scripted TNFS client, every command and error reply | all pass (both) |
| Six client connections, each one at once after the last | all served (both). v0.4 stopped after the first. |
| `FUJIGET` of a 5248-byte file from TNFSD | byte-identical (both) |
| `FUJIPUT` of a 92288-byte file to TNFSD, then read back | byte-identical (both) |
| A client disconnects during an upload over an existing file | the old file is kept, no `$$$` file left |
| FujiNet-PC stopped while TNFSD runs | `FujiNet stopped answering. Closed.` after 17 s |

**v0.6 (2026-12-18).** "New" is FujiNet-PC built from `fujinet-firmware`
`366eb76dd`. "Old" is FujiNet-PC `8f7231a78`. Both ran with `altairsim`. "Real" is a
CompuPro 8085/88 machine at 2 MHz with a FujiNet RS232 adapter (firmware
`3d9722fc1`, 76800 baud). v0.6 was not tested on a real adapter with the newer
firmware.

| Test | New | Old | Real |
|---|---|---|---|
| The scripted TNFS client, every command and error reply | pass | pass | pass |
| Six client connections, each one at once after the last | all served | all served | all served |
| A second client connects while the first is silent during an upload | served after 63 s (v0.5: no answer in 40 s) | served after 1.7 s | served after 1 s |
| The file that the silent client was replacing | old file kept | old file kept | old file kept |
| A client that sends one request every 20 s, for 80 s | not dropped | not dropped | not run |
