# SciNote Development Environment

## Ruby Environment

This project uses **rbenv** with Ruby 3.4.8. Always set the PATH before running Ruby/Rails commands:

```bash
export PATH=~/.rbenv/versions/3.4.8/bin:$PATH
```

Or source rbenv properly:

```bash
eval "$(~/.rbenv/bin/rbenv init -)"
```

## Starting the Server

The Rails server runs via tmux. To start:

```bash
export PATH=~/.rbenv/versions/3.4.8/bin:$PATH
cd /home/horner/scinote-web
bin/rails server -b 0.0.0.0 -p 3000
```

The server runs on `https://scinote-dev.os.mieweb.org` (proxied from port 3000).

## Important: Do NOT Use Docker

This development environment runs **natively without Docker**. Do not use:
- `docker-compose`
- `docker compose`
- Any containerized commands

All commands should be run directly with `bundle exec`.

## Background Jobs (Delayed Job)

The `daemons` gem is not installed, so use rake to process jobs:

```bash
export PATH=~/.rbenv/versions/3.4.8/bin:$PATH
bundle exec rake jobs:workoff
```

## Environment Variables

Key environment variables (set in `~/.bashrc`):

```bash
export WEB_SERVER_URL=https://scinote-dev.os.mieweb.org
```

This configures email links to use the correct host instead of `localhost`.

## Common Commands

```bash
# Rails console
bundle exec rails console

# Run migrations
bundle exec rails db:migrate

# Run tests
bundle exec rspec

# Process background jobs
bundle exec rake jobs:workoff

# Check pending jobs count
bundle exec rails runner "puts Delayed::Job.count"
```
