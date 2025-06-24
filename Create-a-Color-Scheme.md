
*A Detailed Guide for creating Color Schemes in FF Ultima. (with pictures & video)*

## Color Scheme Overview

Color Schemes are centralized to 3 files.

1. `ffu-internal-appearance.css •` controls the default look of FF Ultima.
    - This controls the default ff ultima look, even when not using a color scheme.
    - Colorschemes override the colors in this file to create themes.
    - You don't need to worry about this file.
2. `ffu-colorscheme.css •` controls how a color scheme will look.
    - each color scheme can be found in chrome/theme/color-schemes/example/`ffu-colorscheme.css`
    - the colorscheme file basically overwrites the color of the browser using color variables.
3. `apply-cs.css •` takes all the colors from the the colorscheme file and makes them available to:
    - the browser
    - extensions & all websites
    - & wallpapers
4. So `ffu-colorscheme.css` makes a color scheme & `apply-cs.css` applies it everywhere.

## Let's create a Color Scheme

The entire process for creating a theme:
- Come up with a name, for this example let's do: `soho`
- Add the theme name into `apply-cs.css`
- And <ins>**copy**</ins> one of the existing colorschemes so that you can turn it into `soho`
- Then edit the colors.

> You can name the theme anything, even your own name.


![1 go to chrome theme apply-cs]()

