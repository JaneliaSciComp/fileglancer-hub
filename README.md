# fileglancer-hub

Scripts and configuration files for deploying Fileglancer in production at Janelia. This deploys the [fileglancer](https://github.com/JaneliaSciComp/fileglancer) FastAPI server behind Uvicorn, as well as an Nginx reverse proxy server.

## Development Deployment

This assumes you have a working [Pixi](https://pixi.sh) installation.

1. Clone this repository

```bash
git clone git@github.com:JaneliaSciComp/fileglancer-hub.git
cd fileglancer-hub
```

2. Start the Fileglancer server

```bash
pixi run start
```

## Production Deployment

When working with a shared server, make sure to set your umask so that everything is writeable by the group:

```bash
umask 002
```

### Fileglancer Installation

Production uses privilege separation: the web application runs as an unprivileged `fileglancer` service account, and a small root `fileglancer-supervisor` process is the only privileged component — it spawns the per-user (setuid) workers and hands the web app a socket per request.

1. Download and install Pixi into `/usr/local/bin`

```bash
curl -fsSL https://pixi.sh/install.sh | sh
sudo cp $HOME/.pixi/bin/pixi /usr/local/bin/
```

2. Create the working directories

```bash
sudo install -d -m 2775 -o $USER -g $(id -gn) /opt/deploy /opt/data
mkdir -p /opt/deploy/fileglancer-hub
mkdir -p /opt/data/fileglancer # optional, if you want to use a sqlite database
```

3. Create the `fileglancer` service account that the web application runs as:

```bash
sudo groupadd --system fileglancer
sudo useradd --system --gid fileglancer --home-dir /opt/data/fileglancer --shell /sbin/nologin fileglancer
sudo chown -R fileglancer:fileglancer /opt/data/fileglancer
```

**Important:** the `fileglancer` account must NOT be a member of the group that owns `/opt/deploy` (the deploy group). The supervisor executes the deployed code as other users, so that code must not be writable by the web-app account; the supervisor warns at startup if this invariant is violated.

4. Clone the repository into `/opt/deploy/fileglancer-hub`

```bash
cd /opt/deploy/
git clone git@github.com:JaneliaSciComp/fileglancer-hub.git
cd fileglancer-hub
```

Then install the Pixi environment as yourself (the deploy user). The services run `pixi run --as-is`, which never installs or updates the environment: the `fileglancer` account cannot write to this directory, and root must not leave root-owned files in it.

```bash
pixi install --frozen
```

5. Create a file at `/opt/deploy/fileglancer-hub/.env` with the following content (modify the `FGC_EXTERNAL_PROXY_URL` to use the server hostname):

```bash
FGC_EXTERNAL_PROXY_URL=https://fileglancer-dev.int.janelia.org/files

FGC_DB_URL=sqlite:////opt/data/fileglancer/sqlite.db
# FGC_DB_URL=postgresql://<username>:<password>@<host>:<port>/<database>
FGC_DB_POOL_SIZE=5
FGC_DB_MAX_OVERFLOW=0

FGC_LOG_LEVEL=DEBUG

FGC_ATLASSIAN_URL=https://wikis.janelia.org
FGC_ATLASSIAN_USERNAME=<username here>
FGC_ATLASSIAN_TOKEN=<token here>

FGC_ENABLE_OKTA_AUTH=True // set to False to enable simple insecure auth for testing

FGC_OAUTH_CLIENT_ID=<client id from okta>
FGC_OAUTH_CLIENT_SECRET=<client secret from okta>
FGC_OAUTH_DOMAIN=<okta domain, e.g. hhmi.okta.com>
FGC_OAUTH_CALLBACK_DOMAIN=<the domain of the hub, e.g. fileglancer.int.janelia.org>

FGC_USE_ACCESS_FLAGS=true
FGC_CLUSTER__EXECUTOR=lsf
FGC_SUPERVISOR_MODE=external
FGC_SUPERVISOR_SOCKET=/run/fileglancer/supervisor.sock
```

The file holds secrets but must stay readable by the service account:

```bash
sudo chown root:fileglancer /opt/deploy/fileglancer-hub/.env
sudo chmod 0640 /opt/deploy/fileglancer-hub/.env
```

6. Install the systemd service files

```bash
sudo cp fileglancer-supervisor.service /etc/systemd/system/fileglancer-supervisor.service
sudo cp fileglancer.service /etc/systemd/system/fileglancer.service
```

The supervisor unit sources `/misc/lsf/conf/profile.lsf` so that workers get the LSF environment and `bsub` on their `PATH`. Change that path in `ExecStart` if LSF is installed elsewhere.

7. Enable the services

```bash
sudo systemctl enable fileglancer-supervisor fileglancer
```

8. Start the services

```bash
sudo systemctl start fileglancer-supervisor
sudo systemctl start fileglancer
```

### Virtual OME-Zarr for image files

Fileglancer serves image files (TIFF, MRC, CZI and others) as virtual OME-Zarr through [zarrbridge](https://github.com/JaneliaSciComp/zarrbridge), which `pixi.toml` installs with fileglancer's `zarrbridge` extra. Nothing else needs configuring: the supervisor starts one zarrbridge process per user, as that user, on a socket in `/run/fileglancer`, and stops it when it has been idle. Each one is listed by `fileglancer-supervisor status`.

zarrbridge builds a multiscale pyramid the first time a file is opened, and caches it in a `.zarrbridge` directory beside the file when the user can write there, otherwise under the user's `~/.cache/zarrbridge`.

### NGINX Reverse Proxy Installation

1. Install nginx

```bash
sudo yum install nginx
```

2. Copy the nginx configuration file to `/etc/nginx/conf.d/fileglancer.conf`

```bash
sudo cp nginx.conf /etc/nginx/conf.d/fileglancer.conf
```

3. Set up the static path for the Fileglancer assets

```bash
find /opt/deploy/fileglancer-hub/ -name "assets"
```

Use this path to replace the `<path_to_fileglancer_assets>` placeholder in the Nginx configuration file (`/etc/nginx/conf.d/fileglancer.conf`).

```bash
find /opt/deploy/fileglancer-hub/ -name "ui"
```

Use this path to replace the `<path_to_fileglancer_ui_directory>` placeholder in the Nginx configuration file (`/etc/nginx/conf.d/fileglancer.conf`).

4. Build and serve Neuroglancer

Clone and build Neuroglancer from source (requires npm):

```bash
cd /opt/deploy
git clone https://github.com/google/neuroglancer.git
cd neuroglancer
npm install
npm run build
```

The build output lands in `/opt/deploy/neuroglancer/dist/client`. The `/neuroglancer/`
location block in `nginx.conf` serves this directory directly. If you built to a
different path, update the `alias` in both `/neuroglancer/` blocks accordingly.

Neuroglancer's hashed assets are served with `expires max`, but its `index.html`
is unhashed. The `location ~ ^/neuroglancer/(index\.html)?$` block sends
`Cache-Control: no-cache` on the entry point so browsers revalidate it on every
load. Without it, a browser that cached the index before a Neuroglancer redeploy
keeps requesting the deleted `main.<oldhash>.js` and renders black. After
reloading nginx, check both headers:

```bash
curl -sk -D - -o /dev/null https://<host>/neuroglancer/ | grep -i cache-control                # expect no-cache
curl -sk -D - -o /dev/null https://<host>/neuroglancer/main.<hash>.js | grep -i cache-control   # expect max-age=315360000
```

A user already holding a stale index must open `https://<host>/neuroglancer/` as a
top-level page and hard-reload it once. Hard-reloading a Fileglancer page does not
refresh the iframe document.

On a dev or staging host without its own build, use the commented "Dev/staging
variant" block in `nginx.conf` instead: it proxies production's
`/neuroglancer/` under this host's origin. Its nested `index.html` and `.wasm`
locations are required: `expires max` on the proxy replaces the upstream
`Cache-Control`, and `types` has no effect on proxied responses. Editing Views in the embedded viewer
only works when Neuroglancer is served from the same origin as Fileglancer, so
`instance_template_url` in `viewers.config.yaml` must use this host's name
(for example `https://fileglancer-dev.int.janelia.org/neuroglancer/#!{...}`).
`FGC_NEUROGLANCER_URL` is a local-development passthrough and has no effect
behind nginx, which serves `/neuroglancer/` before the request reaches the app.

5. Disable the default server block

- comment out the default server block in the main Nginx configuration file

```bash
sudo nano /etc/nginx/nginx.conf
```

6. Obtain the SSL certificate for \*.int.janelia.org and install it in `/etc/nginx/certs/`

```bash
sudo mkdir -p /etc/nginx/certs/
sudo cp cert.pem /etc/nginx/certs/default.crt
sudo cp key.pem /etc/nginx/certs/default.key
```

- Make sure the permissions are correct

```bash
sudo chown root:root /etc/nginx/certs/default.crt
sudo chown root:root /etc/nginx/certs/default.key
sudo chmod 644 /etc/nginx/certs/default.crt
sudo chmod 600 /etc/nginx/certs/default.key
```

7. Set up the per-job app-service HTTPS proxy

This lets a browser reach a running app service directly at `https://job-<id>-<mac>.services.int.janelia.org/`. The `<mac>` label is a signature over the job id, keyed by Fileglancer's `session_secret_key`, so the subdomains cannot be enumerated.

- **Wildcard SSL certificate for `*.services.int.janelia.org`** (or `*.services-dev.int.janelia.org` for dev). Install it as:

  ```bash
  sudo cp /path/to/services-cert.pem /etc/nginx/certs/services-wildcard.crt
  sudo cp /path/to/services-key.pem /etc/nginx/certs/services-wildcard.key
  sudo chown root:root /etc/nginx/certs/services-wildcard.crt /etc/nginx/certs/services-wildcard.key
  sudo chmod 644 /etc/nginx/certs/services-wildcard.crt
  sudo chmod 600 /etc/nginx/certs/services-wildcard.key
  ```

  If using Let's Encrypt, optionally symlink instead of copying so renewals stay live:

  ```bash
  sudo ln -sf /etc/letsencrypt/live/services.int.janelia.org/fullchain.pem /etc/nginx/certs/services-wildcard.crt
  sudo ln -sf /etc/letsencrypt/live/services.int.janelia.org/privkey.pem  /etc/nginx/certs/services-wildcard.key
  ```

- **Resolver in `nginx.conf`** — The `resolver 127.0.0.53 valid=30s;` line in the repo is a placeholder. Find the host's real nameservers, edit the line to match, then reload:

  ```bash
  cat /etc/resolv.conf   # nameserver lines
  sudo nano /etc/nginx/conf.d/fileglancer.conf   # update the resolver line
  sudo systemctl reload nginx
  ```

- **`FGC_APPS__SERVICE_PROXY_DOMAIN` in `.env`** — set to the same domain as the DNS record and certificate above (e.g. `services.int.janelia.org`, or `services-dev.int.janelia.org` for dev), then restart the fileglancer service.

- **`FGC_APPS__SERVICE_PROXY_SOURCE_ADDRESS` in `.env`** (optional) — the address nginx on this host connects from, as the compute nodes see it. Find it with `ip route get <compute node IP>` and use the `src` value. Proxied service jobs receive it as `FG_SERVICE_PROXY_ADDRESS`. See `docs/ServiceProxy.md` in the fileglancer repo.

- **`FGC_SESSION_SECRET_KEY` in `.env`** — required once the proxy domain is set; Fileglancer refuses to start without it, because the hostname labels are signed with it. Use a long random string (`openssl rand -hex 32`) and keep it stable: rotating it invalidates every live service URL along with every session.

To verify the certificate nginx is actually serving for a given job hostname (bypasses browser cache):

```bash
openssl s_client -connect job-<id>-<mac>.services.int.janelia.org:443 -servername job-<id>-<mac>.services.int.janelia.org </dev/null 2>/dev/null | openssl x509 -noout -subject
```

8. Enable the service

```bash
sudo systemctl enable nginx
```

9. Start the service

```bash
sudo systemctl start nginx
```

## Administration

### Updating to a new version

First, update to the version of Fileglancer you want to deploy:

```bash
cd /opt/deploy/fileglancer-hub
git pull
pixi install --frozen
```

If `pixi install` fails with a permission error, an older supervisor unit (one without `--as-is`) left root-owned files in the environment. Give them back to the deploy user once, then install again:

```bash
sudo chown -R "$USER": /opt/deploy/fileglancer-hub/.pixi
```

If the systemd unit files changed, copy them to `/etc/systemd/system/` again and run `sudo systemctl daemon-reload`.

Then restart the services:

```bash
sudo systemctl restart fileglancer-supervisor
sudo systemctl restart fileglancer
sudo systemctl restart nginx
```

Make sure to check the logs and smoketest the service to ensure everything came up correctly.

### Hub status checks

```bash
sudo systemctl status fileglancer-supervisor
sudo systemctl status fileglancer
sudo systemctl status nginx
```

To see the supervisor's worker pool (workers by user, leases, queue depth):

```bash
sudo pixi run --manifest-path /opt/deploy/fileglancer-hub/pixi.toml fileglancer-supervisor status
```

### Check the logs of the services

```bash
sudo journalctl -o cat -fu fileglancer
sudo journalctl -o cat -fu fileglancer-supervisor
sudo journalctl -fu nginx
```

### Rolling back to the pre-supervisor layout

If the supervisor misbehaves, the previous (root web app) behavior is available for one release:

1. Set `FGC_SUPERVISOR_MODE=legacy` in `.env` and remove `FGC_SUPERVISOR_SOCKET`.
2. Remove `User=fileglancer`/`Group=fileglancer` and the `Requires`/`After=fileglancer-supervisor.service` lines from `/etc/systemd/system/fileglancer.service` (so it runs as root again), then `sudo systemctl daemon-reload`.
3. Stop the supervisor: `sudo systemctl stop fileglancer-supervisor`.
4. Restart the web app: `sudo systemctl restart fileglancer`.

### Maintenance Mode

The nginx configuration includes maintenance mode functionality that will display a maintenance page when needed.

#### Enabling Maintenance Mode

1. Copy the example maintenance page to the nginx html directory:

```bash
sudo cp maintenance.html.example /etc/nginx/html/maintenance.html
```

2. If desired, edit the maintenance page to uncomment the estimated completion time section:

```bash
sudo nano /etc/nginx/html/maintenance.html
```

Replace `[UPDATE WITH ACTUAL TIME]` with the actual estimated completion time.

3. Reload nginx to activate maintenance mode:

```bash
sudo systemctl reload nginx
```

#### Disabling Maintenance Mode

1. Remove the maintenance page:

```bash
sudo rm /etc/nginx/html/maintenance.html
```

2. Reload nginx:

```bash
sudo systemctl reload nginx
```

**Note:** When maintenance mode is active, all requests to the main site and `/fc/files/` endpoints will show the maintenance page instead of the normal application. Static assets like `/fg/assets/` and `/fg/logo.svg` will continue to work normally to ensure the maintenance page displays correctly.
