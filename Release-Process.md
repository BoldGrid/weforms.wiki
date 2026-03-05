# Release Process

## Prerequisites

Before starting, ensure you have the following installed and available:

- **Node.js / Yarn** — used to install build dependencies
- **Git** — for tagging and pushing
- **GitHub CLI (`gh`)** — for uploading release assets
- **SVN** — for deploying to WordPress.org

You will also need:
- Write access to the GitHub repository
- Valid WordPress.org credentials with commit access to the [weforms plugin](https://wordpress.org/plugins/weforms/)

---

## 1. Merge Branches

All work should be on a feature/fix branch, submitted via pull request, and merged into `master` before releasing.

> If releasing a hotfix ahead of pending `master` changes, tag the patch branch directly, then merge it into `master` afterward.

---

## 2. Bump Version and Changelog

Update the version number and changelog in **all three of these files**:

| File | What to update |
|---|---|
| `weforms.php` | `Version:` header (line ~8) and `$this->version` property |
| `readme.txt` | `Stable tag:` header and add new entry under `== Changelog ==` |
| `package.json` | `"version"` field |

---

## 3. Install Build Dependencies

The grunt build tools are not committed to the repo and must be installed locally before building. Run this from the plugin root:

```bash
yarn install --ignore-optional
```

> This is required every time you work in a fresh checkout. If `node_modules/` already exists and is up to date, you can skip this step.

---

## 4. Run the Build

```bash
npx grunt release
```

This will:
- Update the POT language file
- Regenerate `README.md` from `readme.txt`
- Transpile, concatenate, and minify all JS assets

---

## 5. Commit the Build

```bash
git commit -am 'Build for release'
```

---

## 6. Test the Release

Before tagging, verify the plugin works correctly with `SCRIPT_DEBUG` set to `false` in `wp-config.php`:

```php
define( 'SCRIPT_DEBUG', false );
```

Test that the following work correctly (these exercise the minified/concatenated files):
- Creating a form
- Editing a form
- Submitting a form

---

## 7. Tag the Release

Once testing passes, create and push the version tag (replace `1.x.x` with the actual version, e.g. `1.6.28`):

```bash
git tag 1.x.x
git push origin master
git push origin 1.x.x
```

---

## 8. Create the Release Zip

```bash
npx grunt zip
```

This creates `build/weforms-v1.x.x.zip`, which is the installable plugin zip distributed via GitHub.

---

## 9. Create the GitHub Release

1. Go to the repository's **Releases** page and create a new release against the tag you just pushed.
2. Set the title to `Version 1.x.x` and paste in the changelog entry from `readme.txt` as the description.
3. Upload the zip file built in the previous step:

```bash
gh release upload 1.x.x build/weforms-v1.x.x.zip
```

---

## 10. Deploy to WordPress.org

If you don't have a local SVN checkout of the plugin, set one up first (one-time step):

```bash
mkdir -p ~/svn/wp-plugins/weforms
cd ~/svn/wp-plugins/
svn checkout https://plugins.svn.wordpress.org/weforms
```

Then run the deploy script from the plugin's git directory:

```bash
./plugin-deploy.sh "Patch release"
```

This script will:
- Verify the version in `weforms.php` matches `readme.txt`
- Sync the git files to the SVN `trunk/`
- Create a versioned `tags/1.x.x/` copy in SVN
- Commit everything to WordPress.org — **you will be prompted for your WordPress.org credentials**

> The files listed in `.svnignore` (dev tooling, source files, etc.) are automatically excluded from the SVN commit.

---

## 11. Post-Release

- Broadcast an announcement in [The IMH Slack #boldgrid-release channel](https://inmotionhosting.slack.com/archives/C7ZGTET6K).

