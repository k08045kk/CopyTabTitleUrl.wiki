## Browser Action (Tooltip)
+ Display popup menu
  + Popup menu on browser action click
+ Copy format
  + Copy format with browser action click
+ Display copy completion notification
  + Show notification when copying




## Context Menu
Add an item to the right-click menu.

If there is no selection, it will not be added to the context menu. If there is only one item, a single menu is displayed; if there are more than one, they are grouped.



## Shortcut
You can change the shortcut from the browser's standard shortcut edit screen for extensions. The default setting is [Alt+C]. Using the shortcut, you can use the functions set in format / format2 for the active tab.

※ Note that [Ctrl+Shift+C] is already used for "Inspect" in Chrome.


## Format
### Standard
format          | description                           | version
---             | ---                                   | ---
`${title}`      | Page title                            | v0.0.7
`${url}`        | Page URL                              | v0.0.7
`${enter}`      | Newline characters (Windows:\r\n, Mac/Linux:\n)       | v0.0.9
`${$}`          | $                                     | v1.5.4

※Non-standard features will not work unless "Extended mode" is enabled.


### Basic
format          | description                           | version
---             | ---                                   | ---
`${title}`      | Page title                            | v0.0.7
`${url}`        | Page URL                              | v0.0.7
`${markdown}`   | ${title} markdown escapes             | v2.1.0 🧪
`${text}`       | Selected text or page title (※1)     | v1.5.2
`${selectedText}`       | Selected text or blank text (※1)     | v2.2.1 🧪
`${linkText}`   | Link text or page title (※2)         | v2.1.0 (Firefox only)
`${linkUrl}`, `${link}` | Link URL or page URL (※2)    | v2.1.0
`${src}`        | "src" URL or page URL (※3)           | v2.1.0
`${linkSelectionTitle}` | Link text or selected text or page title (※1,2)      | v2.2.0 🧪
`${selectionLinkTitle}` | Selected text or link text or page title (※1,2)      | v2.2.0 🧪
`${linkSrcUrl}` | Link URL or "src" URL or page URL (※1,2,3)   | v2.2.0 🧪
`${srcLinkUrl}` | "src" URL or link URL or page URL (※1,2,3)   | v2.2.0 🧪
`${index}`      | Serial number from 0 per window       | v1.5.2
`${tabId}`, `$(id}`     | Tab ID                        | v2.1.0 🧪, v1.5.2
`${windowId}`   | Tab host window ID                    | v2.1.0 🧪
`${favIconUrl}` | Favicon URL (※4)                     | v1.6.0 🧪

※1: Used in the selection context menus.  
※2: Used in the link context menu.  
※3: Used in the image context menu.  
※4: If it does not exist, output `undefined`.


### Character code
format          | description                           | version
---             | ---                                   | ---
`${enter}`      | Newline characters (Windows:\r\n, Mac/Linux:\n)       | v0.0.9
`${CR}`, `${r}` | Carriage Return (\r)                  | v1.1.1, v1.5.2
`${LF}`, `${n}` | Line Feed (\n)                        | v1.1.1, v1.5.2
`${tab}`, `${t}`| Horizontal Tab (\t)                   | v0.0.9, v1.5.2
`${$}`          | $                                     | v1.5.4
`${xXX}`        | Specify the character code in hexadecimal of "XX".    | v----- 🧪


### Date
format          | description                           | version
---             | ---                                   | ---
`${yyyy}`, `${yy}`      | year                          | v1.5.4
`${MM}`, `${M}` | month                                 | v1.5.4
`${dd}`, `${d}` | day                                   | v1.5.4
`${HH}`, `${H}` | hours (24 hours)                      | v1.5.4
`${hh}`, `${h}` | hours (12 hours)                      | v1.5.4
`${mm}`, `${m}` | minutes                               | v1.5.4
`${ss}`, `${s}` | seconds                               | v1.5.4
`${SSS}`, `${S}`| milliseconds                          | v1.5.4
`${AA}`, `${aa}`| AM/PM, am/pm                          | v2.2.2 🧪
`${AAAA}`, `${aaaa}`    | A.M./P.M., a.m./p.m.          | v2.2.2 🧪
`${W}`          | Sunday/Monday/Tuesday/Wednesday/Thursday/Friday/Saturday      | v2.2.2 🧪
`${WWW}`        | Sun/Mon/Tue/Wed/Thu/Fri/Sat           | v2.2.2 🧪

※`${yyyy}-${MM}-${dd}T${HH}:${mm}:${ss}.${SSS}`  
　`2020-04-03T00:48:23.456`


### URL
format          | description                           | version
---             | ---                                   | ---
`${href}`       | URL                                   | v1.5.6
`${origin}`     | URL origin                            | v1.5.6
`${protocol}`   | protocol:                             | v1.5.6
`${host}`       | hostname(:port)                       | v1.5.6
`${hostname}`   | hostname                              | v1.5.6
`${port}`       | (port)                                | v1.5.6
`${:port}`      | (:port)                               | v1.5.6
`${pathname}`   | /pathname                             | v1.5.6
`${search}`     | (?param)                              | v1.5.6
`${hash}`       | (#hash)                               | v1.5.6
`${username}`   | username                              | v3.1.0 🧪
`${password}`   | password                              | v3.1.0 🧪
`${username@}`  | username@                             | v3.1.0 🧪
`${username:password@}` | [URL origin](username:password@)  | v3.1.0 🧪

※If `(data)` does not exist, it is treated as an empty string.  
※${protocol}//${hostname}${:port}${pathname}${search}${hash}  
　`https://example.com:80/path/file?key=value&query#fragment`  
※[window.URL - Web API | MDN](https://developer.mozilla.org/docs/Web/API/URL)


### Sample
```
Plain:
${title}${enter}${url}
${title}
${url}

Markdown:
[${title}](${url})

HTML:
<a href="${url}">${title}</a>
<a href="${url}">${title}</a><br/>
<a href="${url}" target="_blank" rel="noopener">${title}</a>

LaTeX:
\url{${url}}
\href{${url}}{${title}}
	
Redmine:
"${title}":${url}

reStructuredText:
`${title} <${url}>`_
```

※ No automatic escaping to format strings is performed.


## Others
+ Enable format2
+ Enable extended context menu
  + Enable format3 through format9.
+ selection, link, image Set only format9 in the context menu
+ Edit the context menu title
  + Make the title of the context menu editable.
+ Decode the URL
  + Interprets percent encoding.
+ Decode the punycode
  + Interpret the punycode.
+ Copy format in text/html format
  + Copy not only text/plain but also text/html format.
+ Separate multiple tabs
  + Separate multiple tabs with a specified string.
  + Some formatting format are available. (Example: `${enter}`, `${CR}`, `${LF}`)
+ Newline character
  + Set `${enter}` explicitly.（Default: Windows:`CRLF` / Other:`LF`）
+ Exclude pinned tabs
  + Exclude pinned tabs from the selected tabs.
+ Enable multiple selection tabs
  + If multiple tabs are selected in the browser, treat them as active tabs. (You can select multiple tabs by pressing Ctrl / Shift)
+ Use English as the standard language
  + Disable the localization setting to display in English. (This is an alternative to poor translation)
+ Extended mode
  + It opens up advanced features that are hidden in the standard mode.

