# Publish Stride on GitHub Pages

This guide creates a new public repository named `stride` under your account. The GitHub repository and the Pages site will both be public. Do not publish your diagnostic reports or personal files.

## 1. Prepare a fresh folder

Extract the release ZIP outside any existing Git checkout. Open a terminal in the extracted `stride` folder, alongside `index.html`. In Windows Explorer you can open the folder, type `powershell` in the address bar and press Enter.

Keep the files together, including the hidden `.nojekyll` and `.gitignore` files and the `LICENSES` directory. Do not run these commands from the upstream clone or upload the ZIP itself.

## 2. Connect your GitHub account

Install [Git](https://git-scm.com/downloads) and [GitHub CLI](https://cli.github.com/). Reopen your terminal after installation. If using WSL, install and run both tools inside WSL.

```sh
git --version
gh --version
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
gh auth status
gh api user --jq .login
```

Follow the browser sign-in instructions and confirm the displayed account is yours. Use the official sign-in flow. Never paste authentication codes or tokens into chat, the HTML or a Git commit.

## 3. Create the first commit

```sh
git init -b main
git remote -v
git add -- .gitignore .nojekyll index.html LICENSE LICENSES/LGPL-2.1.txt NOTICE.md README.md PUBLISH.md
git diff --cached --name-only
```

The remote list should be empty and exactly eight files should be staged. Stop if you see the upstream repository, a preview folder or personal data.

If Git has no commit identity configured, set it inside this new repository. Replace both examples with your preferred identity. A [GitHub-provided private email](https://github.com/settings/emails) can keep your personal email out of the public commit.

```sh
git config user.name "Your display name"
git config user.email "Your GitHub-provided noreply address"
```

## 4. Create the repository and push

```sh
git commit -m "Release Stride V12 with upstream attribution and licenses"
gh repo create stride --public --source=. --remote=origin --push
git remote -v
gh repo view --web
```

The create command publishes the local commit. If the name is taken, choose another unused repository name. Do not force-push over an existing repository. If you already created an empty repository on GitHub, skip the create command and instead run the following with your actual username.

```sh
git remote add origin https://github.com/YOUR-USERNAME/stride.git
git push -u origin main
```

## 5. Enable Pages

In your new repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then **Save**. Wait for the Pages deployment to finish in **Actions**. Open **Visit site** in Pages settings. The usual address is `https://YOUR-USERNAME.github.io/stride/`.

Check **Settings → About Stride** and rehearse a workout offline before pairing. If the site returns 404, verify that `index.html` is in the repository root and the Pages deployment succeeded.

## Browser-only alternative

Sign in to GitHub, [create a new public repository](https://github.com/new) without initializing a README or license, then choose **uploading an existing file**. Upload the extracted folder contents, preserving the `LICENSES` directory. Make sure the two dotfiles are included. Confirm `index.html` sits at the root. Commit to `main` and complete step 5.

## Future releases

Edit or replace the files inside your own local repository. Update the modification date and change description in the notices. Review your changes, then stage only intended files.

```sh
git status --short
git diff
git add -- index.html README.md NOTICE.md
git diff --cached --stat
git commit -m "Update Stride"
git push origin main
```

See the official guides for [browser authentication](https://cli.github.com/manual/gh_auth_login), [creating a repository from local files](https://cli.github.com/manual/gh_repo_create) and [GitHub Pages publishing](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
