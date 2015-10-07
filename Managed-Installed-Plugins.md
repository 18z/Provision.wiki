首先：列出所有已安裝的 Plugins
```
:PluginList
```

方法一：在欲移除之 Plugins 上面按大寫 D

註：此時該 Plugin 就被移除了，但 vimrc 上還是有該設定。可用 `:PluginInstall` 重新安裝。


方法二：先移除設定檔中的 Plugin 設定，再使用`:PluginClean`，進行移除。