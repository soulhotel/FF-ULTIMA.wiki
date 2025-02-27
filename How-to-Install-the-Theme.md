# How to Install FF Ultima

> :construction: wip

Installing is very simple. It involves grabbing the latest/preferred version of FF-Ultima from the Release Page. And putting it inside of your Firefox Profiles folder.

FF Ultima is a userChrome Theme. And userChrome themes work by communicating with a `chrome folder` located in your `Firefox Profile folder`. Think of userChrome as your User Interface for custom theming. This folder typically holds `.css` files with the purpose of customizing elements of the Browser.

## First time?

<details>
<summary>Finding your Profile Folder (This is where the theme files go)</summary>


### There are two easy ways to find your Profile Folder, choose one:

1. Go to the about:support page/url.
2. Open directory
3. This takes you to your profile folder, typically named "default.release"

<img src="https://github.com/user-attachments/assets/e520eb35-f09c-4925-92f6-44be4ec18d51" width="850" />

>
1. Go to the about:profiles page/url.
2. If you have multiple firefox profiles, make sure you are working with the right one.
3. Open directory
4. This takes you to your profile folder, typically named "default.release"
 
<img src="https://github.com/user-attachments/assets/8e58c276-1015-436d-8414-6d4db3a4be4b" width="850" />

</details>

<details>
<summary>Initial Setup</summary>

>
- Please have Firefox's System-Theme enabled. You can change this later.

<img src="https://github.com/user-attachments/assets/c65972cf-88bf-41da-87d1-5d5a780230ba" width="650" />

- If your Profile Folder does not have a `chrome` folder inside of it, create a new one. If it does, make sure the `chrome` folder is empty.

...

- Typically userChrome themes require the user to also enable stylesheets in the about:config page, but this will be automatically handled through an included user.js file. More below.

...

</details>

## Installation.

###### ⬇️ Choose *one* of the installation methods below. ⬇️

<details><summary>The Easy Way</summary>

1. Download the latest version on the [release page](https://github.com/soulhotel/FF-CSS-ULTIMA/releases/latest).
2. Copy everything in the ffultima.zip into your `chrome` folder.
3. For first time installation, you need to apply the `user.js` to firefox to access the theme settings.
4. In the chrome folder, youll see the `user.js`, move it <ins>out the chrome folder and into the Profile Folder<ins>.
5. Restart Firefox.
6. <ins>**Wait** for Firefox to open</ins>, then delete the `user.js` file.
7. Go to `about:config` and search for `ultima` to see all of your settings.

###### :warning: You only need to touch the user.js when installing the theme for the first time. It's function is to enable userChrome and add theme settings to the about:config page. Do not copy the user.js file into the Profile Folder <ins>if you are just updating the theme to a new version</ins>. Unless you want all of your saved settings to be reset or unless told otherwise :).
</details>

<details><summary>The Hard Way</summary>

>
###### This method involves using Git and the Terminal - allowing easy install and updates. Harder for the less technical of people.
1. Open a terminal in your Profiles `chrome` folder.
2. Or in the terminal, navigate to your Profiles chrome folder `cd your\profile-folder\chrome`.
3. In the terminal, git clone the repo to install/update to the latest version:
```
# WINDOWS

# 1. Navigate to your Firefox Profile Folder
# 2. Git clone FF-Ultima into a `chrome` folder

cd C:\Users\You\AppData\Roaming\Mozilla\Firefox\Profiles\YourProfileFolder
git clone https://github.com/soulhotel/FF-ULTIMA.git chrome
```
```
# LINUX

cd ~/.mozilla/firefox/YourProfileFolder
git clone https://github.com/soulhotel/FF-ULTIMA.git chrome
```
5. In your chrome folder you'll have a file named `user.js`.
6. Move the `user.js` file <ins>OUT of the chrome folder and INTO your Profile Folder.</ins>
7. Restart Firefox.
8. **Wait** for Firefox to open, then delete the `user.js` file.
9. Go to `about:config` and search for `ultima` to see all of your settings.

###### :warning: You only need to touch the user.js when installing the theme for the first time. It's function is to enable userChrome and add theme settings to the about:config page. Do not copy the user.js file into the Profile Folder <ins>if you are just updating the theme to a new version</ins>. Unless you want all of your saved settings to be reset :).

</details>


###### :accessibility: Reading the [release page](https://github.com/soulhotel/FF-CSS-ULTIMA/releases/latest) is always recommended. When new versions of the theme come out - and they include new preferences in the about:config page, you may want to open the new user.js file and compare it to your current settings. You can either add the settings manually in the about:config page... or reapply the included user.js to get the new settings... or load your own editted user.js file that adds the new settings while keeping any other settings you've changed the same way. 