# 🚀 Quick Setup Guide — GitHub Profile README for @Ayush-ML

## 📋 What You Need to Do

### 1. Create the Profile Repository
**Go to GitHub and create a new repository named exactly: `Ayush-ML`**
- Must match your username **exactly** (case-sensitive)
- Set to **Public**
- Check "Add a README file" → **NO** (we'll add our own)
- This special repo automatically shows on your profile page

### 2. Add These Files to the Repo

Copy these files from this directory to your new `Ayush-ML` repo:

| File | Purpose |
|------|---------|
| `PROFILE_README.md` → `README.md` | Your main profile README (rename!) |
| `.github/workflows/metrics.yml` | GitHub Action for auto-updating metrics |

### 3. Create a Personal Access Token (Classic)

1. Go to: **Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Click **Generate new token (classic)**
3. Name: `Metrics for Ayush-ML profile`
4. Expiration: `No expiration` (or 1 year)
5. **Scopes to check:**
   - ✅ `repo` (Full control of private repositories)
   - ✅ `read:user` (Read user profile data)
   - ✅ `read:org` (Read org/team membership)
   - ✅ `user:email` (Access email addresses)
6. Click **Generate token**
7. **COPY THE TOKEN NOW** — you won't see it again!

### 4. Add Token as Repository Secret

1. Go to your new `Ayush-ML` repo
2. **Settings → Secrets and variables → Actions**
3. Click **New repository secret**
4. Name: `METRICS_TOKEN`
5. Secret: **Paste your token**
6. Click **Add secret**

### 5. Enable GitHub Actions

1. In your `Ayush-ML` repo: **Settings → Actions → General**
2. Under "Actions permissions": **Allow all actions and reusable workflows**
3. Under "Workflow permissions": **Read and write permissions** + **Allow GitHub Actions to create and approve pull requests**
4. Click **Save**

### 6. Trigger First Run

1. Go to **Actions** tab in your `Ayush-ML` repo
2. Click **Metrics** workflow on left
3. Click **Run workflow** → **Run workflow** (green button)
4. Wait ~30-60 seconds → refresh → you'll see `metrics.terminal.svg` committed

### 7. Verify It Works

Visit your profile: **https://github.com/Ayush-ML**

You should see:
- ✅ Terminal-style metrics dashboard
- ✅ Commit calendar (365 days)
- ✅ Language breakdown
- ✅ Achievements badges
- ✅ Coding habits & fun facts
- ✅ 3D GitHub Skyline
- ✅ Your custom ASCII art sections

---

## 🔧 Customization Options

### Change Template Style
Edit `.github/workflows/metrics.yml`:
```yaml
template: terminal    # Current: hacker terminal 🖥️
# template: classic   # Clean professional
# template: markdown  # Pure markdown (embeddable)
# template: repository # Repo-focused
```

### Add More Plugins (uncomment in workflow)
```yaml
plugin_stars: yes              # Recently starred repos
plugin_topics: yes             # Starred topics with icons  
plugin_leetcode: yes           # LeetCode stats
plugin_wakatime: yes           # WakaTime coding time
plugin_music: yes              # Last.fm/Spotify now playing
plugin_steam: yes              # Steam gaming profile
plugin_anilist: yes            # Anime/manga stats
plugin_followup: yes           # Issue/PR follow-up
plugin_contributors: yes       # Repo contributors
plugin_reactions: yes          # Comment reactions
```

### Customize Terminal Colors
```yaml
plugin_terminal_colors: "0x1a1b26,0x7aa2f7,0xbb9af7,0x9ece6a,0xe0af68,0xf7768e,0x7dcfff,0xc0caf5"
#         bg        blue       purple     green      yellow      red       cyan       fg
```
Try these themes:
- **Dracula**: `0x282a36,0xbd93f9,0xff79c6,0x50fa7b,0xf1fa8c,0xff5555,0x8be9fd,0xf8f8f2`
- **Nord**: `0x2e3440,0x81a1c1,0xb48ead,0xa3be8c,0xebcb8b,0xbf616a,0x88c0d0,0xd8dee9`
- **Catppuccin**: `0x1e1e2e,0x89b4fa,0xcba6f7,0xa6e3a1,0xf9e2af,0xf38ba8,0x94e2d5,0xcdd6f4`

### Change Update Schedule
```yaml
on:
  schedule:
    - cron: "0 0 * * *"     # Daily at midnight UTC
    # - cron: "0 */6 * * *"  # Every 6 hours
    # - cron: "0 12 * * 0"   # Weekly Sunday noon
```

---

## 🎨 ASCII Art Integration

Your `README.md` already includes:
- Name banner (Slant font)
- Tux mascot with coding quote
- Philosophy quote box
- Tech skill bars
- Terminal session mockup
- Social links box

**To customize:** Edit `README.md` and replace ASCII sections with ones from `ASCII_ART_COLLECTION.md`

### Generate New Banners Anytime
```bash
# Your name in different fonts
curl -s "https://asciified.thelicato.io/api/v2/ascii?text=AYUSH&font=Doom"
curl -s "https://asciified.thelicato.io/api/v2/ascii?text=AYUSH&font=Cyberlarge"
curl -s "https://asciified.thelicato.io/api/v2/ascii?text=ML+ENGINEER&font=Banner3"

# Tech banners
curl -s "https://asciified.thelicato.io/api/v2/ascii?text=PYTORCH&font=Cyberlarge"
curl -s "https://asciified.thelicato.io/api/v2/ascii?text=LANGGRAPH&font=Cyberlarge"

# Fun stuff
curl -s "qrenco.de/https://github.com/Ayush-ML"      # QR code
curl -s "wttr.in/Mumbai"                              # Weather
curl -s "https://api.github.com/octocat"              # Random Octocat
```

---

## 🐛 Troubleshooting

| Issue | Fix |
|-------|-----|
| **Workflow fails with 403** | Check `METRICS_TOKEN` secret exists & has correct scopes |
| **No SVG generated** | Check Actions logs; ensure repo is public or token has `repo` scope |
| **Metrics look empty** | New account? Wait for some activity, or run workflow manually |
| **Calendar shows no data** | Needs commits; private repos need token with `repo` scope |
| **Languages wrong** | Uses repo analysis; pin repos or add `plugin_languages_indepth: yes` |
| **SVG not updating** | Check Actions ran; workflow commits to `main` branch |

### Debug Commands
```bash
# Test metrics locally (if Docker installed)
docker run --rm -e METRICS_TOKEN=your_token lowlighter/metrics \
  user=Ayush-ML template=terminal plugin_base=true plugin_calendar=yes
```

---

## 📚 Resources

- **Metrics Repo**: https://github.com/lowlighter/metrics
- **Full Docs**: https://github.com/lowlighter/metrics/blob/master/README.md
- **Plugin List**: https://github.com/lowlighter/metrics#-plugins
- **Template Gallery**: https://github.com/lowlighter/metrics#%EF%B8%8F-templates
- **Config Guide**: https://github.com/lowlighter/metrics/blob/master/.github/readme/partials/documentation/setup/action.md
- **Community Showcase**: https://github.com/lowlighter/metrics/discussions/categories/showcase
- **ASCII Art API**: https://asciified.thelicato.io/api/v2/fonts (list fonts)

---

## ✅ Checklist

- [ ] Create repo named `Ayush-ML` (public)
- [ ] Add `README.md` (from `PROFILE_README.md`)
- [ ] Add `.github/workflows/metrics.yml`
- [ ] Create PAT with `repo`, `read:user`, `read:org`, `user:email`
- [ ] Add `METRICS_TOKEN` secret
- [ ] Enable Actions permissions
- [ ] Run workflow manually once
- [ ] Verify at https://github.com/Ayush-ML
- [ ] Customize colors/plugins/ASCII to taste

---

*Happy coding! 🚀 Your terminal-aesthetic profile will be live in minutes.*