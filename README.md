# PostHog Nginx Logs

Ship nginx access and error logs from a VPS to PostHog Logs using OpenTelemetry Collector Contrib.

## 📦 Files

- `config.yaml` - OpenTelemetry Collector config for nginx log forwarding.
- `.env.example` - Template for the required PostHog token.
- `.gitignore` - Keeps local secrets and logs out of git.
- `/etc/otelcol-contrib/otelcol-contrib.env` - VPS-only env file that stores the PostHog project token.

## 🧭 What This Monitors

The collector tails these files:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
/var/log/nginx/fieldforms.access.log
/var/log/nginx/fieldforms.error.log
/var/log/nginx/sierrageotech_dashboard.access.log
/var/log/nginx/sierrageotech_dashboard.error.log
/var/log/nginx/spyke.access.log
/var/log/nginx/spyke.error.log
```

Logs are grouped in PostHog by `service.name`:

```text
nginx
fieldforms-nginx
sierrageotech-dashboard-nginx
spyke-nginx
```

## 🔑 Get Your PostHog Project Token

In PostHog, go to:

```text
Project Settings -> Project Variables -> Project API key
```

Use the project API key that starts with:

```text
phc_
```

Do not use a personal API key.

## 🛠 Install OpenTelemetry Collector Contrib

SSH into the VPS:

```bash
ssh user@your-vps-ip
```

Install the collector:

```bash
cd /tmp

curl -L -o otelcol-contrib.deb \
  https://github.com/open-telemetry/opentelemetry-collector-releases/releases/latest/download/otelcol-contrib_0.127.0_linux_amd64.deb

sudo dpkg -i otelcol-contrib.deb
```

If that URL fails because the version changed, get the latest `otelcol-contrib_*_linux_amd64.deb` from:

```text
https://github.com/open-telemetry/opentelemetry-collector-releases/releases
```

## ⚙️ Create The Env File

The real env file should not be committed because it contains a secret token. This repo includes `.env.example` as the template.

On the VPS:

```bash
sudo mkdir -p /etc/otelcol-contrib
sudo nano /etc/otelcol-contrib/otelcol-contrib.env
```

Add:

```bash
POSTHOG_PROJECT_TOKEN=phc_your_project_token_here
```

Lock down the file:

```bash
sudo chmod 600 /etc/otelcol-contrib/otelcol-contrib.env
```

## 🚚 Upload The Collector Config

From your local machine, inside this repo folder:

```bash
scp config.yaml user@your-vps-ip:/tmp/config.yaml
```

Then SSH into the VPS:

```bash
ssh user@your-vps-ip
```

Install the config:

```bash
sudo cp /tmp/config.yaml /etc/otelcol-contrib/config.yaml
```

## 🧩 Make systemd Load The Env File

On the VPS:

```bash
sudo systemctl edit otelcol-contrib
```

Add:

```ini
[Service]
EnvironmentFile=/etc/otelcol-contrib/otelcol-contrib.env
```

Save and exit.

## 🔐 Allow Reading Nginx Logs

Nginx logs are usually readable by the `adm` group on Ubuntu/Debian.

Add the collector user to `adm`:

```bash
sudo usermod -aG adm otelcol-contrib
```

If your collector service uses a different user, check with:

```bash
systemctl cat otelcol-contrib
```

Look for `User=`.

## ✅ Validate And Restart

Validate the config if the collector binary supports it:

```bash
otelcol-contrib validate --config /etc/otelcol-contrib/config.yaml
```

Restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart otelcol-contrib
sudo systemctl enable otelcol-contrib
```

Check status:

```bash
sudo systemctl status otelcol-contrib
```

Check collector logs:

```bash
sudo journalctl -u otelcol-contrib -n 100 --no-pager
```

Follow logs live:

```bash
sudo journalctl -u otelcol-contrib -f
```

## 🧪 Generate Test Logs

Run requests against your sites:

```bash
curl -I https://your-domain.com
curl https://your-domain.com/this-should-404
```

Confirm nginx wrote the logs:

```bash
sudo tail -n 20 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/fieldforms.access.log
sudo tail -n 20 /var/log/nginx/fieldforms.error.log
```

## 📊 View Logs In PostHog

Go to:

```text
PostHog -> Logs
```

Useful filters:

```text
service.name = fieldforms-nginx
service.name = spyke-nginx
service.name = sierrageotech-dashboard-nginx
service.name = nginx
```

Useful searches:

```text
404
500
upstream
connect() failed
permission denied
timeout
```

## 🌍 PostHog Region

This config uses the US PostHog endpoint:

```text
https://us.i.posthog.com/i/v1/logs
```

If your PostHog project is in the EU, change the exporter endpoint in `config.yaml` to:

```text
https://eu.i.posthog.com/i/v1/logs
```

## 🧯 Troubleshooting

Check that the token is available to systemd:

```bash
sudo systemctl show otelcol-contrib --property=Environment
```

Check file permissions:

```bash
ls -la /var/log/nginx/
id otelcol-contrib
```

Check service errors:

```bash
sudo journalctl -u otelcol-contrib -n 200 --no-pager
```

Common issues:

- Wrong PostHog token. It should start with `phc_`.
- Wrong PostHog region. Use US or EU endpoint based on your project.
- Collector user cannot read `/var/log/nginx/*.log`.
- The systemd override was not applied. Run `sudo systemctl daemon-reload`.
- No new log lines have been written since the collector started. This config uses `start_at: end`.