![2 add your theme to the list](https://github.com/user-attachments/assets/dc55ab76-727a-499d-85ad-d5022f94b2ea)

![3 Make a copy of a color scheme](https://github.com/user-attachments/assets/79c5383b-4f06-469c-8de0-26c0432372e4)



<img src="https://github.com/user-attachments/assets/5d3e06e9-22aa-4179-b76e-3669289dafdd" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />
<img src="" width="30%" />


## Enabling your Color Scheme

If you haven't already, open the `chrome/theme/color-schemes` folder. And open `apply-cs.css` in any text editor.
- `apply-cs.css •` has 3 list, these list make the theme available to:
    - the browser
    - extensions & websites
    - & wallpapers
    - replace "YourName" with the name of your theme. (there are 5 YourName's)
    - replace "YourWallpaper" with your own wallpaper, or reuse an existing one.
    - I highly recommend using `find & replace` (ctrl+f) to replace "YourName" all at once.

> You should also add your color scheme into the list in user.js, but you can just do that on the about:config page.

## Creating the Color Scheme (Part 1)

In `chrome/theme/color-schemes`, <ins>**copy**</ins> one of the color schemes that you want to use as a foundation. I recommend `default` if you want more control. And `catppuccin` if you only want to setup colors. For this example, I'm going to assume you are working with `default`. All files follow the same format.

- Make a copy of the `default` folder, and name it your theme (example: `soho`).
- Inside of the `soho/` folder, you'll find `ffu-colorscheme.css`, open it in a text editor.
- These lines in the file are all you need to create a color scheme:
    - `Line 4 •` File Desc: `soho` color scheme.
    - `Line 17 to 43 •` all the colors for dark mode.
    - `Line 48 to 74 •` all the colors for light mode.
- You can honestly edit all the colors here and be finish. But it doesn't make sense to do this blind. So let me show you how to create a color scheme live in Firefox.
- Actually Wait! I recommend doing this before we continue:
    - On Line 17, edit `--uc-browser-color` right now. Replace the color with `red`. You'll see why later.

```
--uc-browser-color: red;
```


## Creating the Color Scheme (Part 2)

The best way to create a color scheme is live, inside of Firefox. You've already enabled the theme, all the files are setup. Now all we have to do is change the colors & see the results. To do this we are going to use Firefox's built-in Browser Toolbox.

Note: If you are reading this on Firefox, userChrome won't recognize the new files until you restart the Firefox Browser.

- In Firefox, go to the about:config page and make sure your theme (example: `soho`) is turned on.
    - `about:config` -> type `user.theme.soho` -> add to `+` the list.
    - `about:config` -> type `user.theme` -> turn off all other themes.
- If you followed my recommendation in `Part 1`, your Browser should now be red. Let's change the colors now..
<br>

- Open the browser toolbox (live debugger) with `ctrl+shift+alt+I`
- At the top you will see Tabs, by default you will be on the `Inspector` Tab.
- Switch to the `Style Editor` tab.
- Use the search bar to find your `ffu-colorscheme.css` file.
- Make sure you're on the right file. The file should have your theme name (example: `soho`) at the top.
- Like I said in `Part 1`: *"these lines are all you need to create a color scheme.."*
    - `Line 17 to 43 •` all the colors for dark mode.
    - `Line 48 to 74 •` all the colors for light mode.
- Start changing colors. You will see the Browser Colors changing with every edit you make.
- You can save your changes straight to the file too. Press `ctrl+s` or click <ins>save</ins> next to the file name.
- You can undo & redo mistakes with `ctrl+z` & `ctrl+y`.
- You can also peek at the other `ffu-colorscheme` files in the file list for inspiration.

## Fine-tuning Appearances (optional)

- Beyond line 78, of the color scheme file.. You'll see how the color scheme overrides existing firefox variables to setup all of the colors.
- You can make the browser as ugly, or as pretty, as you want it to be.
- Even further, you can control "when" and "where" the colors are applied to "what".
- Most color schemes keep the same border-radius (--uc-button-border-radius) for buttons, you don't have to.
- Most color schemes keep the same Custom Icons. You don't have to.
- You can even delete everything under line 78 & let FF Ultima handle the rest.

## Finalizing your Color Scheme.

Now that you have your Shiny New Theme, you can switch between your theme & others, anytime, in about:config.

Note: If you would like your theme to be included in future updates of FF ULTIMA you can share it through the Github. You would then be considered a Contributor to 'FF ULTIMA' by providing an alternate Style to many other Users of the theme. And Your Color Scheme will be easily enabled and kept updated with future versions of FF ULTIMA.

To share your theme, you can submit a pull request (recommended) or open an issue, with the uploaded files. See also: [Color Scheme Presentation](https://github.com/soulhotel/FF-ULTIMA/tree/main/theme/color-schemes/catppuccin-mocha). Remember the folder you copied to create the color scheme folder, use that as a template to present the Color Scheme to other Users. Credit Yourself, and provide more details if you want to.

With that said, I'll take care of the rest. Best regards, *Soulhotel*.




---
---
---
---
---
---
---
---
---
---
---
---

The guide below is outdated as of FF Ultima 3.0


## A Detailed Guide to creating Color Schemes of FF Ultima. (with pictures)

###### It's recommended to use the Browser Toolbox (for live editing & debugging)

- [First, Decisions](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#so-you-want-to-create-a-color-scheme)
- [Enabling the Color Scheme to edit it live](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#enabling-the-color-scheme)
- [Making the Theme](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#making-the-theme)
- [Using the Browser Toolbox](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#using-the-browser-toolbox-to-see--edit-your-color-scheme-in-real-time)
- [Using the Browser Toolbox, an even better way](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#using-the-browser-toolbox---an-even-better-way)
- [Finalizing your Color Scheme](https://github.com/soulhotel/FF-ULTIMA/wiki/_new?wiki%5Bname%5D=_Sidebar#finalizing-your-color-scheme)

<!-- ![ff-editions](https://github.com/user-attachments/assets/3353a604-426c-45c4-adc9-640f644cedf0) -->
<img src="https://github.com/user-attachments/assets/3353a604-426c-45c4-adc9-640f644cedf0" width="700" />

## So you want to create a color scheme?

First decide if it's going to be a `dark mode` theme or `light mode` theme. Then name your Color Scheme:
- `dark`
- `Dracula`
> Example: a Dark Mode theme, named Dracula.

With this, we will first enable the theme, then create it in real-time. Change `Dracula` to whatever name you want.

### Enabling the Color Scheme

1. open > chrome/`user.js`
   - to add your theme to the about:config page.
   - at the top of user.js, you will see the 'color schemes' section.
   - add your theme to the list:
```
user_pref("user.theme.dark.`dracula`", true);
```

<details><summary>(Click me) 🖼️ Preview of the list format</summary>

![2024-07-16_21-00](https://github.com/user-attachments/assets/c34614f8-eef5-4cc2-8394-1c3b8f088b02)
</details>

2. open > chrome/themes/`all-color-schemes.css`
   - to link your theme file to the about:config setting
   - enter your theme into the list.
```
@import url('all-global-theme-`dracula`.css') -moz-pref ("user.theme.dark.`dracula`");
```
   
  
<details><summary>(Click me) 🖼️ Preview of the list format</summary>

![image](https://github.com/user-attachments/assets/04fe3c88-5ae3-4029-850b-4bb263374afe)
</details>

3. custom new tab page wallpaper
   - name your background after the theme: `dracula.png` (or .jpg)
   - put the background in `chrome/theme/pic/`dracula.png
   - open > `chrome/themes/all-color-schemes-wallpapers.css`
   - enter your theme into the list.
   - if you have no wallpaper, use any background in the `chrome/theme/pic/` folder.
   
<details><summary>(Click me) 🖼️ Preview of the list format</summary>

![2024-07-16_20-53](https://github.com/user-attachments/assets/d21ca554-fc9e-4b56-8d85-b19d2943395c)
</details>

## Making the Theme

- To make a color scheme you need to make `all-global-theme.dracula.css`
- Luckily for you, this is already taken care of.
- open > `chrome/theme` folder
- Make a copy of `all-global-theme-catppuccin.css` (for dark mode)
- Or make a copy of `all-global-theme-gruvbox-l.css` (for light mode)
- It doesn't matter which foundation you pick, just make sure to copy a dark theme if making dark, light if light.
- Rename the copy > all-global-theme-`dracula`.css
- Line 18 to line 55 - are all of the colors that make the color-scheme.
- Choose your colors.
- Line 63 to 115 - are variables you can use to fine-tune elements effected by the colors above.
- You only need to edit lines 18-55.
- But the freedom is yours to create a Theme however you want it.
- To see and use your theme, you still need to enable it in about:config.
- So, restart firefox.
- Go to about:config > and type in your theme: `user.theme.dark.dracula`
- Press the `+` Plus button. To enable it.

### Using the Browser Toolbox to see & edit your Color Scheme in real-time.

> In this tutorial I'm editting the catppuccin theme, but the same applies to your custom theme.

- Open the browser toolbox (live debugger) with `ctrl+shift+alt+I`.
- On the right side (css properties) you'll notice at the very top, all of the `-uc-etc` variables in one place.
- These are the variables from line 18-55, all the colors used to create the catppuccin theme. :)
- Try changing `--uc-ultima-window` to `red`, or `rgb(255,0,0)`. You'll notice the browser window is now red.
- Make your edits, see the results, and carry them over to the your theme file. (easier method below)

![prev](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/499509f7-a9fc-4d14-bbba-262e2c1922b9)

### Using the Browser Toolbox - An even better way.

- Open the browser toolbox (live debugger) with `ctrl+shift+alt+I`
- At the top you will see tabs, by default you will be on the `Inspector` tab.
- Switch to the `Style Editor` tab.
- Use the search bar to find your theme `all-global-theme-dracula.css`.
- Just like above, you can edit the colors here and see the results live.
- Pressing `ctrl+s` after making changes, will save the changes straight to the file!
- This means you don't have to copy and paste your changes back and forth.

![prev22](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/2ef0e790-3285-4a89-a9f2-44774c64c41b)

### Finalizing your Color Scheme.

Now that you have your New Shiny Theme, you can switch between the theme and others anytime in about:config

Note: If you would like your theme to be included in future updates of FF ULTIMA you can share it through the github. You would then be considered a Contributor to 'FF ULTIMA' by providing an alternate Style to many other Users of the theme. And Your Color Scheme will be easily enabled and kept updated with future versions of FF ULTIMA.

To share your theme, you can submit a pull request (recommended) or open an issue, with the editted files. See also: [Color Scheme Presentation](https://github.com/soulhotel/FF-ULTIMA/tree/main/theme/color-schemes/catppuccin-mocha). This folder can be seen as a template - for presenting your theme to Users. You can also creditting yourself, and perhaps providing additional details if necessary.

With that said, I'll take care of the rest. Best regards, Soul Hotel.

  
