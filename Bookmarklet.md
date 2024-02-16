## Sample

#### Code
```js
(function() {
  window.addEventListener('copy', function(event) {
    event.preventDefault();
    event.stopImmediatePropagation();
    
    const text = '['+document.title+']('+document.URL+')'
    event.clipboardData.setData('text/plain', text);
  }, {capture:true, once:true});
  document.execCommand('copy');
})();
```

#### Bookmarklet
```js
javascript:(function(){window.addEventListener('copy',function(a){a.preventDefault();a.stopImmediatePropagation();a.clipboardData.setData('text/plain','['+document.title+']('+document.URL+')')},{capture:!0,once:!0});document.execCommand('copy')})();
```


#### Bookmarklet Link
<a href="javascript:(function(){window.addEventListener('copy',function(){event.preventDefault();event.stopImmediatePropagation();event.clipboardData.setData('text/plain','['+document.title+']('+document.URL+')')},{capture:!0,once:!0});document.execCommand('copy')})();">Copy in Markdown format</a>