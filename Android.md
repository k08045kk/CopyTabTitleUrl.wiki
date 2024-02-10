## Android Firefox

### Introduction
WebExtensions have been reimplemented starting with Android Firefox 121. Along with this, this extension will also be compatible.


### Difference
+ Context Menu
  + All do not work
+ Keyboard Shortcut
  + All do not work
+ Browser Action
  + [Use context menu title]
    + It works if you use it from [Use Extended Edit Mode].
  + [Show format tooltip]
+ Other
  + [Exclude pinned tabs]
  + [Exclude hidden tabs]
  + [Edit the context menu title]
  + [Set only format9 in specific context menu]

※ You can change the options that do not work by enabling [Use Extended Edit Mode].  
　 It may work effectively in environments not intended by the developer.  



### Known issues
+ Can't get the intended tab with target window / all
  + You can't get tabs with `chrome.tabs.query({});`.
  + Waiting for Android Firefox fix
    + https://bugzilla.mozilla.org/show_bug.cgi?id=1856222
+ The screen flickers immediately after displaying the options page


### Remarks
+ Popup closes automatically
  + Auto-close not supported until v2.3.2
+ After setting no pop-up display, you can change to display pop-up without restarting.



## Kiwi Browser

### Known issues
+ Manifest V3
  + Return all tabs: `tabs.query()`
+ I can't return to the active tab after closing the popup. 
  + Move to the last tab in the window.
  + `window.close()`
  + Workaround: Eanable[Copy format], Disable[Show completion popup]
  + mv2 / mv3


### Question
+ Can Context Menu be used?
+ Can Keyboard Shortcuts be used?