## Browser Action (Tooltip)
+ Show popup
  + Use format2
    + Include format2 in the popup.
  + Use context menu title
  + Show format tooltip
    + Set format in the title attribute.
+ Copy format
  + Show completion popup
    + Show notification when copying




## Context Menu
Add an item to the right-click menu.

If there is no selection, it will not be added to the context menu.  
If there is only one item, a single menu is displayed; if there are more than one, they are grouped.



## Keyboard Shortcut
You can change the shortcut from the browser's standard shortcut edit screen for extensions.  

+ Chrome: chrome://extensions/shortcuts
+ Firefox: [about:addons] > [⚙] > [Manage Extension Shortcuts]

The default setting for format is [Alt+C]. The initial setting for format2 is none.  
Using the shortcut, you can use the functions set in format / format2 for the active tab.

※ Note: that [Ctrl+Shift+C] is already used for "Inspect" in Chrome.  
※ Note: `${text}` and similar formats are not available as keyboard shortcuts.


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
<del>`${markdown}`</del>   | <del>${title} markdown escapes</del>             | v2.1.0 - v3.1.0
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
`${TAB}`, `${t}`| Horizontal Tab (\t)                   | v0.0.9, v1.5.2
`${$}`          | $                                     | v1.5.4
<del>`${xXX}`</del> | <del>Specify the character code in hexadecimal of "XX".</del> | v----- 🧪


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
`${day}`, `${dayOfWeek}`| 0=Sun/1=Mon/2=Tue/3=Wed/4=Thu/5=Fri/6=Sat | v3.1.0 🧪

※`${yyyy}-${MM}-${dd}T${HH}:${mm}:${ss}.${SSS}`  
　`2020-04-03T00:48:23.456`


