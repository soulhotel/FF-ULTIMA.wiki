> 🛈 FF Ultima is a userChrome Theme. And userChrome themes work by communicating with a `chrome folder` located in your `Firefox Profile folder`. This folder typically holds `.css` files with the purpose of customizing elements of the Browser. So think of the `chrome` folder as your User Interface for managing <ins>everything userChrome</ins>.

Installing FF Ultima is as simple as grabbing the latest version from the Release Page. Then putting it into your Firefox Profile chrome folder. More on that below, including video demonstrations.


>
>
>

## First time?

<details>
<summary>Finding your Profile Folder (where the theme files go)</summary>

###### 🛈 Two ways to find your Profile Folder. Choose one: 🛈
1. Go to the about:support page/url.
2. Open directory
3. This takes you to your profile folder, typically named "default.release"

<img src="https://github.com/user-attachments/assets/e520eb35-f09c-4925-92f6-44be4ec18d51" width="850" />


1. Go to the about:profiles page/url.
2. If you have multiple firefox profiles, make sure you are working with the right one.
3. Open directory
4. This takes you to your profile folder, typically named "default.release"
 
<img src="https://github.com/user-attachments/assets/8e58c276-1015-436d-8414-6d4db3a4be4b" width="850" />
</details>

<details>
<summary>Initial Setup</summary>

###### 🛈 First time checklist 🛈
- [x] If your Profile Folder does not have a `chrome` folder, create one.
- [x] If your Profile Folder already has a `chrome` folder, empty it.
- [x] The theme will automatically enable userChrome stylesheets via user.js.
- [x] Please have Firefox's System-Theme enabled. You can change this later.

<img src="https://github.com/user-attachments/assets/c65972cf-88bf-41da-87d1-5d5a780230ba" width="650" />
</details>

>
>
>

## Installation

>
**⬇️ Choose *one* of the installation methods below. ⬇️**

<details><summary>The Easy Way</summary>

###### 🛈 Autoconfig Users should download the Source instead of the release Zip 🛈

1. Download the latest version on the [release page](https://github.com/soulhotel/FF-CSS-ULTIMA/releases/latest).
2. Copy everything in the ffultima.zip into your `chrome` folder.
3. For first time installation, you need to apply the `user.js` to firefox to access the theme settings.
4. In the chrome folder, youll see the `user.js`, move it <ins>out the chrome folder and into the Profile Folder<ins>.
5. Restart Firefox.
6. <ins>**Wait** for Firefox to open</ins>, then delete the `user.js` file.
</details>


<details><summary>The Hard Way</summary>

>
For this method, all you need is Git and a Terminal. It's harder for the less technical of people, but truth be told, this is the real "Easy Way".. I made a tool called [gituserChrome](https://github.com/soulhotel/git-userChrome), it fully automates the Installation Process of any userChrome theme, handling user.js, restarts, backing up existing chrome, etc.. By pasting one command (with the source of the theme attached) in terminal, you can fully install and update FF Ultima.
- To Install FF Ultima - copy/paste the command for your operating system.
###### LINUX ([BASH SCRIPT](https://github.com/soulhotel/git-userChrome)):
```
bash <(curl -s https://raw.githubusercontent.com/soulhotel/git-userChrome/main/gituserChrome.sh)
```

###### WINDOWS ([POWERSHELL SCRIPT](https://github.com/soulhotel/git-userChrome)):
```
powershell -NoProfile -ExecutionPolicy Bypass -Command "iex (irm 'https://raw.githubusercontent.com/soulhotel/git-userChrome/main/gituserChrome.ps1')"
```

###### MAC ([COPY LINUX](https://github.com/soulhotel/git-userChrome))
```
  ,-.       _,---._ __  / \
 /  )    .-'       `./ /   \
(  (   ,'            `/    /|         
 \  `-"             \'\   / |         whats in the box? oh..
  `.              ,  \ \ /  |         
   /`.          ,'-`----Y   |         it's linux.
  (            ;        |   '
  |  ,-.    ,-'         |  /          because Mac is basically linux..
  |  | (   |        hjw | /
  )  |  \  `.___________|/
  `--'   `--'
```
</details>

>
>
>

## After Installation..

<details><summary>Post Installation</summary>

>
- Go to `about:config` and search for `ultima` to see all of your settings. You should also see:
![image](https://github.com/user-attachments/assets/7c3c1fb9-8080-4823-9994-23e6af91498e)

- Also important to know that the `user.js` file only needs to be applied in two scenarios:
    - It's your first time installing the theme.
    - Or the [release page](https://github.com/soulhotel/FF-CSS-ULTIMA/releases/latest) says "user.js required" for new settings/versions of the theme.

- Visit [the Wiki](https://github.com/soulhotel/FF-ULTIMA/wiki) to learn more about what is possible:
    - Frequently asked questions
    - All theme settings (previews & explanations)
    - How to install, [uninstall](https://github.com/soulhotel/FF-ULTIMA/wiki/How-to-Uninstall-the-Theme), [update](https://github.com/soulhotel/FF-ULTIMA/wiki/How-to-Update-the-Theme)
    - Sidebery configuration (optional)
    - Videos, documentation, and a whole lot more..
---

</details>

## Links and Videos

###### 🛈 How to [update the theme (wiki)](https://github.com/soulhotel/FF-ULTIMA/wiki/How-to-Update-the-Theme) to a new theme version 🛈

###### 🛈 Video [installing FF Ultima](https://www.youtube.com/watch?v=FDYYm-Tt39I&list=PLTVs0Y4lTV55tEwbkGwlooQinDbge3a6O&index=3) 2.0 the "Easy Way" (youtube) 🛈

###### 🛈 Video [installing FF Ultima](https://www.youtube.com/watch?v=yc3xRjVgR8A&list=PLTVs0Y4lTV55tEwbkGwlooQinDbge3a6O&index=2&pp=gAQBiAQB) 2.6 on Windows the "Hard Way" (youtube) 🛈

###### 🛈 Video [installing FF Ultima](https://www.youtube.com/watch?v=Cb350ZcjUu0&list=PLTVs0Y4lTV55tEwbkGwlooQinDbge3a6O&index=3&pp=gAQBiAQB) 2.6 on Linux the "Hard Way" (youtube) 🛈

