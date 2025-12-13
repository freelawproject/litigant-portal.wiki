# Git is your friend

As a new employee or contractor at Free Law Project, it's important to have your commits and notifications connected to your `you@free.law` email. This guide is for those who want to maintain a single GitHub handle, preserving their commit history and still achieve this requirement to have the proper notifications flow to their `free.law` email as expected.  
A guide for folks who make a separate `free.law` GitHub handle can be found here(TBD).

## Easy Mode Git User overrides for Free Law Project commits
Git honors local directives over the global ones, and this fix works especially well if you only work in a few FLP repos. This updates your user information on a repo by repo basis, while still allowing your other code to default to your global settings. This is especially helpful if you want to keep a single GitHub handle to keep your commit history in one place. Git history is developer currency after all!

In the root directory of the repo you want to use a different email for git blame/credit and email notifications:
- Create a directory called `.git` (notice the leading dot)
- Create a file called `config` (no dot) in that directory and manually add the Git settings below. Use your own name and email of course, and be sure the email is associated with your GitHub profile as a backup email.

```bash
[user]
        name = Your Name
        email = you@yourdomain.com
```

Alternatively you can execute these commands from the root of the Git project in question and it will create the directory and config file for you. Make sure to double check the folder/file exist after these commands as the `--local` flag here is important for success, otherwise it will set your global settings.

```bash
git config --local user.name "Your Name"
```
```bash
git config --local user.email "you@yourdomain.com"
```

## Config to allow a full default settings and aliases with FLP overrides based on a parent directory, `~/work/` in the example below. This automates the manual 'easy-mode' solution above.
You're global git config should look something like this.

```bash
[user]
	name = mitch
	email = mitch@gitfu.org 

.... your preferences and settings here ....

[includeIf "gitdir:~/work/"]
	path = ~/.gitconfig-work
```

the bottom `[includeIF ...]` bit is the key here.
 This tells Git any repos that are below `~/work/` override any `.gitconfig` global settings with any directives in the `~/.gitconfig-work` file. This file can be very simple and look like this, but could also override other Git config settings or aliases that you deem important.

```bash
[user]
    email = mitch@free.law   
```

The combo of the `[includeIf]` in your global file, `.gitconfig` and the simple override setting in `.gitconfig-work` tells Git when to use each email for commits and notifications, while still keeping one overall GitHub account for all your commits and history.