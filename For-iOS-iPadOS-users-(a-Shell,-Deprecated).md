STOP!

STOP!

STOP! before you keep reading, read below line first!!!

**NOTE!!!: Please view deprecation details at https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/issues/33**

NOTE: All commands should be typed in a-Shell interface.
1. Open a-Shell and generate a new ssh-key for your device.
    - Basically, follow the steps in [here][^1], and a hidden `.ssh` folder will be automatically created in the a-Shell directory.
    - Important: Please remember the path of ssh-key is created, it's needed in step 6.
2. Change directory as you like with command `cd`. 
    - Learn some basic command in this [section][^2].
3. Type `lg2 clone git@github.com:{your-username}/{your-reponame}.git` and hit enter.
    - **lg2** is a built-in Git core methods in a-Shell, [ref][^3].
4. If it's your first time git clone something from GitHub, it will probably ask if you agree to authorized the connection, just type `Yes` and hit enter.
5. Config your git info:
   - `lg2 config user.name "John Doe"`
   - `lg2 config user.email johndoe@example.com`
6. Setup passphrase-free ssh connection, you can skip this step if you want to enter passphrase to start ssh connection every time.
   - `ssh-add /path/to/ssh-key`, for example, `ssh-add ~/Documents/.ssh/id_rsa` in my case. The path might varied, depends on your device.
7. Make Shortcut(Automation):
   - On Logseq open:
     <p align="center">
        <img src="https://user-images.githubusercontent.com/32497323/211211907-2e2f511b-80c1-4046-b62d-aab32c9b73db.png" width="50%"/>
     </p>
   - On Logseq exit:
     <p align="center">
        <img src="https://user-images.githubusercontent.com/32497323/211206910-0e345629-f9ea-49b1-b3dd-90c0569bcd8e.png" width="50%"/>
     </p>

8. Test the automations:
   - Make some modification in Logseq, then exit Logseq.
   - Verify your changes have been pushed to GitHub. If not, re-do above steps to check what's missed.
9. If nothing goes wrong, you are a happy Logseq user!

<details>
<summary>I just want to put a meme here...</summary>
  <img
  src="https://user-images.githubusercontent.com/32497323/211205142-72f17572-0750-4d84-a298-123ebb6d937d.png">
   </a>
</details>

[^1]: https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/wiki/%F0%9F%AA%9C-Workflow
[^2]: https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/wiki/Prerequisite#common-terminal-command-you-should-know
[^3]: https://github.com/libgit2/libgit2