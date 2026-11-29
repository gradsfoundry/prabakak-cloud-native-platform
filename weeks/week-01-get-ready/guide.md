# Week 1: Get ready

> **Hi Akash, welcome aboard! 👋**
>
> You'll soon be working as a **Graduate Engineer** on a real team, building and running the software behind an online store. Before that, this first week is for getting ready: setting up your laptop, and learning the handful of tools every engineer uses every day: **Git**, **Docker**, the **Linux terminal** and **bash scripts**.
>
> Next week you'll join the team and pick up your **first real task**.

## How this works

We're not here to teach you one skill in depth. You won't be a Git expert or a Linux expert by Friday, and you don't need to be.

What matters at work is **capability**: putting tools together to get a real job done, understanding how the pieces fit, and fixing things when they break. Languages and tools change every few years; that doesn't. So every week you'll do a little more real work, on the same system, the way you would on the job. Anything you want to go deeper on later is a search away.

This week is about one thing: being **ready to start**.

**Time:** about 10 hours, around 2 hours a day.
**Stuck?** Copy the exact error message into a search engine or an AI assistant. That's what engineers do first, every day.

## By the end of this week you'll have

- [ ] VS Code on your laptop
- [ ] a GitHub account
- [ ] Git on your laptop, signed in to GitHub
- [ ] your repo on your laptop, with your first commits
- [ ] your first pull request, merged
- [ ] Docker on your laptop, and your first containers
- [ ] the basic Linux commands, inside an Ubuntu container
- [ ] your first bash scripts, in your repo

---

## 1. VS Code

VS Code is where you'll write code and type commands.

