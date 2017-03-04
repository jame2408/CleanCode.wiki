# OutputParameters：

## 程式中有時候會看到以下程式碼：
``` C#
int pageIndex = 1;
int count = 0;
bool more = false;
var result = GetCustomers(pageIndex, out count, out more);
```
***
## 解決方案：  
**從方法中返回一個物件**。
***
## 範例程式碼：  
https://gist.github.com/jame2408/8446ed816c583f851710085191e84c48  
註：詳細操作過程請參考 Commits 中 OutputParameters 開頭之紀錄。