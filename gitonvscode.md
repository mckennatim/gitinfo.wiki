< [home](Home)
## git on vscode
When in fs, use a PS7 terminal and normal git commands. When in WSL you can use the source control commands in the vscode sidebar.

[delete github wiki revisions](https://gist.github.com/hacksalot/72517b9b1c145116e89e)

### workflow
- git pull //update a local repo

## git.sh

    #!/bin/sh
    echo $(pwd)
    rsync -av --exclude=".git" --exclude='node_modules' --exclude='*/dist' --exclude='*/prod' --exclude='*/*/dist' --exclude='*/*/prod' --exclude='*/node_modules' --exclude='*/*/node_modules' --exclude='*/package-lock.json' --exclude='*/*/package-lock.json'  . tags/$1
    git add . -A
    git commit -m"$1"
    git tag $1
    git push
    git push --tags