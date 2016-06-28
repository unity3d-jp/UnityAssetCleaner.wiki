#UnityAssetCleaner
![https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/title.png](https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/title.png)

UnityAssetCleaner 可以幫你移除專案沒用到的資源(Assets), 腳本(script)和著色器(shader).

##how to use 如何使用

1.  從編輯器點選 menu/window/delete unused assets/unused  
![https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/unusedbyeditor.png](https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/unusedbyeditor.png)
2.  畫面會列出專案沒用到的資源清單.  
在此你可以把不想刪除的資源取消打勾.
![https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/lists.png](https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/lists.png)
3.  選擇 "Exclude from project" 開始執行，系統會把沒用到的資源打包成一個unitypackage.
![https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/export.png](https://raw.github.com/wiki/tsubaki/UnityAssetCleaner/export.png)

假如你只想要移除resource, 妳可以點選 menu/window/delete unused assets/resource only.

##Note 註釋

剔除資源會依據BuildSettings和Resources的關聯性來執行.

##tips 小技巧

偶而你可以用 “menu/window/delete unused assets/cache clear”.
有時會發生無法正常剔除的時候就執行這個指令. 
