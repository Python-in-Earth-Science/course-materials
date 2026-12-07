# Local Setup: Python on Your Laptop

Dec 7, 2026 · @Susannah Morey

## Before you start

By the end of this hour, your laptop runs Python and JupyterLab on its own, talks to GitHub, and has your group's review repo cloned. That's everything you need for Code Review, and for working without ExploreHub after this class.

**You need:** Anaconda installed (you started this on Friday), at least 10 GB free, and your GitHub login.

**Where you type commands:**

| Your laptop | Open this |
| --- | --- |
| Windows | **Anaconda Prompt** (search for it in the Start menu). Not PowerShell or the regular Command Prompt |
| Mac | **Terminal** (Applications → Utilities → Terminal) |

**The order matters.** Step 1 takes 5–15 minutes to download. Start it first, then open a **second window** and do Step 2 while it runs.

| Step | What | Time |
| --- | --- | --- |
| 1 | Create the course environment | 5–15 min, mostly waiting |
| 2 | SSH key (in a second window, while Step 1 runs) | \~10 min |
| 3 | Git setup, course folder, clone your review repo | \~5 min |
| 4 | Launch JupyterLab and check it works | \~5 min |

At **2:35** we start Code Review either way. If your laptop isn't working by then, review on ExploreHub and we'll finish setup on Wednesday.

## Step 1: create the course environment (start this first)

An **environment** is a separate, named copy of Python with its own packages. Ours is called `ees3350`. Keeping class packages in their own environment means an install for one project can't break another.

