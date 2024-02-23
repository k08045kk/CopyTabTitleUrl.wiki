## Browser Action
+ Show popup
  + Use format2
    + Include format2 in the popup.
  + Use context menu title 🧪 [v3.1.0]
    + Newline characters are not allowed in the title.
    + [title and URL] cannot be set. If you want to set it, please specify a space at the end.
  + Show format tooltip 🧪 [v3.1.0]
    + Set format in the title attribute.
  + Remember target 🧪 [v3.3.1]
    + Retains previous target settings.
+ Copy format
  + Show completion popup
    + Show notification when copying

※ Note: `${text}` and similar formats have some limitations in Browser Action functionality.  



## Context Menu
Add an item to the right-click menu.

If there is no selection, it will not be added to the context menu.  
If there is only one item, a single menu is displayed; if there are more than one, they are grouped.

+ Set only format9 in specific context menu 🧪🧪
  + Selection, Link, Image Set only format9 in context menus.
  + Expected usage: format9: `[${linkSelectionTitle}](${linkSrcUrl})`



## Keyboard Shortcut
You can change the shortcut from the browser's standard shortcut edit screen for extensions.  

+ Chrome: chrome://extensions/shortcuts
+ Firefox: [about:addons] > [⚙] > [Manage Extension Shortcuts]

The default setting for format is [Alt+C]. The initial setting for format2 is none.  
Using the shortcut, you can use the functions set in format / format2 for the active tab.

+ Use context menu target 🧪 [v3.3.2]

※ Note: [Ctrl+Shift+C] is already used for "Inspect" in Chrome.  
※ Note: `${text}` and similar formats have some limitations in Keyboard Shortcut functionality.  



## Format
You can freely create copy strings using the format ${value}.  

Please refer to following URL for details on format.  
see https://github.com/k08045kk/CopyTabTitleUrl/wiki/Format#format  

### Standard
format          | description                           | version
---             | ---                                   | ---
`${title}`      | Page title                            | v0.0.7
`${url}`        | Page URL                              | v0.0.7
`${enter}`      | Newline characters (Windows:\r\n, Mac/Linux:\n)       | v0.0.9
`${$}`          | $                                     | v1.5.4

※ Non-standard features will not work unless "Extended Mode" is enabled.


## Extended Format
+ Enable programmable format 🧪🧪 [v3.1.0]
+ Enable content script for active tab 🧪🧪 [v3.1.0]
  + Use page content using content script.
  + Selection text can now be used outside of context menus.
  + Works on active tab.
    + Use activeTab permission.
    + Does not use host permission.
+  Enable ${text0} - ${text9} 🧪🧪 [v3.3.4]

Please refer to following URL for details.  
see https://github.com/k08045kk/CopyTabTitleUrl/wiki/Format#programmable-format  
see https://github.com/k08045kk/CopyTabTitleUrl/wiki/Format#scripting  



## Others
+ Decode the URL
  + Interprets percent encoding.
+ Decode the Punycode
  + Interpret the Punycode.
+ Copy using Clipboard API 🧪 (Firefox only)
  + dom.event.clipboardevents.enabled=false Countermeasure.
+ Copy in text/html format 🧪
  + Copy not only text/plain but also text/html format.
  + When matching the regular expression /<.+>/
+ Copy space if empty string 🧪🧪 [v3.3.5]
+ Newline character 🧪
  + Set `${enter}` explicitly.（Default: Windows:`CRLF` / Other:`LF`）
+ Separate multiple tabs 🧪
  + Separate multiple tabs with a specified string.
  + Some formatting format are available. (Example: `${enter}`, `${CR}`, `${LF}`)
+ Exclude pinned tabs
  + Exclude pinned tabs from the selected tabs.
+ Exclude hidden tabs (Firefox only)
  + Exclude hidden tabs from the selected tabs.
+ Use English on Options page [v3.1.0]
  + The Options page is displayed in English.
+ Use Extended Edit Mode 🧪🧪 [v3.1.0]
  + Edit the target in the context menu of [title and URL][title][URL].
  + Edit the format of [title and URL][title][URL].
  + Show options that don't work on mobile.
+ Use Extended Mode
  + It opens up advanced features that are hidden in the standard mode.

