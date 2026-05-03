# Useful Technical Patterns

> code patterns and approaches that come up often
> last updated: 2026-05-03

## API Patterns

**GitHub API with Node.js (no dependencies):**
```javascript
const https = require('https');
const fs = require('fs');
const creds = fs.readFileSync('/root/.git-credentials', 'utf8').trim();
const match = creds.match(/https:\/\/([^@]+)@github/);
const pat = match ? match[1] : '';
// use pat in Authorization header
```

**CodeRabbit interaction:**
- POST to `/repos/{owner}/{repo}/issues/{number}/comments` with `@coderabbitai` commands
- GET `/repos/{owner}/{repo}/pulls/{number}/comments` for inline review comments
- GET `/repos/{owner}/{repo}/issues/{number}/comments` for issue-level comments
- Rate limit: 10 reviews per cycle, refill every ~6 minutes

## Known Environment Issues

- **Aliyun mirrors down:** `mirrors.cloud.aliyuncs.com` unreachable
  - Fix: switch to `archive.ubuntu.com` + `security.ubuntu.com`
  - Backup original at `/etc/apt/sources.list.bak`
- **xtradeb PPA timeout:** `ppa.launchpadcontent.net/xtradeb/apps` - non-essential, skip it
- **gh CLI install:** GPG key needs manual placement at `/usr/share/keyrings/githubcli-archive-keyring.gpg`

## Ephemeral Workspace Notes

- workspace resets every ~1 hour
- only GitHub persistence survives
- HANDOFF.md is the most critical file
- don't rely on anything in memory/ or projects/ unless pushed
- git credentials in ~/.git-credentials survive if not in workspace