### URL
format          | description                           | version
---             | ---                                   | ---
`${href}`       | URL                                   | v1.5.6
`${origin}`     | URL origin                            | v1.5.6
`${protocol}`   | protocol:                             | v1.5.6
`${username}`   | (username)                            | v3.1.0 🧪
`${password}`   | (password)                            | v3.1.0 🧪
`${username@}`  | (username@)                           | v3.1.0 🧪
`${username:password@}`   | (username:password@)        | v3.1.0 🧪
`${host}`       | hostname(:port)                       | v1.5.6
`${hostname}`   | hostname                              | v1.5.6
`${port}`       | (port)                                | v1.5.6
`${:port}`      | (:port)                               | v1.5.6
`${pathname}`   | /pathname                             | v1.5.6
`${search}`     | (?param)                              | v1.5.6
`${hash}`       | (#hash)                               | v1.5.6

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


## Programmable Format 🧪
+ Enable programmable format

### Value
format          | description                           | version
---             | ---                                   | ---
`${undefined}`  | 'undefined' (String)                  | v3.1.0 🧪
`${null}`       | 'null' (String)                       | v3.1.0 🧪
`${true}`       | true (Boolean)                        | v3.1.0 🧪
`${false}`      | false (Boolean)                       | v3.1.0 🧪
`${NaN}`        | NaN (Number.NaN)                      | v3.1.0 🧪
`${Infinity}`   | Infinity (Number.POSITIVE_INFINITY)   | v3.1.0 🧪
`${text0}` - `${text9}` | text data                     | v3.1.0 🧪

### Control Function
format          | description                           | version
---             | ---                                   | ---
`${Math.fn()}`  | calculation / control functions       | v3.1.0 🧪
`${String.fn()}`| string functions                      | v3.1.0 🧪

Math.fn(): add / sub / mul / div / mod / lt / lte / gt / gte / cond / condn / eq / neq / and / or / not  
String.fn(): fromCharCode / fromCodePoint  

### Function
format          | description                           | version
---             | ---                                   | ---
`${in}`         | string                                | v3.1.0 🧪
`${integer}`    | Number. <br>Only integer values are allowed.   | v3.1.0 🧪
`${"string"}`, `${'string'}` | String. <br>"}" cannot be used. <br>There is also no escape processing.   | v3.1.0 🧪
`${out=in}`     | Assignment. No output is produced. <br>Assignment to reserved words is not possible.   | v3.1.0 🧪
`${in[idx]}`, `${in[key]}`  | Accessing array and object.            | v3.1.0 🧪
`${in.fn}`      | property access                       | v3.1.0 🧪
`${in.fn(arg1,arg2)}` | Function. Up to 2 arguments.    | v3.1.0 🧪

in.fn: length  
in.fn(): replace / replaceAll / substring / slice / padStart / padEnd / at / charAt / charCodeAt / codePointAt / repeat / startsWith / endsWith / includes / indexOf / lastIndexOf / normalize / concat / split / isWellFormed / trim / trimStart / trimEnd / toLocaleLowerCase / toLocaleUpperCase / toLowerCase / toString / toUpperCase / toWellFormed / valueOf  
see https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

### Sample
```
Markdown escaped title:
format = ${title.replaceAll(text0,'\$&')}
${text0} = [*_\\`#+\-.!{}[\]()]

Amazon.com shortened URL
format = ${url.replace(text0,"$1$2")}
${text0} = ^(https?:\/\/www\.amazon\.(?:com|co\.jp))(?:\/.*)?(\/dp\/\w+)[\/\?#]?.*$

Localize the days of the week
format = ${text0[day]}
${text0} = ["日","月","火","水","木","金","土"]

Localize the AM/PM
format = ${ampm=Math.div(H,12)}${text0[ampm]}
${text0} = ["午前","午後"]

Control character output
format = ${String.fromCodePoint(9)}

Branch processing for each site
format = ${text0[hostname]}
${text0} = {"www.google.com":"Google","github.com":"GitHub"}

Branch processing for each site
format = ${x=Math.eq(hostname,text0)}${Math.cond(x,"Google")}${Math.condn(x,"not Google")}
${text0} = www.google.com
```

### Remarks
+ If parsing fails, leave the syntax as is.
  + `${x}`->`${x}`
+ If an error occurs during execution, include the error.
  + `${x}`->`${x}[Error: ....]`
+ The syntax must not contain whitespace.
  + `${x.replace('abc', 'xyz')}`
  + `            error ^       `
+ You can access array element.
  + `${x[y]}`
+ You can access property values.
  + `${x.length}`
+ You can function can be executed.
  + `${x.toLowerCase()}`
  + `${x.replace(text0,'\$&')}`
+ You can assign values.
  + The value is not printed and can be reused in further processing.
  + `${x=y}${x}`
+ Numeric constants accept only integer values.
  + Please define it in a form that matches the following regular expression.
  + `/^[+\-]?\d+$/`
+ String constants do not have escape processing. 
  + Please define it in a form that matches the following regular expression.
  + `/^("[^"}]*"|'[^'}]*')$/`
+ You can access variables available in the format. 
  + Note that variables can be corrupted.
+ Supports four arithmetic operations.
  + `${x=Math.add(2,3)}` / `${x=Math.sub(2,3)}`
  + `${x=Math.mol(2,3)}` / `${x=Math.div(2,3)}` / `${x=Math.mod(2,3)}`
+ Supports conditional branching.
  + `${x=Math.eq(2,3)}` / `${x=Math.neq('xyz','xyz')}`
  + `${x=Math.lt(2,3)}` / `${x=Math.lte(2,3)}`
  + `${x=Math.gt(2,3)}` / `${x=Math.gte(2,3)}`
  + `${z=Math.and(x,y)}` / `${z=Math.or(x,y)}` / `${z=Math.not(x)}`
  + `${Math.cond(true,"ABC")}` / `${Math.condn(x,"ABC")}`
+ At this time, we disclaim all warranties including compatibility.
+ Please check the source code for details on this feature. (compiler.js)
+ For processes that are too complex, consider using external programs, user scripts, or bookmarklets.


## Others
+ Decode the URL
  + Interprets percent encoding.
+ Decode the punycode
  + Interpret the punycode.
+ Use Clipboard API (Firefox only)
  + dom.event.clipboardevents.enabled=false Countermeasure.
+ Copy format in text/html format
  + Copy not only text/plain but also text/html format.
  + When matching the regular expression /<.+>/
+ Newline character
  + Set `${enter}` explicitly.（Default: Windows:`CRLF` / Other:`LF`）
+ Separate multiple tabs
  + Separate multiple tabs with a specified string.
  + Some formatting format are available. (Example: `${enter}`, `${CR}`, `${LF}`)
+ Exclude pinned tabs
  + Exclude pinned tabs from the selected tabs.
+ Exclude hidden tabs (Firefox only)
  + Exclude hidden tabs from the selected tabs.
+ Edit the context menu title
  + Make the title of the context menu editable.
+ Set only format9 in specific context menu
  + Selection, Link, Image Set only format9 in context menus.
+ Use English
  + The options screen is displayed in English.
+ Use Extended Edit Mode
+ Use Extended Mode
  + It opens up advanced features that are hidden in the standard mode.

