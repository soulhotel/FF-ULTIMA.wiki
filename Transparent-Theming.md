> NOTE: While this feature is fully supported. The final look, for `user.theme.transparent`, is still a wip. Transparency has many factors, like the context menu which requires additional support via the Operating System. Or the vertical tabs sidebar, which cannot be fully blurred from what I can tell... If you have any experience working with transparent windows pitch your ideas and let's make it as perfect as it can be. Everything is handled via chrome/theme/color-schemes/transparent/ffu-colorscheme.css.

### <ins>Support for Mica or Blurred Windows

FF Ultima supports Mica or Blurred Windows (All Operating Systems) through the use of the [Transparent Color Scheme](https://github.com/soulhotel/FF-ULTIMA/tree/main/theme/color-schemes/transparent/readme.md) (user.theme.transparent)

This color scheme simply makes the browser window transparent, and makes sure everything else blends in perfectly with whatever External method you use to enable Blur.

> Note: `user.theme.transparent` will not activate if you have other `user.themes` enabled.

### <ins>Setting up Mica for Windows

1. I need testers. Mica for Windows doesn't work in VM.

### <ins>Setting up Blur for KDE (gtk)

1. Blur Desktop Effect (default)
   - In `Desktop Effects` - Enable `✓ Background Contrast` - Enable  `✓ Blur`. 
   - In `Blur Settings ⚙️` - Keep Blur strength high - Keep Noise strength low.

2. Or [kwin-effects-forceblur](https://github.com/taj-ny/kwin-effects-forceblur) (recommended) 
   - In `Desktop Effects` - Enable `✓ Background Contrast` - Enable `✓ Better Blur`.
   - In `Better Blur Settings ⚙️` - Keep Blur strength high, Keep Noise strength low.
   - In `Better Blur Settings ⚙️` - In `Force Blur` - Enable `✓ Blur menus`.
   - Any other settings are up to your own preference.

### <ins>Setting up Blur for Mac

1. I need testers.

### <ins>Setting up Blur for Gnome (gtk)

1. Blur My Shell seems to be the only option for Gnome.
   - In Settings, in Applications, enable `Dynamic Blur`,
   - Keep `Focused window opacity` set to `full` for visibility.
   - Ensure you have Firefox is not blacklisted (is whitelisted).
   - You may have to restart Gnome Shell to see results: `Alt+F2`, type `r`.
