# OutputParameters：

## 程式中有時候會看到以下程式碼
``` C#
int pageIndex = 1;
int count = 0;
bool more = false;
var result = GetCustomers(pageIndex, out count, out more);
```

## 解決方案：  
**從方法中返回一個物件**。
