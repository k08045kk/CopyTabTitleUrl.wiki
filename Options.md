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

+ Set only format9 in specific context menu 🗑️🧪🧪
  + Selection, Link, Image Set only format9 in context menus.
  + [Enable `$${menu}` on `$${textn}` 🧪🧪] can be used instead.
  + Expected usage: format9: `[${linkSelectionTitle}](${linkSrcUrl})`
+ Enable `$${menu}` on `$${textn}` 🧪🧪 [v3.4.1]
  + You must enable [Enable programmable format 🧪🧪][Enable $${text0} - $${text9} 🧪🧪] to use it.
  + `${text0}` = `${menu=true}${menuTitle='format10'}${menuTarget='tab'}[${title}](${url})`
  + `${menu}` = (`true` / `"true"`)
  + `${menuType}` = (`normal` / `separator` / default:`normal`)
  + `${menuTarget}` = (`tab` / `window` / `all` / default:`tab`)
  + `${menuTitle}` = Title text (default: `formatn`)
  + `${menuContexts}` = `["page","selection"]` (default: user setting)
  + `${menuDocumentUrlPatterns}` = `["example.com"]` (default: none)
  + `${menuTargetUrlPatterns}` = `["example.com"]` (default: none)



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
  + Example: Enable:  `https://translate.google.co.jp/?text=日本語`
  + Example: Disable: `https://translate.google.co.jp/?text=%E6%97%A5%E6%9C%AC%E8%AA%9E`
+ Decode the Punycode
  + Interpret the Punycode.
  + Example: Enable:  `https://日本語.jp/`
  + Example: Disable: `https://xn--wgv71a119e.jp/`
+ Copy using Clipboard API 🧪 (Firefox only)
  + Try this if copying doesn't work in Firefox.
  + dom.event.clipboardevents.enabled=false Countermeasure.
  + Enable:  `navigator.clipboard.writeText()`.
  + Disable: `document.execCommand('copy')`.
+ Copy in text/html format 🧪
  + Copy not only text/plain but also text/html format.
  + When matching the regular expression /<.+>/
  + Does not work if [Copy using Clipboard API] is enabled.
+ Copy space if empty string 🧪🧪 [v3.3.5]
  + If an empty string is to be copied, a space will be output.
  + If you paste empty characters, you cannot overwrite the selected string. This can be misleading when debugging.
+ Newline character 🧪
  + Set `${enter}` explicitly.（Default: Windows:`CRLF` / Other:`LF`）
  + Older MacOS are not considered.
+ Separate multiple tabs 🧪
  + Separate multiple tabs with a specified string.
  + Some formatting format are available. (Example: `${enter}`, `${CR}`, `${LF}`)
+ Exclude pinned tabs
  + Exclude pinned tabs from the selected tabs.
+ Exclude hidden tabs (Firefox only)
  + Exclude hidden tabs from the selected tabs.
  + Firefox's tab management extension allows you to hide some of the tabs on the tab bar.
+ Use English on Options page [v3.1.0]
  + The Options page is displayed in English.
+ Use Extended Edit Mode 🧪 [v3.1.0]
  + Displays functions marked with 🧪🧪.
  + Edit the target in the context menu of [title and URL][title][URL].
  + Edit the format of [title and URL][title][URL].
  + Show options that don't work on mobile.
+ Use Extended Mode
  + Displays functions marked with 🧪.
  + It opens up advanced features that are hidden in the standard mode.

