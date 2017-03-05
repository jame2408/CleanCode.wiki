# Comments：  
註解不一定是壞味道，但不要將註解當作除臭劑。  

***  

## 問題：  
* **過多的註解**會讓程式難以閱讀。  
* 用註解解釋很糟糕的程式碼。  
``` C#
var d = 5; // work days
```  
* 將不用的程式碼註解。  
``` C#
// public void SendMail()
// {
// }
```  
* 侮辱閱讀者的智商。  
``` C#
// If the number of overdue days is less then 5, notify the customer.  
// Otherwise, issue a fine.
if (overdueDays < 5)
{
    notifyCustomer();
}
else
{
    issueFine();
}
```  

> 不是所有 Comments 都是不好的，針對第三方 API 所寫的註解或 TODO 註解都是好的註解。  

***  

## 解決方法：  
1. 用程式碼當作註解（The ultimate comment for the code is the code itself.）。  
2. 依據怪氣味重構程式碼，整理後會發現多餘的註解，將其移除（Don't write comments, rewrite your code!）。  
2.1. 重新命名。  
2.2. 提取方法。  

> 當覺得要寫註解時，先嘗試重構，試的讓所有註解都變成多餘的。  

***  

## 範例程式碼：  
https://gist.github.com/jame2408/b6abfc7538f5d03f0e313b121f8a7a14  
註：詳細操作過程請參考 Commits 中 Comments 開頭之紀錄。