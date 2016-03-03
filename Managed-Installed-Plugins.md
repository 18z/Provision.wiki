首先：列出所有已安裝的 Plugins
```
:PluginList
```

方法一： 直接在 vimrc 中將欲移除的 plugin 註解起來。


方法二：先移除設定檔中的 Plugin 設定，再使用`:PluginClean`，進行移除。