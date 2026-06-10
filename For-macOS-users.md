<p align="center">
  <a href="https://youtu.be/c2HrdSOoVD8">
    <img src="https://img.youtube.com/vi/c2HrdSOoVD8/0.jpg"/>
  </a>
</p>

<div align="center">
    For video learners, here is a great video made by David Allen.
</div>


After Git is set and a private repo is created:

1. Go to your local drive and right-click on it.
2. You should see `New Terminal at folder`, click it. If you don't see this option, check [this link](https://www.maketecheasier.com/launch-terminal-current-folder-mac/) to enable it.
3. Type `git clone git@github.com:{your-username}/{your-reponame}.git` and hit enter.
4. If it's your first time git clone something from GitHub, it will probably ask if you agree to authorized the connection, just type `Yes` and hit enter.
5. After it's done, you should see a new folder with your repo name.
6. Open the folder, there should have a hidden folder named `.git`.
7. Copy the `pre-commit` and `post-commit` files from this repo's [`git-hooks/`](https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/tree/main/git-hooks) folder (it's in the ZIP you downloaded in the [Workflow](https://github.com/CharlesChiuGit/Logseq-Git-Sync-101/wiki/%F0%9F%AA%9C-Workflow) step) into your graph's `.git/hooks/` folder.
8. Right click in `.git/hooks` and click `New Terminal at folder`, type

   ```bash
   chmod +x ./pre-commit && chmod +x ./post-commit
   ```

   to make those files executable by MacOS.

9. Open Logseq and add the folder with `.git` as your new graph.
10. Open Logseq > Settings > Version control > toggle on "Enable Git auto commit".
    1. If you don't want auto-commit to commit in the middle of writing, you can use the [git-plugin](https://github.com/haydenull/logseq-plugin-git) by [haydenull](https://github.com/haydenull) to commit manually by yourself.
11. Type something and wait few minutes to see if what you typed has also appear in GitHub.
12. If nothing goes wrong, you are a happy Logseq user!

## 💥Xcrun error:

`xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun`

Update **Xcode Command Line Tools**: `xcode-select --install`, [ref](https://stackoverflow.com/questions/52522565/git-is-not-working-after-macos-update-xcrun-error-invalid-active-developer-pa/52522566#52522566)