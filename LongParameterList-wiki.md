# LongParameterList：  
過長參數列  

***

## 問題：
* 不易閱讀與理解。  
``` c#
SendMail("Title", 1, null, true, DateTime.Now);
```  
* 難以重複使用。  
* 難以調整參數。  

***

## 解決方法：
* Introduce Parameter Object - 引入參數物件：運用於常同時出現的參數。  
``` c#
//修改前：
GetReservations(DateFrom, DateTo);
//修改後：
GetReservations(DateRange);
```  
* Replace Parameter with Method - 以函式取代參數：移除參數改呼叫函式。  

建議：應不超過三個參數（Less than 3 parameters）  

***

## 範例程式碼：  
https://gist.github.com/jame2408/2193d4ddd8f1f5dcb362e00cd5121d02
（範例使用 Introduce Parameter Object 解決參數過長問題）
註：詳細操作過程請參考 Commits 中 LongParameterList 開頭之紀錄。  