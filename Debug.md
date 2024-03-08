このページは、まだ草案の段階です。

### 起動
+ スタートアップキャッシュ削除時を考慮する必要があります。
  + https://github.com/k08045kk/CopyTabTitleUrl/issues/67
  + Firefox: 起動前に `xxx.default/startupCache` を削除する。


### コンテキストメニュー
+ タブコンテキストメニュー
  + アクティブタグ以外のタブコンテキストメニューを表示できます。
    + 対象がタブ or 選択タブの場合、次の動作を正とします。 window or all の場合は、特別な処理はありません。
    + その場合、コンテキストメニューを表示したタブを対象とします。アクティブタグを対象とはしません。
    + タブを複数選択していた場合、選択タブのタブコンテキストメニューならば、選択タブを対象とします。
    + タブを複数選択していた場合、選択タブ以外のタブコンテキストメニューならば、コンテキストメニューを表示したタブを対象とします。
  + [Enable content script for active tab] あり時
    + タブコンテキストメニューでアクティブ以外のタブを選択してもコンテンツスクリプトは動作します。
      + タブメニュー表示タブをアクティブタグとして扱います。複数選択タブの場合は、この限りではありません。


### 複数選択タブ
+ ブラウザのタブバーで Ctrl or Shift を押しながらクリックすることで複数のタブを選択した状態にすることができます（ブラウザ標準機能）
+ 複数選択タブ状態でショートカットキーを使用すると複数選択タブを対象にコピーできます。
  + [Use context menu target] あり時は tab or separator 限定


### フォーマット
+ 一部のフォーマットは、下位互換性のため、大文字小文字混合に対応する。
  + どこかの段階で、廃止する。


### コンテンツスクリプト
+ `<iframe loading="lazy">` を考慮する。


### Firefox
+ `dom.event.clipboardevents.enabled=false` で `document.execCommand('copy')` が動作しない
  + https://github.com/k08045kk/CopyTabTitleUrl/issues/61
+ `browser.tabs.remote.autostart=false`
  + https://github.com/k08045kk/CopyTabTitleUrl/issues/6

### モバイル
+ Android Firefox
+ Kiwi Browser
+ <del> Yandex Browser </del>


### 翻訳
+ 英語を標準言語として利用する。
  + キーワード（all, window, tab, etc..）は、翻訳しない。
  + 非標準機能は、翻訳しない。
+ 可能な限り、文章を少なくする。
  + indent, fieldset, disable, hidden, 絵文字で可能な限り意図を伝える。
+ 表示画面上での改行をなくす。
+ 正確な表現（説明）は、 wiki に任せる。
  + wiki のユーザー側での機械翻訳に委ねる。
  + wiki 翻訳の正確性は、ユーザー側に委ねる。
+ 拡張機能翻訳の正確性は、開発者側で担保する必要がある。
  + 翻訳については、要検討。

### ストア
+ Microsoft Store
  + どうする？
+ Apple Store
  + 金額的にほぼ無理（無料アプリでも年間で登録料がかかるため）
  + 要開発感環境整備
