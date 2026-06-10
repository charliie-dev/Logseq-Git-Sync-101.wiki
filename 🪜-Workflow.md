### Set up Git

This is like typing in the account/password, so make sure you follow **ALL** the steps in [set-up-git](https://docs.github.com/en/get-started/git-basics/set-up-git).

NOTE: `SSH-key without passward` is preferred to use in this workflow, **PLEASE** set it properly, **PLEASE**. [Connecting over SSH Section Link](https://docs.github.com/en/get-started/git-basics/set-up-git#connecting-over-ssh)

NOTE: Some OS doesn't start `ssh-agent` by default. Here are some references to start it by default.
- Windows: [How to enable OpenSSH Agent to access your github repositories on Windows PowerShell](https://dev.to/aka_anoop/how-to-enable-openssh-agent-to-access-your-github-repositories-on-windows-powershell-1ab8)
- Linux: [Start ssh-agent on login](https://stackoverflow.com/questions/18880024/start-ssh-agent-on-login)
- macOS: [Proper use of SSH client in Mac OS X](https://www.getpagespeed.com/work/proper-use-of-ssh-client-in-mac-os-x)

Then you need to add a config telling ssh to use the credential you just created!

Here's how it work:

1. Add a **file** named `config` (without any extension) under `~/.ssh`
2. Edit it using your preferred text editor, add following text into the file
```
# github
Host github.com
    User git
    HostName github.com
    PreferredAuthentications publickey
    IdentityFile <path to your private key file>
    ServerAliveInterval 300
    ServerAliveCountMax 10
```
3. Test if it worked using command 
```
ssh -T git@github.com
```

NOTE: The `git@` part matters. `ssh -T github.com` (without `git@`) is a common typo that makes GitHub refuse the connection.

### Create a private repo

This is like creating a folder in GitHub, follow [create-a-repo](https://docs.github.com/en/get-started/quickstart/create-a-repo) to create a **private** repo.

NOTE: If you create a **public** repo, that means everyone on GitHub can see what you put in there. You don't want that, do you?

### Add .gitignore in your repo (Optional)

In your repo page > Add file > Create new file > Name your file: `.gitignore`.
Type those:

```.gitignore
logseq/bak/
logseq/.recycle
```

NOTE: For users before 0.8.11, you can choose to add `logseq/pages-metadata.edn` in `.gitignore` or upgrade to 0.8.11 and remove `logseq/pages-metadata.edn` since it's deprecated. [ref](https://github.com/logseq/logseq/releases/tag/0.8.11)

### Add .gitattributes in your repo (Optional, reduces journal merge conflicts)

When you edit the same journal/page on two devices, Git treats it as a conflict even if you only appended new blocks on each side. A `union` merge driver makes Git keep **both** sides instead of stopping with conflict markers, which fits Logseq's append-heavy journals well.

In your repo page > Add file > Create new file > Name your file: `.gitattributes`.
Type those:

```.gitattributes
*.md  merge=union
*.org merge=union
```

NOTE: `merge=union` concatenates both sides of a conflicting hunk (append-friendly), so nothing is lost — but it can leave **duplicate lines** that you may need to tidy up later, and it cannot resolve genuinely contradictory edits to the same line. Apply it only to text notes (`*.md` / `*.org`); never to assets/binaries, where concatenation would corrupt the file.

### Download this repo, for computer users

Click the green `Code` button of this repo and `Download ZIP`, then unzip it for later use.

### (Optional) git proxy

Set up git proxy:
```sh
git config --global http.proxy http://127.0.0.1:1087
git config --global https.proxy https://127.0.0.1:1087
```

Unset git proxy:
```sh
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### Now follows the steps depand on your OS.