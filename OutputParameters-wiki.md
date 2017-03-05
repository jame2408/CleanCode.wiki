# OutputParameters：

## 程式中有時候會看到以下程式碼：
``` C#
int pageIndex = 1;
int count = 0;
bool more = false;
var result = GetCustomers(pageIndex, out count, out more);
```  
此種寫法會有：  
1. 不易重複使用。  
2. 不易閱讀。  
3. 過度使用容易違反「單一職責」。  

***

## 解決方案：  
1. 從方法中返回一個物件。  
2. 使用Tuples。  
> 註：請使用 C#7.0 自訂變數名稱，否則一堆 `ItemN` 也不易閱讀。  

***  

## 範例程式碼 - 使用回傳一個物件：  
https://gist.github.com/jame2408/8446ed816c583f851710085191e84c48  
註：詳細操作過程請參考 Commits 中 OutputParameters 開頭之紀錄。