**Install it:** [code.visualstudio.com](https://code.visualstudio.com/). The default options are fine.

**Try it:** open VS Code, then open the terminal: **Terminal → New Terminal**. A panel opens at the bottom, with a blinking cursor.

This is the **terminal**. You type a command, press **Enter**, and the computer answers. Everything in this guide that's in a grey box is a command to type here.

---

## 2. A GitHub account

GitHub is where code is kept and shared online. Almost every company uses it, or something just like it.

**You're reading this guide on GitHub right now**, in a repo we made for you. To work in it, you need your own GitHub account.

**Sign up:** [github.com/signup](https://github.com/signup), with your **personal email**. (Already have an account? You can use it.)

- **Choose your username with care:** employers will see it. Your name works well, for example `akash-prabakaran`.
- GitHub emails you a code to check it's you.
- It may ask you to set up **two-factor authentication**: a code from an app on your phone each time you sign in. Follow its steps; it keeps your account safe.

**Then email your GitHub username to [admin.gradsfoundry@gmail.com](mailto:admin.gradsfoundry@gmail.com).** We'll give you access to your repo, and GitHub will email you an invitation (step 4). Carry on with step 3 while you wait.

---

## 3. Git

**Git** keeps the history of your code: every change, who made it, and when. **GitHub** is where that history lives online.

**Install it:** [git-scm.com/downloads](https://git-scm.com/downloads). The default options are fine.

**Check it:** close VS Code, open it again, and in the terminal type:
```
git --version
```
```
git version 2.47.1.windows.1
```
Any version number means it works.

**Tell Git who you are.** Use the **same email** as your GitHub account:
```
git config --global user.name "Akash Prabakaran"
git config --global user.email "your.email@gmail.com"
```
You do this once per laptop.

---

## 4. Your repo

A **repo** (repository) is a project folder whose history Git keeps. Yours has been made for you:

**https://github.com/gradsfoundry/prabakak-cloud-native-platform**

It's **public**: anyone with the link can read it, which is how you'll show your work to others. But **only you can change it**, apart from your team, who'll add things like each new week's guide. That's why you need the invitation below.

### Accept the invitation

GitHub has emailed you: *"invited you to collaborate on gradsfoundry/prabakak-cloud-native-platform"*. Click **View invitation → Accept**. (Or open https://github.com/gradsfoundry/prabakak-cloud-native-platform/invitations while signed in to GitHub.)

### Sign in to GitHub from the terminal

Your laptop needs to prove to GitHub that it's you, before Git can save your work there. **GitHub CLI** (`gh`) is GitHub's own tool for the terminal, and it handles that sign-in.

**Install it:** [cli.github.com](https://cli.github.com/). The default options are fine. Then close VS Code completely and open it again.

**Sign in:**
```
gh auth login
```
It asks a few questions. Use the arrow keys and **Enter**:
1. **Where do you use GitHub?** → `GitHub.com`
2. **Preferred protocol?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials?** → `Yes`
4. **How would you like to authenticate?** → `Login with a web browser`

It shows a one-time code, like `ABCD-1234`. Press **Enter**: your browser opens. Type the code, click **Continue**, then **Authorize**.

**Check it:**
```
gh auth status
```
```
✓ Logged in to github.com account akash-prabakaran
```
(It shows your own username.) That's it: from now on, `git push` and `git pull` work without asking for a password.

### Get it onto your laptop

In the VS Code terminal:
```
cd ~
git clone https://github.com/gradsfoundry/prabakak-cloud-native-platform.git
cd prabakak-cloud-native-platform
code .
```
- `git clone` downloads the repo onto your laptop, with its whole history.
- `cd` moves into a folder.
- `code .` opens this folder in VS Code.

A new VS Code window opens with your repo: you'll see `README.md` and the `weeks` folder, with this guide inside. Open a terminal there too (**Terminal → New Terminal**) and keep working in this window.

---

## 5. Save a change: status, diff, add, commit

This is what you'll do many times a day: **change → add → commit**.

**Make a new file.** In VS Code, create a file called `notes.md` in your repo (right-click in the panel on the left → **New File**). Type this, and save (**Ctrl+S**):
```
# My notes for week 1
```
`.md` files are **Markdown**: plain text with a little formatting. A line starting with `#` is a heading. Almost every project's README is written this way.

**See what changed:**
```
git status
```
```
Untracked files:
        notes.md
```
**Untracked** means "Git sees this file, but it isn't in the history yet".

**Save a snapshot:**
```
git add notes.md
git commit -m "Start my week 1 notes"
```
- `git add` picks which changes go into the snapshot.
- `git commit` saves the snapshot, with a short message saying **what** you changed.

**Change it, and see exactly what changed.** Add a new line at the end of `notes.md`, and save:
```
- Git saves snapshots of my work.
```
(A line starting with `- ` is a list item. In Markdown, lines next to each other are joined into one, so start each note with `- ` to keep it on its own line.)

Then:
```
git status
git diff
```
`git status` now says `modified: notes.md`. `git diff` shows exactly which lines changed: `+` for added, `-` for removed. (Press **q** to close it if it fills the screen.)
```
git add notes.md
git commit -m "Add what I learned about Git"
```

A saved snapshot is called a **commit**.

**See your history:**
```
git log --oneline
```
```
4f2a91c (HEAD -> main) Add what I learned about Git
9b1c3e0 Start my week 1 notes
a03b7de Welcome
```
Newest first. Each line is a commit. The oldest one is ours: it's how your repo was made.

(If Git ever prints a warning about **LF** or **CRLF**, ignore it. It's about how Windows ends lines of text.)

---

## 6. Send it to GitHub: push

Your commit is only on your laptop so far. Send it to GitHub:
```
git push
```
You signed in with `gh auth login` in step 4, so it just works. (If it ever asks for a password, run `gh auth login` again.)

Open https://github.com/gradsfoundry/prabakak-cloud-native-platform and refresh. `notes.md` is there, and your commits are in the history (click **commits**).

`git push` sends your commits to GitHub.

Do one more round on your own: add a few notes about your day to `notes.md`, each on its own line starting with `- `, then **add → commit → push**. Check it appears on GitHub.

### Get changes from GitHub: fetch and pull

The code on GitHub can change without you: a teammate pushes, or someone edits on the website. Try it. On github.com, open `notes.md` in your repo, click the ✏️ (**Edit**), add a line `- Edited on GitHub.`, and click **Commit changes**.

Your laptop doesn't know yet. Ask GitHub what's new:
```
git fetch
git status
```
```
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
```
`git fetch` downloads what's new on GitHub, **without changing your files**. Now Git knows two versions:
- `main`: your branch, as it is on your laptop
- `origin/main`: the same branch, as it is on GitHub (`origin` is Git's name for your repo on GitHub)

**See what's coming, before you take it.** Which commits are new?
```
git log --oneline main..origin/main
```
```
c81d2fa Update notes.md
```
(`main..origin/main` means "what's on GitHub that isn't on my laptop yet". GitHub named the commit for you when you edited on the website.)

And exactly what changed?
```
git diff main origin/main
```
```
+- Edited on GitHub.
```
The `+` means "this line will be added". (Press **q** to close it if it fills the screen.)

**Now take the change:**
```
git pull
```
```
Fast-forward
 notes.md | 1 +
```
Look at `notes.md` in VS Code: the new line is there. `git pull` is **fetch, then bring the changes into your files**.

Most days you'll just run `git pull`, especially before you start new work. When you want to look before you take, `git fetch` and `git diff main origin/main` are how.

---

## 7. Branch, pull request, merge

On a team, nobody changes the main version of the code directly. You make your change on a **branch**, ask for it to be checked with a **pull request**, and then **merge** it in.

- **`main`** is the main version of your code.
- A **branch** is your own copy to work on, without touching `main`.
- A **pull request** (PR) says: "here's my change, please look at it and add it to `main`".
- **Merge** adds the branch's changes into `main`.

### Make a branch and a change

```
git checkout -b add-about-me
```
`git checkout -b` makes a new branch and moves you onto it. (Newer Git also has `git switch -c add-about-me`, which does the same thing.)

Create a file `about-me.md` with a few lines about you: where you studied, what you'd like to build. Save it. Then:
```
git add about-me.md
git commit -m "Add about me"
git push -u origin add-about-me
```
`-u origin add-about-me` sends the new branch to GitHub. You only need it the first time you push a branch.

### Open the pull request

1. Open your repo on github.com. A yellow bar says **add-about-me had recent pushes**. Click **Compare & pull request**.
2. Write a short description: what you changed, and why.
3. Click **Create pull request**.
4. Open the **Files changed** tab. This is what a reviewer sees: every line you added.

### Merge it

1. Click **Merge pull request**, then **Confirm merge**.
2. Click **Delete branch**. Its work is in `main` now.

### Bring your laptop up to date

```
git checkout main
git pull
git log --oneline
```
Your "Add about me" commit is now on `main`, on GitHub and on your laptop.

That's the whole loop that engineers use every day: **branch → change → commit → push → pull request → merge → pull**.

---

## 8. Docker

### What Docker is, and why teams use it

An app needs more than its own code to run: the right version of the language, the right libraries, the right settings. On your laptop they're one way, on a teammate's another, on the server another again. That's why "it works on my machine" is such a common problem.

**Docker** packs an app together with everything it needs into an **image**. That image runs the same way everywhere: your laptop, a teammate's, a test server, the cloud. Teams use Docker to **build, ship and run** their services.

### Why we're using it this week

This week we want to learn the **Linux terminal** and **bash scripts**. Docker can give us a small Linux machine, an **Ubuntu container**, in a few seconds, without changing anything in Windows. When we're done, we throw it away.

You'll use Docker for its main job, packaging your own service, in week 3.

### Docker Desktop

**Docker Desktop** is the Docker app for Windows. It does two things:
- it runs the **Docker engine** in the background: the part that actually downloads images and runs containers;
- it gives you a **window** where you can see your containers and images, and stop or delete them with a click.

You'll mostly use Docker with `docker` commands in the terminal. Those commands talk to the engine inside Docker Desktop, so **Docker Desktop must be running** whenever you use them.

**Install it:** [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/). You don't need a Docker account: if it asks you to sign in, you can skip it.

**Check it:** open Docker Desktop and wait until the bottom of the window shows **Engine running** (green).

<details><summary>Docker won't start?</summary>

- **"Virtualization support not detected"**: virtualisation is switched off in your laptop's settings (the BIOS). Search the web for your laptop model plus "enable virtualization"; it's a 2-minute fix.
- **"WSL needs updating"**: open a terminal as administrator (Start → type `terminal` → right-click → **Run as administrator**), run `wsl --update`, then open Docker Desktop again.
- **Everything gets slow**: Docker needs memory. Close other programs, especially browser tabs.
</details>

### A quick tour of Docker Desktop

The names can change a little between versions, but you'll always find these:

| Where | What it shows |
|---|---|
| **Containers** (left menu) | Every container on your laptop: its **name** (Docker makes up a random one, like `nifty_euler`, unless you choose one), the **image** it came from, and whether it's **Running** or **Exited**. Buttons on each row **stop** ■ or **delete** 🗑 it. |
| A container's page (click its name) | **Logs**: everything it printed. **Exec** or **Terminal**: a terminal inside it. **Files**: what's inside it. |
| **Images** (left menu) | Every image you've downloaded, with its size. You can delete ones you no longer need. |
| Bottom of the window | Whether the engine is running, and how much memory and CPU Docker is using. |
| **Settings** ⚙ (top right) | Leave everything as it is for now. One useful option: **General → Start Docker Desktop when you sign in**, so it's always ready. |

Keep Docker Desktop open next to VS Code this week. Every time you run a `docker` command, look at what changes in the window.

### Your first container

In the VS Code terminal:
```
docker run hello-world
```
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
Docker downloaded a small **image**, started a **container** from it, the container printed this message, and then it stopped.

Two words to remember:
- An **image** is a ready-to-run package, like an app you download. It doesn't change.
- A **container** is an image that's running, like an app you've opened. You can start many from one image, and throw them away when you're done.

```
docker images
docker ps -a
```
- `docker images` lists the images on your laptop.
- `docker ps -a` lists your containers, including stopped ones. (`docker ps` shows only the running ones.)

**Now look in Docker Desktop.** Under **Images** there's `hello-world`. Under **Containers** there's your hello-world container, **Exited**, with a made-up name. The terminal and the window show the same things: two ways to look at one Docker.

Click the container's name and open **Logs**: it's the "Hello from Docker!" message it printed. Then delete it with 🗑. (The terminal way is `docker rm` followed by its name or ID.)

---

## 9. Linux, inside an Ubuntu container

Most servers that run real software use **Linux**, not Windows. So engineers need to be comfortable in the Linux terminal, and with bash scripts: small programs made of terminal commands. Here's where you practise.

**Ubuntu** is one of the most popular kinds of Linux. Start an Ubuntu container, with your repo shared inside it. In the VS Code terminal, inside your repo folder:
```
docker run -it --rm -v "${PWD}:/work" -w /work ubuntu
```
```
root@3f2a1b9c4d5e:/work#
```
The prompt has changed: you're in **Linux** now. Type commands here, just as before.

| Part | Meaning |
|---|---|
| `-it` | give me a terminal inside the container |
| `--rm` | throw the container away when I leave |
| `-v "${PWD}:/work"` | share my repo folder into the container, as `/work` |
| `-w /work` | start in `/work` |
| `ubuntu` | the image to use (it downloads the first time) |

Because your repo is shared, every file you make in `/work` also appears in VS Code, and the other way round.

Look at Docker Desktop → **Containers**: your Ubuntu container is there, **Running**. Leave it running while you work through this step.

### Where am I, and what's here?

```bash
pwd
ls
ls -l
ls -a
```
- `pwd` shows where you are: `/work`.
- `ls` lists what's here. `ls -l` adds details (size, date). `ls -a` also shows hidden files, whose names start with `.` (like `.git`, where Git keeps your history).

### Folders

```bash
mkdir practice
cd practice
pwd
cd ..
pwd
```
- `mkdir practice` makes a folder called `practice`.
- `cd practice` goes into it. `cd ..` goes back up one level.
- `cd /work` goes straight back to your repo, from anywhere. `cd ~` goes to your home folder.

### Files

```bash
cd practice
touch todo.txt
echo "learn Linux" > todo.txt
echo "learn bash scripts" >> todo.txt
cat todo.txt
```
- `touch todo.txt` makes an empty file.
- `echo "..." > todo.txt` writes text into a file, **replacing** what was there. `>>` **adds** to the end instead.
- `cat todo.txt` shows what's in a file.

Look at VS Code: `practice/todo.txt` is there too.

### Copy, move, rename, delete

```bash
cp todo.txt todo-backup.txt
mkdir old
mv todo-backup.txt old/
mv todo.txt plan.txt
ls
ls old
rm old/todo-backup.txt
rmdir old
```
- `cp A B` copies file A to B.
- `mv A folder/` moves A into a folder. `mv A B` renames A to B. (Same command: moving and renaming are the same thing in Linux.)
- `rm file` deletes a file. **There's no recycle bin**: deleted is gone.
- `rmdir folder` deletes an empty folder. (`rm -r folder` deletes a folder and everything in it. Be careful with it.)

### Find things: grep, the pipe, head and tail

These you'll use every single day: to search logs, find things in code, and filter what commands print.

Make a small log file to practise on. It's the kind of file a running service writes:
```bash
printf 'INFO server started\nINFO order 1001 placed\nERROR payment failed for order 1001\nINFO order 1002 placed\nWARN slow response\nERROR database timeout\nINFO order 1003 placed\n' > app.log
cat app.log
```

**Search inside files with `grep`:**
```bash
grep ERROR app.log
grep -i error app.log
grep -n ERROR app.log
grep -c ERROR app.log
grep -v INFO app.log
```
- `grep TEXT FILE` shows only the lines that contain TEXT.
- `-i` ignores upper and lower case. `-n` shows line numbers. `-c` counts the matching lines. `-v` shows the lines that **don't** match.

Search every file in every folder at once:
```bash
grep -rn "learn" .
```
`-r` means "look in every file, in every folder below here" (`.` means "here"). It finds `learn` in `plan.txt`. This is how engineers find where something is used in a project's code.

**Join commands with the pipe `|`:**
```bash
cat app.log | grep order
grep ERROR app.log | wc -l
ls -l | grep txt
```
- `|` sends one command's output into the next command, like a pipe carrying water.
- `wc -l` counts lines. So `grep ERROR app.log | wc -l` means "how many errors?".

**Look at the start or the end of a file:**
```bash
head -n 2 app.log
tail -n 2 app.log
```
Logs grow at the bottom, so `tail` shows the newest lines. To **watch** a log as it grows:
```bash
tail -f app.log
```
Now open `practice/app.log` in VS Code, add a line `ERROR something new`, and save. It appears in the terminal straight away. Press **Ctrl+C** to stop watching. When a service misbehaves, `tail -f` on its log is usually the first thing an engineer runs.

### Two habits that save time

- Press **Tab** while typing a file or folder name, and Linux finishes it for you.
- Press **↑** to bring back your last command. `clear` clears the screen.
- Any command with `--help` explains itself: `ls --help`.

### Leave the container

```bash
exit
```
You're back on Windows. Look at Docker Desktop → **Containers**: your Ubuntu container has **disappeared**. That's `--rm`: the container was thrown away, but your `practice` folder is still in VS Code: it was in your shared repo folder all along. **Anything outside `/work` is gone with the container.** That's how containers are meant to work.

---

## 10. Bash scripts

### Why scripts?

Typing the same commands again and again is slow, and easy to get wrong. A **bash script** is commands saved in a file, so they:
- run **the same way every time**,
- can be **shared** with your team, in Git,
- can be run **by machines**, not only people. Servers and build systems run scripts all day.

### Your first script

In VS Code, create a folder `scripts` in your repo, and in it a file **`hello.sh`**:
```bash
#!/usr/bin/env bash
# My first script: says hello.

echo "Hello from my first script!"
echo "Today is $(date +%A)."
```
> ⚠️ **Before you save, look at the bottom-right corner of VS Code.** If it says **CRLF**, click it and choose **LF**. Windows ends lines differently from Linux, and bash can't read Windows line endings. If you forget, bash says `$'\r': command not found`. Switching to LF fixes it.

- The first line, `#!/usr/bin/env bash`, says "run me with bash".
- Lines starting with `#` are **comments**: notes for people. Bash skips them.
- `$(date +%A)` runs a command (`date`) and puts its answer into the text.

Start an Ubuntu container again (same command as in step 9) and run it:
```bash
bash scripts/hello.sh
```
```
Hello from my first script!
Today is Monday.
```

### Give it something: `$1`

Scripts can take input. Create **`scripts/greet.sh`**:
```bash
#!/usr/bin/env bash
# Greets whoever you name: bash scripts/greet.sh Akash

name="$1"

if [ -z "$name" ]; then
  echo "Usage: bash scripts/greet.sh NAME"
  exit 1
fi

echo "Hello, $name!"
```
```bash
bash scripts/greet.sh Akash
bash scripts/greet.sh
```
- `$1` is the first word you type after the script's name. `name="$1"` keeps it in a **variable** called `name`, and `$name` uses it.
- `if [ -z "$name" ]; then ... fi` runs the lines inside only if `name` is empty (`-z` means "is empty").
- `exit 1` stops the script and says "something went wrong".

### Did it work? Exit codes

Every command finishes with a number, its **exit code**: **0 means it worked**, anything else means it didn't. `echo $?` shows the last one:
```bash
bash scripts/greet.sh Akash
echo $?
bash scripts/greet.sh
echo $?
```
`0`, then `1`. This is how machines know whether a script worked.

### A script that does a job

Every time you start something new, you make the same folders and files. Let a script do it. Create **`scripts/new-project.sh`**:
```bash
#!/usr/bin/env bash
# Makes the folders and files for a new project: bash scripts/new-project.sh NAME

name="$1"

if [ -z "$name" ]; then
  echo "Usage: bash scripts/new-project.sh NAME"
  exit 1
fi

if [ -d "$name" ]; then
  echo "$name already exists. Pick another name."
  exit 1
fi

mkdir -p "$name/notes" "$name/src"
echo "# $name" > "$name/README.md"
echo "Created $name/ with README.md, notes/ and src/"
```
```bash
bash scripts/new-project.sh weekend-plan
ls weekend-plan
cat weekend-plan/README.md
bash scripts/new-project.sh weekend-plan
```
- `[ -d "$name" ]` is true if a folder with that name already exists, so the script doesn't overwrite your work.
- `mkdir -p` makes several folders at once, and doesn't complain if they exist.

You've just used `mkdir`, `echo`, `>`, a variable, `if` and exit codes together in one useful tool. That's what most scripts at work look like.

### Running a script with `./`

On Linux servers you'll often see scripts run as `./hello.sh` instead of `bash hello.sh`. For that, the file must be allowed to run as a program. Try it on a copy inside the container:
```bash
cp scripts/hello.sh ~/hello.sh
cd ~
./hello.sh
chmod +x hello.sh
./hello.sh
cd /work
```
The first `./hello.sh` says `Permission denied`. `chmod +x` gives the file permission to run, and then it works. (`bash hello.sh` works either way.)

### Save your scripts to GitHub

Still inside the container, remove the test folders you made, then leave:
```bash
rm -r practice weekend-plan
exit
```
Now send your scripts through a branch and a pull request, just like step 7:
```
git checkout -b add-scripts
git add scripts
git commit -m "Add my first bash scripts"
git push -u origin add-scripts
```

On GitHub: **Compare & pull request → Create pull request → Merge pull request → Delete branch**. Then on your laptop:
```
git checkout main
git pull
```

---

## Your Git commands

| Command | What it does |
|---|---|
| `gh auth login`, `gh auth status` | sign in to GitHub from the terminal, and check it |
| `git clone URL` | download a repo to your laptop |
| `git status` | what has changed |
| `git diff` | exactly which lines changed |
| `git add FILE` | pick a change for the next commit |
| `git commit -m "message"` | save a snapshot, with a message |
| `git log --oneline` | the history, newest first |
| `git push` | send your commits to GitHub |
| `git pull` | get the latest from GitHub |
| `git fetch` | see what's new on GitHub, without changing your files |
| `git diff main origin/main` | exactly what's changed on GitHub, before you pull |
| `git checkout -b NAME` | make a new branch and move to it |
| `git checkout main` | go back to `main` |
| `git branch` | list your branches |

## Your Docker commands

| Command | What it does |
|---|---|
| `docker run hello-world` | check Docker works |
| `docker run -it --rm -v "${PWD}:/work" -w /work ubuntu` | start an Ubuntu container, with this folder shared as `/work` |
| `docker images` | list your images |
| `docker ps -a` | list your containers |

## Your Linux commands

| Command | What it does |
|---|---|
| `pwd` | where am I? |
| `ls`, `ls -l`, `ls -a` | what's here (with details, with hidden files) |
| `cd folder`, `cd ..`, `cd ~` | move into a folder, up one, home |
| `mkdir name`, `mkdir -p a/b` | make a folder (or several) |
| `touch file` | make an empty file |
| `echo "text" > file`, `>>` | write text into a file (replace, or add) |
| `cat file` | show a file |
| `cp a b` | copy |
| `grep TEXT file`, `-i`, `-n`, `-c`, `-v`, `-rn TEXT .` | find lines containing TEXT (ignore case, line numbers, count, non-matching, every file) |
| `command \| command` | send one command's output into the next |
| `wc -l` | count lines |
| `head -n 5`, `tail -n 5`, `tail -f` | first lines, last lines, watch a file grow |
| `mv a b` | move or rename |
| `rm file`, `rmdir folder`, `rm -r folder` | delete (no recycle bin!) |
| `bash script.sh`, `./script.sh` | run a script |
| `chmod +x script.sh` | allow a script to run as a program |
| `echo $?` | the last command's exit code |
| `exit` | leave the container |

## Done?

When everything in **By the end of this week** is ticked, your repo has your commits, your notes, `about-me.md`, your three scripts, and two merged pull requests. Email [admin.gradsfoundry@gmail.com](mailto:admin.gradsfoundry@gmail.com) to say you're done.

**Next week you'll join the team and get your first real task.** It arrives here, in this repo, as a pull request. 🎉
