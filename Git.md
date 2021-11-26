# Git

## Olika kommandon

- `git clone`
- `git pull`
- `git push`
- `git add`
- `git commit`
- `git commit -m "meddelande"`

```
    bjorn@LAPTOP-VCMMV9IR:/mnt/c/Users/Björn Pettersson/src/wiki.wiki$ git push
    Enter passphrase for key '/home/bjorn/.ssh/id_rsa':
    Enumerating objects: 5, done.
    Counting objects: 100% (5/5), done.
    Delta compression using up to 8 threads
    Compressing objects: 100% (3/3), done.
    Writing objects: 100% (3/3), 433 bytes | 7.00 KiB/s, done.
    Total 3 (delta 0), reused 0 (delta 0)
    To github.com:zocom-bjorn-pettersson/wiki.wiki.git
    71a5510..427c8c1  master -> master
```

### Git status

Exempel:

```shell
bjorn@LAPTOP-VCMMV9IR:/mnt/c/Users/Björn Pettersson/src/wiki.wiki$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Java.md

no changes added to commit (use "git add" and/or "git commit -a")
```

Det här såg jag när jag hade ändrat i filen `Java.md`.