# SciNote Development Server Setup

## Overview

The Rails/Puma server and Delayed Job worker run as **systemd user services** under the `horner` account. They start automatically on boot (no login required) and restart on failure.

- **URL:** https://scinote-dev.os.mieweb.org (proxied from port 3000)
- **Ruby:** 3.4.8 via rbenv (`~/.rbenv/versions/3.4.8/`)
- **Rails env:** development
- **Web service file:** `~/.config/systemd/user/scinote-web.service`
- **Worker service file:** `~/.config/systemd/user/scinote-worker.service`
- **Web logs:** `~/scinote-web/log/puma.log`
- **Worker logs:** `~/scinote-web/log/delayed_job.log`

## Key Configuration

- **Lingering** is enabled (`loginctl enable-linger horner`) so systemd user services start at boot without a login session.
- **No Docker** — everything runs natively with `bundle exec`.
- **No precompiled assets** — Sprockets serves assets dynamically in development. Do not run `rake assets:precompile`; if `public/assets/` exists with a stale manifest, remove it.

## Common Commands

```bash
# Check service status
systemctl --user status scinote-web
systemctl --user status scinote-worker

# Restart
systemctl --user restart scinote-web
systemctl --user restart scinote-worker

# Stop
systemctl --user stop scinote-web
systemctl --user stop scinote-worker

# View logs
journalctl --user -u scinote-web
journalctl --user -u scinote-worker
# or
tail -f ~/scinote-web/log/puma.log
tail -f ~/scinote-web/log/delayed_job.log

# Reload service file after editing it
systemctl --user daemon-reload

# Rails console
export PATH=~/.rbenv/versions/3.4.8/bin:$PATH
cd ~/scinote-web
bundle exec rails console

# Process background jobs manually (one-shot)
bundle exec rake jobs:workoff

# Check pending jobs count
bundle exec rails runner "puts Delayed::Job.count"
```

## Environment Variables

Set in the service file and `~/.bashrc`:

| Variable | Value |
|---|---|
| `WEB_SERVER_URL` | `https://scinote-dev.os.mieweb.org` |
| `RAILS_ENV` | `development` |
| `PATH` | Includes `~/.rbenv/versions/3.4.8/bin` |
