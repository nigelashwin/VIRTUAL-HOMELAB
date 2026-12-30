# How to Update This Repository

## Part 1 · One-time setup (about 10 minutes)

### 1. Install Git
Download from https://git-scm.com/downloads and install with the default options. Check it worked:
```bash
git --version
```

### 2. Tell Git who you are
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
Use the email address of your GitHub account.

### 3. Create the repository on GitHub
1. Sign in at github.com, click **+** (top right), then **New repository**.
2. Name it `virtual-homelab`, set it to **Public**.
3. Leave **Add a README**, **.gitignore** and **license** all **unticked** (this repository already has them).
4. Click **Create repository**.

### 4. Push the project for the first time
Open a terminal inside the unzipped `virtual-homelab` folder (on Windows: open the folder, click the address bar, type `cmd` and press Enter). Then run, replacing `YOUR-USERNAME`:
```bash
git init
git add .
git commit -m "Initial commit: virtual homelab documentation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/virtual-homelab.git
git push -u origin main
```
The first push opens a browser window asking you to sign in to GitHub. Approve it once and Git remembers you. GitHub no longer accepts your account password in the terminal. If no browser window appears, install GitHub CLI (https://cli.github.com), run `gh auth login`, and try the push again.

Refresh the repository page. The README and diagram should now display.

## Part 2 · Every update after that (3 commands)

Open a terminal in the project folder, then:
```bash
git add .
git commit -m "Add Wazuh write-up"
git push
```
- `git add .` stages every new or changed file.
- `git commit -m "..."` saves a snapshot with a short description of what changed.
- `git push` uploads it to GitHub.

Handy extras:
```bash
git status    # shows what has changed since your last commit
git log --oneline    # shows your commit history
git pull      # downloads changes if you ever edit files on github.com
```

**Prefer no commands?** GitHub Desktop (https://desktop.github.com) does the same thing with buttons: open the folder, write a summary, click **Commit to main**, then **Push origin**.

## Part 3 · Adding a new write-up (e.g. Wazuh)

1. Copy `docs/_TEMPLATE.md` to `docs/06-wazuh-siem.md` and fill it in. Use the next free number.
2. Save screenshots in `docs/images/` named `wazuh-01.png`, `wazuh-02.png`, and so on. Embed them with:
   `![what the screenshot shows](images/wazuh-01.png)`
3. Log every problem in `docs/05-troubleshooting.md` using the entry template at the bottom of that file (next ID: T-08), and link it from your write-up:
   `(see [T-08](05-troubleshooting.md#t-08-short-title))`
4. In `README.md`: update the table row for the new write-up, tick the roadmap item, and add new skills to the skills list.
5. Add new VMs to the inventory table in `docs/01-lab-environment.md`.
6. Run the pre-push checklist below, then use the 3 commands from Part 2.

Tip: in VS Code (free), press `Ctrl+Shift+V` to preview Markdown before you push.

## Pre-push checklist
- [ ] No passwords, API keys, tokens, license keys or private email addresses in text or screenshots
- [ ] Screenshots do not show your home IP address or personal accounts
- [ ] Every image link points to a file that exists in `docs/images/`
- [ ] README table, roadmap and `HOW_TO_UPDATE.md` file structure match what you added
