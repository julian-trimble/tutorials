# GitHub & Node.js Setup Guide for Mac

> A beginner-friendly walkthrough covering GitHub account creation, authentication via the GitHub CLI, Node.js, and pnpm.

**What you will set up:**
- A GitHub account to host and share your code
- Git authentication via HTTPS using the GitHub CLI
- Node.js — the JavaScript runtime
- pnpm — a fast, efficient package manager

⏱ **Time needed:** Roughly 20–30 minutes  
💡 **Prerequisites:** A Mac running macOS 12 (Monterey) or later. No prior experience required.

---

## Part 1 — Creating Your GitHub Account

### Step 1 · Go to GitHub

Open your browser and go to [github.com](https://github.com). Click **Sign up** in the top-right corner.

### Step 2 · Create Your Account

Fill in the registration form:

- **Email address** — use one you check regularly
- **Password** — at least 8 characters, mix of letters, numbers and symbols
- **Username** — this will be public and part of your profile URL  
  *(Choose something professional, e.g. `john-doe` or `jdoe-dev`)*

Click **Continue** and complete the puzzle verification.

### Step 3 · Verify Your Email

GitHub will send a verification email to the address you provided.

1. Open your email inbox
2. Find the email from GitHub *(check Spam if you don't see it)*
3. Click the verification link inside the email
4. You'll be redirected back to GitHub — your account is now active

✅ **Done!** You now have a GitHub account.

---

## Part 2 — Authenticating via HTTPS in Terminal

The easiest way to authenticate with GitHub is using the **GitHub CLI** (`gh`). It handles authentication via your browser — no tokens to copy or manage.

### Step 4 · Install Homebrew

Homebrew is a package manager for Mac that makes installing developer tools simple.

Open the Terminal app — press `Cmd + Space`, type `Terminal`, press `Enter`.

Then paste this command and press Enter:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> You may be asked for your Mac login password — this is normal. Once done, follow any printed instructions to add Homebrew to your PATH.

Verify it worked:

```bash
brew --version
```

Expected output: `Homebrew 4.x.x`

### Step 5 · Install the GitHub CLI

With Homebrew ready, install the GitHub CLI (which also brings Git along with it):

```bash
brew install gh
```

Verify both tools are available:

```bash
gh --version
```

```bash
git --version
```

### Step 6 · Configure Git with Your Identity

Tell Git your name and email — these appear in your commit history. Replace the values below with your own details:

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "you@example.com"
```

> ℹ️ Use the same email address you registered with on GitHub.

### Step 7 · Log In with gh auth login

Run the login command:

```bash
gh auth login
```

The CLI will ask you a series of questions. Choose the following:

| Prompt | Choose |
|--------|--------|
| Where do you use GitHub? | `GitHub.com` |
| What is your preferred protocol? | `HTTPS` |
| Authenticate Git with your GitHub credentials? | `Yes` |
| How would you like to authenticate? | `Login with a web browser` |

The Terminal will display a one-time code and open github.com in your browser. Paste the code when prompted, then click **Authorize github**.

Switch back to Terminal — you should see:

```
Logged in as your-username
```

✅ **Done!** You are authenticated. The `gh` CLI and Git will both use this login automatically going forward.

---

## Part 3 — Installing Node.js

Node.js lets you run JavaScript outside of the browser — it is the foundation for most modern web development tooling.

The recommended way to install Node.js on a Mac is via **nvm** (Node Version Manager). This lets you install multiple Node versions and switch between them easily.

### Step 8 · Install nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Once complete, **close and reopen your Terminal window**, then verify:

```bash
nvm --version
```

Expected output: `0.39.x`

### Step 9 · Install the Latest Node.js LTS

LTS stands for Long-Term Support — the stable, recommended version for most projects.

```bash
nvm install --lts
```

```bash
nvm use --lts
```

```bash
nvm alias default node
```

Verify Node and npm are working:

```bash
node --version
```

```bash
npm --version
```

✅ **Done!** Node.js is installed and ready to use.

---

## Part 4 — Installing pnpm

pnpm is a fast, disk-efficient alternative to npm. It is increasingly used in modern projects and is the preferred package manager for many frameworks.

### Step 10 · Install pnpm

With Node.js installed, use npm to install pnpm globally:

```bash
npm install -g pnpm
```

Verify the installation:

```bash
pnpm --version
```

Expected output: `9.x.x`

✅ **Done!** pnpm is installed and ready to use.

---

## Troubleshooting

### `nvm: command not found` after installation

Close and reopen Terminal, then try again. If the issue persists, add the following to your shell profile file (`~/.zshrc` on modern Macs):

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Then reload your shell:

```bash
source ~/.zshrc
```

### Authentication fails when pushing to GitHub

Check your login state:

```bash
gh auth status
```

If it shows an error, log in again:

```bash
gh auth login
```

### `Permission denied` errors on install commands

Avoid using `sudo` with npm or pnpm. If you're seeing permission errors it usually means Node was not installed correctly via nvm — re-run the nvm install steps in Part 3.

---

🎉 **You are all set!** You now have a GitHub account, HTTPS authentication via the GitHub CLI, Node.js, and pnpm configured on your Mac. Happy coding!
