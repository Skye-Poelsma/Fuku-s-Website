# Fuku's Website

A guide on web development by [@silly.fukukitaru](https://www.instagram.com/silly.fukukitaru/) on insta

- [Intro](#intro)
- [Resources](#resources)

## Intro

### Initial Notes

- **No AI will be used or required for this entire series. Fuck AI.**
- There **will** be oversimplifications. This is meant to be a beginner’s guide. As this guide progresses, added complexity might mean some of the oversimplified stuff is explained in more detail later on.
- These presentations will be available as read-only in case you want to check back on them. I also intend to make all the code public and free for everyone to use (as long as you follow the conditions on the license).
- And lastly, **be creative**! Websites can be beautiful, and I will be providing resources along the way to help your creativity. My hope is that, if you want to go more in depth, you not only copy the content I will be sharing, but also will be expanding on it and making it your own. Of course, you can also research and learn on your own and I want to encourage that, too.

### What Materials Am I Going to Use?

I'm going to be using apps that are available for all platforms, but you may use your own as you see fit.

#### IDE (Integrated Development Environment): Visual Studio Code

Basically a fancy text editor for programming. I'm going to be using Visual Studio Code (VSCode) as it's multiplatform and it's what I'm most used to. Additionally, VSCode has many extensions to streamline the process of making code.

> [!WARNING]
> **VSCODE INCLUDES A BUNCH OF AI STUFF WHICH IS REALLY UNNECESSARY AND JUST GETS IN THE WAY. THERE’S AN OPTION IN SETTINGS (Ctrl + , / ⌘ + ,) WHICH WILL DISABLE EVERYTHING AI**
> ![Screenshot of the VSCode setting you have to enable to disable AI. I recommend searching "disable ai" on the search bar, and it should be the first option that comes up.](guide/img/Disable_AI_VSCode.png)

##### Extensions

VSCode allows users to upload their own extensions so everyone may use them. In this guide, I will be using:

- [Auto Close Tag, by Jun Han](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
- [Auto Rename Tag, by Jun Han](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
- [Live Server (Five Server), by Yannick](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server)

Auto Close Tag and Auto Rename Tag automatically close or rename your HTML tags so you need to type less. Live Server (Five Server) allows you to run a local server hosting your website without having to publish it.

#### Version Control: Git/GitHub

This one is kind of optional, but it is useful to avoid losing your code. Additionally, I am going to be using it to have all my code public for everyone to see. There's also some website hosting services that pull straight from GitHub. Git is the technology GitHub is based on.
> [!WARNING]
> **GITHUB AUTOMATICALLY USES YOUR CODE TO TRAIN ITS LLMs. YOU MAY DISABLE THIS BY FOLLOWING THESE STEPS:**
>
> 1. Go to [https://github.com/settings/copilot/features](https://github.com/settings/copilot/features)
> 2. Look for "Allow GitHub to use my data for AI model training"
> 3. Turn it off (tbh, just turn off everything in that page)
>
> ![Screenshot of the relevant part of the GitHub Copilot features settings that disables LLM training on your code.](guide/img/Disable_AI_Training_GitHub.png)

#### Web Broswer: Mozilla Firefox

The web browser interprets the code and displays it in a readable way. You can use pretty much anything you want, but I will be using Mozilla Firefox, since it is an early adopter of many technologies and has strong support for developers. Also it’s orange and blue like Fukukitaru :3

![A silly meme about how Matikanefukukitaru is orange and blue like Mozilla Firefox's logo. It implies that you have to sacrifice her to get a copy of Mozilla Firefox.](guide/img/Fukufox.png)

### Git & GitHub

Considering you're using GitHub to see this, you already know how this works. Otherwise, check the [relevant presentation](guide/docs/Intro_Git_GitHub.pdf) for more info.

If you would like to use my code as a template, you can do so by running the following command:

```sh
git clone https://github.com/Skye-Poelsma/Fuku-s-Website
```

Also, remember to `git pull` to sync remote changes before you `git push` ;)

![A meme to remind you to git pull before you git push your changes](guide/img/git_pull_git_push_meme.png)

## Resources

- [My code!](https://github.com/Skye-Poelsma/Fuku-s-Website)
- [Git tutorial (from the official Git documentation)](https://git-scm.com/docs/gittutorial)
- [Conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Git Cheat Sheet](https://git-scm.com/cheat-sheet)
