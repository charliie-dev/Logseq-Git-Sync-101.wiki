1. [GitHub](https://github.com/) account.
2. [Git](https://git-scm.com/downloads), for computer users.
3. [Working Copy](https://workingcopyapp.com/), for iOS/iPadOS users, partially free.
4. [a-Shell](https://holzschu.github.io/a-Shell_iOS/), for iOS/iPadOS users, free.
    - ⚠️ **Deprecated**: the a-Shell workflow is no longer maintained here; Working Copy is the recommended iOS/iPadOS option. See [For iOS/iPadOS users (a-Shell, Deprecated)](https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/wiki/For-iOS-iPadOS-users-\(a-Shell,-Deprecated\)).
    - ⚠️ Disclaimer: You need to work in a terminal; you might break your device if you don't know what you're doing, so proceed at your own risk.
5. [Termux](https://termux.com/), for Android users.
    - ⚠️ Disclaimer: You need to work in a terminal; you might break your device if you don't know what you're doing, so proceed at your own risk.

<details>
    <summary>What is Git?</summary>
    Git is a free and open source distributed version control system created by Linus Torvalds in 2005.
</details>

<details>
    <summary>What is GitHub?</summary>
    GitHub is a for-profit company that offers a cloud-based Git repository hosting service. Essentially, it makes it a lot easier for individuals and teams to use Git for version control and collaboration.
</details>

<details>
<summary>How does Git works?</summary>
<p align="center">
  <img src="https://miro.medium.com/max/1400/1*gPBljo_uRh-IBtHY2oB7ig.png"/>
</p>
<hr>
<p align="center">
  <img src="https://miro.medium.com/max/1400/1*2QHqhirz3VbOCjfEwFbVXA.png"/>
</p>
</details>

## ⚠️ Limitations of GitHub

1. Recommend repositories remain small, ideally less than 1 GB, and less than 5 GB is strongly recommended.
2. GitHub blocks pushes that exceed 100 MB, and you will receive a warning from Git when you attempt to add or update a file larger than 50 MB.
3. Use [Git Large File Storage (Git LFS)](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage), if you really need to track those big files with Git.

## ⚠️ Things you should avoid

1. Open multiple instances of Logseq at a time, e.g. open Logseq on your computer and on your phone at the same time. This will cause conflict in your repo.
2. Put large files in `assets` folder, like images, videos, etc.

## Common terminal command you should know

- `cd`: stands for `change directories`, ie, `cd downloads/` to go into your `downloads` folder in terminal.
- `ls -a`: stands for `list all`. This command will show everything in your current directory.
- `rm -r`: stands for `remove recursively`. This command will remove folders and files, ie, `rm -r downloads`.
- `pwd`: stands for `print working directory`, ie, `pwd` -> `/home/USER/downloads`.
- `mv`: stands for `move`, ie, `mv test1.md downloads/` will move `test1.md` to `downloads` folder.
- `cat`: stand for `concatenate`. This command will print the content of a file in terminal, ie, `cat test1.md`.