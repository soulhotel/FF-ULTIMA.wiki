## A list of `Settings and Preferences` found on the about:config page.

To access theme settings:
1. Open Firefox
2. Type `about:config` in the URL Bar
3. Accept the warning & continue
4. Type `ultima` or `user.theme` to view the list

FF Ultima applies all of it's customization by filtering through user preferences (example: `ultima.vertical`) found on the about:config page. And below is a list of every custom preference as well as a brief preview of what it will do.

###### <p align="right">(click images for bigger resolution)</p>


| Preference                           | Function            | Preview             |
|--------------------------------------|---------------------|---------------------|
| Switching Tab Size                   |  `ultima.tabs.width.small` <br> `ultima.tabs.width.medium` <br> `ultima.tabs.width.large` <br> `ultima.tabs.width.huge` <br><br> :warning: Set one to true, the others false. | ![Screencast From 2024-11-07 21-47-47-mc](https://github.com/user-attachments/assets/c30e7798-8bcf-4381-ac9d-0611d46bdcf3) |
| ultima.tabs.vertical | when enabled, the tabs bar is transformed into a vertical layout (default) <br><br> when disabled, the tabs bar is reverted to a tabs on top layout (with modifications) | ![Screenshot from 2024-07-20 02-21-11](https://github.com/user-attachments/assets/d312964e-f4bc-4377-993b-f81495aebe2a) |  
| ultima.tabs.autohide                 | Enable/Disable Autohide for tabs <br><br> ℹ️ When autohide is off, vertical tabs will default to whichever `ultima.tab.size` setting you are using | ![autohideon](https://github.com/user-attachments/assets/30851f4f-0793-4587-bbff-28760308b60a) |
| ultima.tabs.vertical.hide            | Hide vertical tabs <br><br> ℹ️ To keep vertical tabs completely hidden | ![firefox_dnANLwlC7F](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/fd1153a0-95ef-4490-a929-92e0de632804) |
| ultima.tabs.vertical.onlyprivate     | Hide vertical tabs <br><br> ℹ️ To keep vertical tabs completely hidden ~ except for *in* Private Windows | ![vtip](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/9f4f4f65-74e3-4a2b-b552-f501429ccb21) |
| ultima.tabs.closetabsbutton          | Enable the close `x` button for vertical tabs. <br><br> ℹ️ You can multiselect tabs and press the x button to close them all. It functions just as regular Firefox tabs. <br><br> ℹ️ You can also middle click tabs to close them. | ![OyarZ6xz4D](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/1c190448-7502-435d-a27e-86f7a96364f3) |
| ultima.sidebar.autohide              | Autohide the Sidebar. Expanding it on hover. | ![firefox_dnANLwlC7F](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/fd1153a0-95ef-4490-a929-92e0de632804) |
| ultima.sidebar.hidden                | When the sidebar has autohiding enabled, it will become completely hidden < 1px <br><br> ℹ️ When used with `xstyle.squared` or `xstyle.squished` you can hover screen corners to trigger sidebar expansion | 🚧 |
| ultima.sidebar.longer                | When autohiding the sidebar, the expanded width will be longer (350px) | 🚧 |
| ultima.sideberry.autohide            | Autohide only Sideberry <br><br> ℹ️ The Sidebar will autohide/show only when Sideberry is displayed. Other Sidebar pages like Bookmarks, History, etc, will stay in a fully visible state. | [343008543-c6140b4c-7331-4c15-be0a-41af08037d5d.webm](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/b6412401-afe3-469b-8674-0dbd92ce6708) |
| ultima.theme.extensions              | Extensions-Panel theme, compact-icons or default list-view | ![themeextensions](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/b81bce27-5927-4a0d-9bd5-e970477458d9) |
| ultima.xstyle.containertabs          | Three optional styles for container tabs, make your pick | ![tc1](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/6b867554-6e9c-41a3-9c96-9ebc14d15b42) ![tc2](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/15fb335d-e9fa-402e-83a9-0ddd67581f94) ![tc3](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/afda38b4-5c4b-4093-b98f-63c138af2023) |
| ultima.xstyle.squared                | Square the theme; No margins, borders, or rounded corners | ![themesquared](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/ba858526-3178-462c-9bf0-4be3e4bc9ab0) |
| ultima.xstyle.squished                | Same as above, but preserving the theme's rounded aesthetic.. <br><br> No margins and borders | 🚧 |
| ultima.xstyle.urlbar                 | when add-on-themes are in use the url bar default view becomes transparent with no shadow | ![prev](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/6dcf6a31-c5cd-4b34-9885-9cb6022afb02) |
| ultima.urlbar.suggestions            | Toggle URL Bar suggestions on/off | ... |
| ultima.urlbar.centered               | Center URL Bar text | ... |
| ultima.urlbar.hidebuttons            | Hide URL Bar buttons unless hovered | ... |
| ultima.OS.(etc)                      | For linux title buttons to render correctly, select your DE | ... |
| ultima.OS.mac                        | This can be used regardless of OS, to simulate left side titlebar buttons. Mac Users will automatically have correct placement.  | ![os mac](https://github.com/soulhotel/FF-ULTIMA/assets/155501797/66226d4f-0a10-4c25-be5e-4d244c29ae92) |
| toolkit.tabbox.switchByScrolling     | When enabled, you can scroll through the tabs bar to switch up and down between them. <br><br> ℹ️ Depending on your workflow, you may like this preference. | ... |
| browser.newtabpage.activity-stream.newtabWallpapers.v2.enabled | enable to use firefoxs custom new tab backgrounds setting | 🚧 |
| ... | ... |