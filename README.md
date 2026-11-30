# WebLogic 15.1.1 on Docker: 1 Admin Server + 2 Managed Servers

This runs an Admin Server and a cluster of two Managed Servers, each in its own container, using SSL
and secured production mode. It takes **one command for the Admin Server** and **one command for the
Managed Servers**. Passwords and other secrets are passed as Docker secrets. They're never stored in a
Docker volume or an image, and `docker inspect` doesn't show them.

The managed servers run under WebLogic **Node Manager**, so you can **stop and start them from the
console** (browser: `https://127.0.0.1:9002/rconsole`) while their containers keep running. See
[Start and stop from the console](#start-and-stop-from-the-console).

Tested 2026-11-27 on Docker Desktop for Windows with image `15.1.1.0-generic-jdk21-ol9`.

**Quick reference (after setup):**
```powershell
docker compose --env-file domain.properties up -d --wait admin
```
```powershell
docker compose --env-file domain.properties up -d --wait ms1 ms2
```

---

## Setup on a new PC

Allow about 15 minutes, most of it for the image download (about 1.5 GB).

### Step 1: Install Docker

- **Windows/macOS:** install Docker Desktop and start it.
- **Linux:** install Docker Engine and the Compose plugin.

Check it works. You need Compose v2.20 or newer:
```powershell
docker compose version
```

### Step 2: Get access to the Oracle image (one time per Oracle account)

1. Sign in at https://container-registry.oracle.com with a free Oracle account.
2. Open **Middleware → weblogic**, choose your language and click **Continue** to accept the license.
   A green checkmark should appear.
3. Click your email at the top right, choose **Auth Token**, then **Generate Secret Key**. Copy the token
   now, because it's shown only once.
4. Log Docker in. Use your Oracle email as the **Username** and **paste the token** as the
   **Password**, not your Oracle password:
   ```powershell
   docker login container-registry.oracle.com
   ```
   Wait for `Login Succeeded`.
5. Download the image:
   ```powershell
   docker pull container-registry.oracle.com/middleware/weblogic:15.1.1.0-generic-jdk21-ol9
   ```

### Step 3: Unzip the project

Unzip `weblogic-docker.zip`, then open a terminal **in the unzipped folder**, the one that contains
`docker-compose.yml`. Run every command below from that folder.

### Step 4: Set names and ports (not secret)

```powershell
copy domain.properties.example domain.properties
```
(Linux/macOS: `cp domain.properties.example domain.properties`)

Then edit `domain.properties`:

| Setting | Example | Meaning |
|---|---|---|
| `DOMAIN_NAME` | `prod_domain` | WebLogic domain name |
| `CLUSTER_NAME` | `cluster1` | cluster of the two managed servers |
| `ADMIN_PORT` | `9002` | admin console / administration port (HTTPS) |
| `MS1_NAME`, `MS1_PORT` | `app-node-a`, `8501` | managed server 1: name and HTTPS port |
| `MS2_NAME`, `MS2_PORT` | `app-node-b`, `8502` | managed server 2: name and HTTPS port |
| `ADMIN_MEM_ARGS` | `-Xms512m -Xmx1g` | Java memory (heap) of the Admin Server |
| `MS1_MEM_ARGS` | `-Xms1g -Xmx2g` | Java memory of managed server 1 |
| `MS2_MEM_ARGS` | `-Xms1g -Xmx2g` | Java memory of managed server 2 |

Names must be lowercase letters, digits and hyphens, because they're also the container host names.

### Step 5: Set the secrets

```powershell
mkdir secrets
copy secrets.example\* secrets\
```
(Linux/macOS: `mkdir secrets && cp secrets.example/* secrets/`)

Edit the three files in `secrets\`:

| File | Contents |
|---|---|
| `admin.properties` | `username=...` and `password=...` for the WebLogic administrator. The password needs at least 8 characters, including a digit or special character. No spaces or quotes. |
| `keystore_password` | One line: the password protecting the server's private key. |
| `app.env` | Your application environment variables, one `KEY=VALUE` per line. Use an empty file if you have none. |

**Linux only:** let the container user read them:
```bash
chmod 644 secrets/*
```

### Step 6: Certificates

**For testing**, create a self-signed certificate (one time; it writes `identity.p12` and `trust.p12` into `secrets\`):
```powershell
docker compose --env-file domain.properties run --rm test-certs
```
If you change `MS1_NAME` or `MS2_NAME` later, run it again.

**For production**, see [Using your own certificate](#using-your-own-certificate).

### Step 7: Start the Admin Server

```powershell
docker compose --env-file domain.properties up -d --wait admin
```
The first time, this creates the domain, which takes about 1 minute. The admin, both managed servers,
the cluster and SSL are all built from `domain.properties` and `secrets\`. The domain-building steps
live inside `docker-compose.yml`, so no other file is needed. On later runs it just starts the existing
domain. The command returns once the Admin Server is healthy.

### Step 8: Start the Managed Servers

```powershell
docker compose --env-file domain.properties up -d --wait ms1 ms2
```

### Step 9: Check

```powershell
docker compose --env-file domain.properties ps
```
All three should show `(healthy)`.

- **Console (browser):** https://127.0.0.1:9002/rconsole. It's reachable from this PC only. Log in
  with the user from `secrets\admin.properties`. With the test certificate your browser shows a
  warning. The WebLogic Remote Console desktop app also works, connected to https://127.0.0.1:9002.
- **Applications:** `https://<this-pc>:<MS1_PORT>` and `https://<this-pc>:<MS2_PORT>` (8501 and 8502
  in the example). Until you deploy an app, these return 404, which is normal.

To confirm both managed servers joined the cluster rather than running on their own, run this for
each managed server, using your `MS1_NAME` and `MS2_NAME` (`app-node-a` in the example). It should
print **nothing**:
```powershell
docker logs app-node-a 2>&1 | Select-String BEA-150018
```
(Linux/macOS: `docker logs app-node-a 2>&1 | grep BEA-150018`)

Right after a managed server restarts, the admin can list it twice in the cluster for about 20 seconds.
That's normal WebLogic behaviour.

---

## Daily use

Run these from the project folder:

| Task | Command |
|---|---|
| Start admin | `docker compose --env-file domain.properties up -d --wait admin` |
| Start managed servers | `docker compose --env-file domain.properties up -d --wait ms1 ms2` |
| Status | `docker compose --env-file domain.properties ps` |
| Logs | `docker compose --env-file domain.properties logs -f ms1` |
| Stop managed servers | `docker compose --env-file domain.properties stop ms1 ms2` |
| Stop admin | `docker compose --env-file domain.properties stop admin` |
| Stop everything (keeps the domain) | `docker compose --env-file domain.properties down` |
| Stop / start one managed server, container keeps running | **Shutdown** / **Start** in the console (see below) |

- **Start order:** admin first, then managed servers. The managed-server command waits for the admin,
  and starts it if it isn't running.
- **Restart on its own:** containers restart automatically after a Docker restart. A crashed managed
  server is restarted by Node Manager inside its container.

## Start and stop from the console

Each managed container runs **Node Manager** as its main process, and the managed server runs under
it. This is what lets the console start servers. (WebLogic 15.1.1 has no classic Administration
Console; its console is the **WebLogic Remote Console**.)

**Where the console is:**
- **Browser:** https://127.0.0.1:9002/rconsole, deployed on the Admin Server when the domain is created.
- **Desktop app:** the WebLogic Remote Console app, connected to https://127.0.0.1:9002.

Log in with `secrets\admin.properties`. Servers are listed under the domain's **Environment →
Servers**, and the server-control page has **Start** and **Shutdown**.

**What happens in each case** (all tested on 2026-11-27; the console calls the same admin REST API the
test used):

| You do | What happens |
|---|---|
| **Shutdown** in the console | The server stops. Its container **keeps running** (Node Manager stays up). After about 45 s it shows `unhealthy` because the server is down. Docker doesn't restart it, and the other managed server keeps running. |
| **Start** in the console | Node Manager starts the server again, with the same memory and `app.env` settings, and it rejoins the cluster. |
| The server crashes | Node Manager restarts it automatically. The container isn't restarted. |
| `docker compose ... stop ms1` | The server shuts down first, then Node Manager. The admin shows it as SHUTDOWN. |
| `docker compose ... up -d --wait ms1` / container start / Docker restart | The container asks the admin to start the server (retrying for a few seconds if needed). **This applies even if you had stopped it in the console.** |

You can also do this by script (PowerShell example, with the same API the console uses):
```powershell
curl.exe -sk -u USER:PASS -X POST -H "X-Requested-By: me" -H "Content-Type: application/json" -d "{}" https://127.0.0.1:9002/management/weblogic/latest/domainRuntime/serverLifeCycleRuntimes/app-node-a/shutdown
```
Use `/start` in place of `/shutdown` to start the server again.

The Admin Server itself can't be started from the console (the console runs on it). Use the Step 7
command.

## Changing things later

- **Names or ports:** these are written into the domain when it's created, so the domain must be
  recreated. Run the command below, which **deletes the domain, its configuration and its logs**, then
  re-run Step 6 (test certs) and Steps 7–8:
  ```powershell
  docker compose --env-file domain.properties down -v
  ```
- **`app.env` or certificates:** edit the file, then recreate the containers. A plain `up` does
  **not** notice changed secret files, so `--force-recreate` is needed. The domain is kept.
  ```powershell
  docker compose --env-file domain.properties up -d --wait --force-recreate admin
  ```
  ```powershell
  docker compose --env-file domain.properties up -d --wait --force-recreate ms1 ms2
  ```
  If only `app.env` changed, the second command alone is enough.
- **Admin password:** first change it inside WebLogic (console: Security Realms → myrealm → Users),
  then update `secrets\admin.properties` and run the two `--force-recreate` commands above. If you only
  edit the file, the servers won't start.

## Java memory

Each server has its own line in `domain.properties`: `ADMIN_MEM_ARGS`, `MS1_MEM_ARGS`, `MS2_MEM_ARGS`.
`-Xms` is the starting heap and `-Xmx` the maximum. You can add other JVM options on the same line:
```
MS1_MEM_ARGS=-Xms1g -Xmx2g
MS2_MEM_ARGS=-Xms2g -Xmx4g -XX:+UseG1GC -XX:MaxMetaspaceSize=512m
```
To apply a change, recreate only the affected server(s). The domain is kept:
```powershell
docker compose --env-file domain.properties up -d --wait --force-recreate ms1 ms2
```
Use `--force-recreate admin` for `ADMIN_MEM_ARGS`. Each container needs roughly its `-Xmx` plus
300–500 MB, so keep the total of all three under the memory Docker is allowed to use (Docker Desktop:
Settings → Resources). Check the values in use with:
```powershell
docker stats --no-stream
```

If `MS1_MEM_ARGS` or `MS2_MEM_ARGS` is missing, that server falls back to `MS_MEM_ARGS` (older
`domain.properties` files), and then to `-Xms1g -Xmx2g`.

## Using your own certificate

Put these two files into `secrets\` instead of running `test-certs`:

- **`identity.p12`:** your server certificate and private key in PKCS12 format. The alias must be
  `wls-identity`, and the password must be the one in `secrets\keystore_password`. The certificate must
  be valid for these names: `wlsadmin`, `wlsadmin.wls-net`, `<MS1_NAME>`, `<MS1_NAME>.wls-net`,
  `<MS2_NAME>`, `<MS2_NAME>.wls-net`, `localhost`, plus your real host name.
  ```bash
  openssl pkcs12 -export -inkey server.key -in server.crt -certfile ca.crt -name wls-identity -out secrets/identity.p12
  ```
- **`trust.p12`:** your CA certificate, in a trust store **without a password**. It holds only public
  certificates, so no password is needed anywhere.
  ```bash
  keytool -J-Dkeystore.pkcs12.certProtectionAlgorithm=NONE -J-Dkeystore.pkcs12.macAlgorithm=NONE -importcert -noprompt -alias ca -file ca.crt -keystore secrets/trust.p12 -storetype PKCS12 -storepass changeit
  ```

## SSL and secured production mode

The domain is created in WebLogic's **secured production mode** (`ServerStartMode=secure`). Tested
2026-11-27:

| | Result |
|---|---|
| All ports (admin 9002, managed 8501/8502) | HTTPS only, TLS 1.3. TLS 1.1 is rejected. |
| Plain HTTP / port 7001 | Closed on every server |
| Admin ↔ managed server traffic | TLS with hostname verification, on the administration port |
| REST / management without a login or with a wrong password | 401 |
| Management on the application ports | 403 (administration port only) |
| Secure mode flags | `secureModeEnabled: true`, `restrictiveJMXPolicies: true` |

**Expected warnings in the logs** (they're not errors):
- `BEA-091033` "No dedicated network channel configured for HTTPS traffic": secure-mode advice to add a
  separate HTTPS channel for external traffic. It's optional; the managed ports already serve HTTPS only.
- `BEA-090960` / `BEA-090924` on the managed servers: printed for a moment at startup, before the
  server has read its SSL config. Harmless.
- `start request for <name>: HTTP 400` followed by `HTTP 200`, and on the admin
  `BEA-300048 … UnknownHostException: <name>`: right after a managed container restarts, Docker's DNS
  and the admin need a few seconds to see it again. The container retries, and the 200 is what counts.
- `BEA-000123 Conflict start` (cluster/JNDI) right after a managed server **crashed** and was
  restarted: the other member still holds the dead instance's entries for a moment. It clears by
  itself.

## How the secrets are protected

- **Docker secrets:** every file in `secrets\` is passed as a Docker secret, mounted **read-only** at
  `/run/secrets/...` inside the containers. They aren't in any volume or image, and `docker inspect`
  doesn't show them.
- **Admin password:** WebLogic saves the admin user in its own security store (hashed) when the domain
  is created. At every start, the login file is copied into a **RAM-only** folder (`/run/wls`), where
  WebLogic encrypts it. Nothing is written to disk, and it's gone when the container stops.
- **`app.env`:** loaded into each server's process environment at start, so your apps read the values
  as normal environment variables. They aren't on any command line and aren't in `docker inspect`.
- **What's in the domain volume:** only WebLogic's encrypted (`{AES256}`) or hashed values. No
  plaintext passwords. Node Manager keeps its own login file at
  `servers/<name>/data/nodemanager/boot.properties`, with user and password `{AES256}`-encrypted.
- **Node Manager:** its settings, including the keystore passphrase, are written into **RAM only**
  (`/run/wls/nm`) at every start, and Node Manager encrypts the passphrase there (`{AES256}`). It
  listens only on the internal Docker network (port 5556, not published), with SSL and your
  certificate, and accepts only the admin login.
- **Keep `secrets\` private:** `secrets\` and `domain.properties` are in `.gitignore`. Don't commit,
  email or zip them.

## Files

**In the zip:**

| File | What it is |
|---|---|
| `README.md` | This guide |
| `docker-compose.yml` | The containers `admin`, `ms1`, `ms2`, plus helpers `volume-init` and `test-certs`. The admin's start command also builds the domain on first start. |
| `domain.properties.example` | Template for names, ports and memory |
| `secrets.example\` | Templates for `admin.properties`, `keystore_password`, `app.env` |
| `.gitignore` | Keeps `secrets\` and `domain.properties` out of git |

**Created by you during setup (not in the zip):**

| File | Created in | Secret? |
|---|---|---|
| `domain.properties` | Step 4 | no |
| `secrets\admin.properties`, `secrets\keystore_password`, `secrets\app.env` | Step 5 | **yes** |
| `secrets\identity.p12` | Step 6 (or your CA) | **yes** |
| `secrets\trust.p12` | Step 6 (or your CA) | no (public certificates only) |

**Created by Docker:** the volume `wls-domain` (the domain itself), the network `wls-net`, and the
containers `wlsadmin`, `<MS1_NAME>` and `<MS2_NAME>`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `docker login`: `unauthorized` | Use the **Auth Token** as the password, not your Oracle password (Step 2). |
| `docker pull`: `unauthorized` or `authentication required` | Log in first, and accept the license on the weblogic page (Step 2). |
| `secret ... file not found` or `no such file` | A file is missing in `secrets\`. Do Steps 5–6. |
| Admin never becomes healthy | `docker logs wlsadmin`. A bad password in `admin.properties` stops domain creation. To retry, run `docker compose --env-file domain.properties down -v` (deletes the domain), then Step 7. |
| Managed server log shows `BEA-150018` or "Boot identity not valid" | It couldn't reach the admin over TLS. Check that the certificate has the `.wls-net` names (Step 6) and that the admin is healthy, then re-run Step 8. |
| `port is already allocated` | Change the port in `domain.properties`, then `down -v` and start again. |
| `/weblogic/ready` returns 403 on the managed ports | Normal. It only answers on the admin port. |
| Edited `app.env` or a secret, but nothing changed | Use `--force-recreate` (see [Changing things later](#changing-things-later)). |
| Managed container `unhealthy` | Expected while its server is stopped from the console. Start it from the console, or run Step 8. |
| Console **Start** fails / admin log `BEA-300048 Unable to start the server` (and it doesn't recover) | The managed container isn't running. Run Step 8. A domain created **before** this Node Manager version has no machines configured: recreate it with `down -v` (deletes the domain), then Steps 7–8. |
