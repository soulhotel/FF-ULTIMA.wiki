> NOTE: While this feature is fully supported. The final look, for `user.theme.transparent`, is still a wip. Transparency has many factors, like the context menu which requires additional support via the Operating System. Or the vertical tabs sidebar, which cannot be fully blurred from what I can tell... If you have any experience working with transparent windows pitch your ideas and let's make it as perfect as it can be. Everything is handled via chrome/theme/color-schemes/transparent/[ffu-colorscheme.css](https://github.com/soulhotel/FF-ULTIMA/blob/main/theme/color-schemes/transparent/ffu-colorscheme.css).

## Support for Mica or Blurred Windows

FF Ultima supports Mica or Blurred Windows (All Operating Systems) through the use of the [Transparent Color Scheme](https://github.com/soulhotel/FF-ULTIMA/tree/main/theme/color-schemes/transparent/readme.md) (user.theme.transparent). This color scheme simply makes the browser window transparent, and makes sure everything else blends in perfectly with whatever External method you use to enable Blur.

> Note: `user.theme.transparent` will not activate if you have other `user.themes` enabled.

<img src="https://github.com/user-attachments/assets/f78d6606-e194-4b48-a395-145874789575" width=49%>
<img src="https://github.com/user-attachments/assets/3be6c64b-338a-4c65-a183-3a0ac16896b5" width=49%>

## Windows Setup

1. Firefox about:config
   - In `about:config` - `user.theme.transparent` & `browser.tabs.browser.tabs.allow_transparent_browser` true.
   - The user.js already handles every other necessary setting.

2. Mica4Everyone
   - Ensure your browser is not blacklisted.
   - I believe no other setup is required here.

## KDE Setup

1. Blur Desktop Effect (default)
   - In `Desktop Effects` - Enable `✓ Background Contrast` - Enable  `✓ Blur`. 
   - In `Blur Settings ⚙️` - Keep Blur strength high - Keep Noise strength low.

2. Or [kwin-effects-forceblur](https://github.com/taj-ny/kwin-effects-forceblur) (recommended) 
   - In `Desktop Effects` - Enable `✓ Background Contrast` - Enable `✓ Better Blur`.
   - In `Better Blur Settings ⚙️` - Keep Blur strength high, Keep Noise strength low.
   - In `Better Blur Settings ⚙️` - In `Force Blur` - Enable `✓ Blur menus`.
   - Any other settings are up to your own preference.

## Mac Setup

1. I need testers.

## Gnome Setup

1. [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) seems to be the only option for Gnome.
   - In Firefox `about:config` - `browser.tabs.browser.tabs.allow_transparent_browser` true.
   - In Blur My Shell `Settings` - In `Applications` - Enable `Dynamic Blur`,
   - Keep `Focused window opacity` set to `full` for visibility.
   - Ensure Firefox is not blacklisted (is whitelisted).
   - You may have to restart Gnome Shell to see results: `Alt+F2`, type `r`.
