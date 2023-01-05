### Set up Git

This is like typing in the account/password, so make sure you follow **ALL** the steps in [set-up-git](https://docs.github.com/en/get-started/quickstart/set-up-git).

NOTE: `SSH-key without passward` is preferred to use in this workflow, **PLEASE** set it properly, **PLEASE**. [Connecting over SSH Section Link](https://docs.github.com/en/get-started/quickstart/set-up-git#connecting-over-ssh)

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