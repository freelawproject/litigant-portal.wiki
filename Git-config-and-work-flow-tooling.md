# Git is your friend

New employees and contractors may just need an easy way to make sure their commits are being credited to the correct email, and thus sending notifications and comment threads to that email as well. This wiki page looks to grow into an 'all things' best practices for the FLP work flow for Git across Linux, MacOS, and windows, and be as IDE agnostic as possible.

## Easy Mode Git User overrides for Free Law Project commits
Git honors local directives over the global ones, and this fix works especially well if you only work in a few FLP repos. This updates your user information on a repo by repo basis, while still allowing your other code to default to your global settings. This is especially helpful if you want to keep a single GitHub handle to keep your commit history in one place. Git history is developer currency after all!

In the root directory of the repo you want to use a different email for git blame/credit and email notifications:
- Create a directory called `.git` (notice the leading dot)
- a file called `config` and manual add the directive below, using your own info of course, and be sure the email is associated with your GitHub profile, even as a backup email.

```bash
[user]
        name = Your Name
        email = you@yourdomain.com
```

Alternatively you can execute these commands from the root of the FLP Repo in question and it will create the directory and config file for you. Make sure to double check it exists after these commands as the `--local` flag here is important for success, otherwise it will set your global settings.

```bash
git config --local user.name "Your Name"
```
```bash
git config --local user.email "you@yourdomain.com"
```

## Config to allow a full default settings and aliases with FLP overrides based on a parent directory, `~work` in the example below
<WIP>
