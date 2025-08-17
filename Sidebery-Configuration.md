- [How to use Sidebery without the Vertical-tab bar](https://github.com/soulhotel/FF-ULTIMA/wiki/Sidebery-Configuration/#how-to-use-sidebery-only-no-vertical-tab-bar)
- [Sidebery Color Schemes](https://github.com/soulhotel/FF-ULTIMA/wiki/Sidebery-Configuration#sidebery-color-schemes-optional)
- [For best compatibility](https://github.com/soulhotel/FF-ULTIMA/wiki/Sidebery-Configuration#for-best-compatibility-sidebery-settings)
- [For even more control](https://github.com/soulhotel/FF-ULTIMA/wiki/Sidebery-Configuration#for-even-more-control)

# How to use Sidebery *only* (No Vertical-tab bar)

🛈 Since Firefox 138, `sidebery autohide` pushes the browser content to the side when hovering it. This is default behavior. You can change this to overlay browser content by disabling the vertical tab bar. Here's how:

1. Open Sidebery
2. This <ins>only works with</ins> ExpandOnHover being `on` in the Settings Sidebar.
3. Enable `ultima.tabs.vertical.hide` to completely hide the Vertical tab bar.
   - `Optional` To keep the verttabbar accessible. Enable `ultima.tabs.vertical.hide.in.screenedge` to have them hide in screen edge.
   - `Optional` To keep the verttabbar accessible. Enable `ultima.tabs.vertical.hide.in.screencorner` to have them hide in bottom screen corner.
   - `Optional` Turn off `ultima.sidebar.revamped.hide.when.horizontal` if the revamped sidebar is still visible.


https://github.com/user-attachments/assets/20241a30-a7c5-4430-a6b5-ad65433005f9

...

# Sidebery Color Schemes (optional)

🛈 Since FF Ultima 2.1; Sidebery theming is automated through `user.theme.xtension.sidebery`. This setting will automatically apply your current Color Scheme colors to Sidebery. With some additional css adjustments, no further action needed. But if you ever want to change Sidebery theme, either change your Color Scheme `user.theme.` or turn off `user.theme.xtension.sidebery` to use default Sidebery. You can still modify it in Sidebery's Style Editor too (scroll down to see how).

https://github.com/user-attachments/assets/38df6a16-157e-4378-b340-cdda5d48b2ba

...

# For best compatibility, Sidebery Settings:

![sidebery](https://github.com/user-attachments/assets/c012bf97-e4f4-4539-96dd-b6d60d61e036)

![Screenshot_20250507_045918](https://github.com/user-attachments/assets/62ab45f8-fd58-4501-80c5-36a691986c1a)

...

# For even more (untested!) control:

🛈 Scroll down to `Other` in the Sidebery Style Editor. FF Ultima `uc` variables are recognized and editable. I haven't tested these much but it was a surprise to see Sidebery can pull up the variables from userChrome.

![Sidebery Style Editor](https://github.com/user-attachments/assets/7e87b15f-6fa4-4660-8262-88bab256e0e1)

🛈 While Sidebery isn't a dependency for FF Ultima, I did give it a little more attention to detail while re-theming it for FF Ultima 2.1. And It does look great now. Doesn't it?