Copy this whole command (it's one long line) and press Enter:

```bash
conda create -n ees3350 -c conda-forge --override-channels python=3.12 numpy pandas matplotlib scipy geopandas rasterio xarray netcdf4 jupyterlab git
```

What each part means:

| Part | Meaning |
| --- | --- |
| `conda create -n ees3350` | make a new environment named `ees3350` |
| `-c conda-forge --override-channels` | download packages from conda-forge only |
| `python=3.12` | which Python version |
| `numpy pandas ... jupyterlab` | the packages we've used this semester, plus JupyterLab |
| `git` | Git itself. Windows Anaconda doesn't include it |

1. Conda thinks for a minute ("Solving environment"), then lists what it will install and asks `Proceed ([y]/n)?` Type **`y`** and press Enter.
2. It downloads and installs. **Leave this window alone and go on to Step 2 in a new window.**
3. When it's done, you'll see `done` and a hint about `conda activate ees3350`. Then come back to this window and run:

```bash
conda activate ees3350
```

The start of your prompt changes from `(base)` to `(ees3350)`. That's how you know you're in the right environment.

## Step 2: an SSH key for your laptop (in a second window)

You made an SSH key on ExploreHub in Lab 05. That key lives on ExploreHub, so your laptop needs its own. Open a **second** Anaconda Prompt or Terminal window. Step 1 keeps running in the first one.

**1. Make the key.** Use the email on your GitHub account:

```bash
ssh-keygen -t ed25519 -C "you@vanderbilt.edu"
```

It asks three questions. Press **Enter** for all three: the default file location, then no passphrase, twice. Nothing shows while you "type" an empty passphrase, which is normal.

**2. Show the public key** and copy the whole line it prints, which starts with `ssh-ed25519`:

| Windows (Anaconda Prompt) | Mac (Terminal) |
| --- | --- |
| `type %USERPROFILE%\.ssh\id_ed25519.pub` | `cat ~/.ssh/id_ed25519.pub` |

**3. Give it to GitHub.** On github.com, go to your profile picture → **Settings** → **SSH and GPG keys** → **New SSH key**. Title it `laptop`, paste the key into the big box and click **Add SSH key**.

**4. Test it:**

```bash
ssh -T git@github.com
```

The first time, it asks `Are you sure you want to continue connecting (yes/no/[fingerprint])?` Type **`yes`** (the whole word) and press Enter. Success looks like this:

```
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

The "does not provide shell access" part is fine. It means the key works.

## Step 3: Git setup, a course folder and your review repo

Wait until Step 1 has finished, then do this in the window that says **`(ees3350)`**. Git comes from that environment.

**1. Tell Git who you are** (once per computer):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@vanderbilt.edu"
git config --global pull.rebase false
```

**2. Make a course folder** in your home folder:

| Windows | Mac |
| --- | --- |
| `cd %USERPROFILE%` | `cd ~` |
| `mkdir EES3350` | `mkdir EES3350` |
| `cd EES3350` | `cd EES3350` |

On Windows, **don't** put it inside `Documents` or `Desktop` if those sync to OneDrive. OneDrive locks files while it syncs, and Git doesn't like that.

**3. Clone your group's review repo** (same name as on ExploreHub):

```bash
git clone git@github.com:Python-in-Earth-Science/<repo-name>.git
```

Check that it worked: `dir` on Windows or `ls` on Mac should list a folder with your repo's name.

## Step 4: launch JupyterLab and check it works

Still in the `(ees3350)` window, inside your `EES3350` folder:

```bash
jupyter lab
```

A browser tab opens with JupyterLab, the same thing you've used on ExploreHub, now running on your laptop. Its file browser starts in the folder you launched it from, so your review repo is right there.

**Leave the Prompt/Terminal window open.** It *is* JupyterLab. Closing it shuts JupyterLab down.

Make a new notebook (File → New → Notebook, kernel **Python 3**) and run:

```python
import numpy
import pandas
import matplotlib
import scipy
import geopandas
import rasterio
import xarray

for package in [numpy, pandas, matplotlib, scipy, geopandas, rasterio, xarray]:
    print(f"{package.__name__:12s} {package.__version__}")
```

Seven names with version numbers means you're done. Close that test notebook without saving it into your review repo, and go on to the Code Review instructions in `feedback/README.md`.

## Every time after today

Open Anaconda Prompt (Windows) or Terminal (Mac), then:

| Windows | Mac |
| --- | --- |
| `conda activate ees3350` | `conda activate ees3350` |
| `cd %USERPROFILE%\EES3350` | `cd ~/EES3350` |
| `jupyter lab` | `jupyter lab` |

To install a new package later, activate the environment first, then use `%pip install <package>` in a notebook, just like on ExploreHub.

## Troubleshooting

| What you see | What it means | Fix |
| --- | --- | --- |
| `'conda' is not recognized` (Windows) | You're in PowerShell or Command Prompt | Open **Anaconda Prompt** instead |
| `conda: command not found` (Mac) | Terminal doesn't know about Anaconda yet | Quit Terminal completely and reopen it. Still broken? Ask Dr. Morey |
| "Solving environment" for a long time | Conda is working out which versions fit together | Wait. It can take a few minutes. Go do Step 2 |
| `git: command not found` / `'git' is not recognized` | The environment isn't active | `conda activate ees3350`, and check for `(ees3350)` at the start of the prompt |
| Mac pops up "install command line developer tools" | Same: `git` ran outside the environment | Click **Cancel**, then `conda activate ees3350` |
| `Permission denied (publickey)` | GitHub doesn't have this laptop's key | Redo Step 2.2–2.3. Copy the **whole** line, starting at `ssh-ed25519` |
| `Host key verification failed` | You pressed Enter instead of typing `yes` | Run `ssh -T git@github.com` again and type `yes` |
| `Repository not found` when cloning | A typo in the repo name, or you're not a collaborator yet | Check the name on GitHub. Accept the invitation email if you got one |
| JupyterLab shows the wrong folder | You launched it from somewhere else | Close it (Ctrl+C in the window), `cd` to `EES3350`, then `jupyter lab` again |
| `ModuleNotFoundError` in the test cell | The notebook isn't using the `ees3350` environment | Check you launched `jupyter lab` from the `(ees3350)` window |

Still stuck at 2:35? Review on ExploreHub instead. We'll finish your setup on Wednesday.
