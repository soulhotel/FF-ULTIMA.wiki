<ins>Uninstall FF Ultima

> There are two ways to uninstall the theme.

1. Disable FF Ultima
   - On the about:config page
   - Set `toolkit.legacyUserProfileCustomizations.stylesheets` to false
   - This disables userChrome, css reading
   - Restart Firefox

2. Delete FF ultima
   - Delete the `chrome` folder containing the theme files
   - Restart Firefox
   - If you want to disable Firefox's new Sidebar change then...
   - On the about:config page...
   - Set `sidebar.revamp` to false
