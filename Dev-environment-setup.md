## Recommended environment
1. Linux Ubuntu 20.04/ Mac Os Big Sur(required for ios app but not needed for android app)
1. Android SDK 30 ( Usually installed with flutter setup)

### Flutter

Install flutter and switch to the dev channel.
```bash
flutter channel dev
flutter upgrade
```

You can use the above commands with `flutter channel stable` to switch back to stable channel if you need it for something else.

### IDE 
Visual Studio Code

### Setup
1. Install Flutter dev
1. Setup the IDE with flutter and dart extensions
1. Setup an android simulator

```bash
make run
```
You can also use the visual studio code to run the app.

## Windows Setup
1. Install Visual Studio Code from [here](https://code.visualstudio.com/download)
1. Install Github Desktop from [here](https://desktop.github.com/)
1. Install Git package from [here](https://git-scm.com/download/win)

Setup SSH on Windows. 
1. Generate and configure SSH key from [here](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
1. Sometimes the bin path of git is not added to PATH. Please ensure following is added to Windows PATH
`C:\Program Files\Git\cmd`
(Help on how to configure PATH? Please follow this [link](https://www.computerhope.com/issues/ch000549.htm))


Running Visual Studio on Windows
1. Once above configurations are done, Run Visual Studio Code. 
1. Open New Terminal from Terminal menu.
1. In the command line window, type in `git` .It should resolve and not show any errors. If it generates an error, either git is not properly installed or windows PATH has not been updated correctly. Please try the configuration steps again.
1. Go to your Github Repo and copy the SSH path from the Code area under SSH menu.
More info on cloning a github repo is [here](https://docs.github.com/en/free-pro-team@latest/github/using-git/which-remote-url-should-i-use)
1. At this point, you can open the repo in Visual Studio.


