## Recommended environment
1. Linux Ubuntu 20.04
1. Android SDK 30

### IDE 
Visual Studio Code

### Setup
1. Install Flutter stable
1. Setup the IDE with flutter and dart extensions
1. Setup an android simulator

```bash
make run
```

## Windows Setup
-Install Visual Studio Code from [here](https://code.visualstudio.com/download)
-Install Github Desktop from [here](https://desktop.github.com/)
-Install Git package from [here](https://git-scm.com/download/win)

Setup SSH on Windows. 
-Generate and configure SSH key from [here](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
-Sometimes the bin path of git is not added to PATH. Please ensure following is added to Windows PATH
`C:\Program Files\Git\cmd`
(Help on how to configure PATH? Please follow this [link](https://www.computerhope.com/issues/ch000549.htm))


Running Visual Studio
-Once above configurations are done, Run Visual Studio Code. 
-Open New Terminal from Terminal menu
-In the command line window, type in `git` .It should succeed & show information. If it generates an error, that means either git is not properly install or PATH is incorrect. Try configuration steps again.
-Go to your Github Repo and copy the SSH path from the Code area under SSH menu
More info on cloning is [here](https://docs.github.com/en/free-pro-team@latest/github/using-git/which-remote-url-should-i-use)
-At this point, you can run the repo in Visual Studio