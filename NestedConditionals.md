# Nested Conditionals：
槽狀條件式。
```c#
if(a)
{
    if(b)
    {
        ...
    }
}
else
{
    if(c)
    {
        if(d) { ... }
    }
}
```
----
## 問題：
- 不易理解與閱讀。
- 不易修改。
- 複用性差。
- 難以測試，可測試性差。
----
## 解決方法：
- **Ternary Operator 三元運算子**：
```c#
// 修改前
if (amount >= 500)
    discount = 0.8d;
else
    discount = 0.9d;
// 修改後
discount = (amount >= 500) ? 0.8d : 0.9d;
```  
> 註：三元運算子只適用簡單條件，不要過度使用`var a = b ? c : d ? e : f;`。
- **Simplify true/false**：
```c#
// 修改前
if(Customer.TotalOrders > 50)
    isGoldCostomer = true;
else
    isGoldCostomer = false;
// 修改後
isGoldCostomer = (Customer.TotalOrders > 50);
```
- **Combine or Early Exit（Guard Clauses）**：  
  1. Combine 其精神是『遇到多個判斷式其執行結果一樣，將其整合成同一個』。  
  2. Early Exit 稱為「Guard Clauses(衛術句、衛語句)」，其精神是『將少見情況條列出來，執行某些工作，然後退出離開』。  
```c#
// 修改前
if (a)
{
    if (b)
    {
        statement
    }
}
// 修改後 - COMBINE
if (a && b)
{
    statement
}
// 修改後 - EARLY EXIT（GUARD CLAUSES）
if (!a)
    return;
if (!b)
    return;
statement
// 修改後 - COMBINE + EARLY EXIT（GUARD CLAUSES）
if (!a || !b)
    return
statement
```
- **Swap Orders 交換順序**：
```c#
// 修改前
if (a)
{
    if(b)
    {
        isCheck = true;
    }
}
if (c)
{
    if(b)
    {
        isCheck = true;
    }
}
// 修改後 - Swap Orders
if (b)
{
    if (a) { isCheck = true; }
    if (c) { isCheck = true; }
}
// 修改後 - Add Combine
if (b)
{
    if (a || c)
    {
        isCheck = true;
    }
}
// 修改後 - Add Combine Again
if (b && (a || c))
{
    isCheck = true;
}
// 修改後 - Simplify true/false
isCheck = (b && (a || c));
```
- **Decompose Conditional 分解條件式**：  
將 if、then、else 三個段落中的程式分別提煉出獨立函式，函式給予有意義能代表該段落程式碼之命名。  
```c#
// 修改前
if ((age > 65 && gender == "M") || (age > 60 && gender == "F")) { ...; }
// 修改後
if (IsRetired) { ...; }
```
- **Null Object**：  
透過 Null Object 去除 null value 檢驗。  
- **查表法**：  
透過 `Dictionary<TKey, TValue>`，將條件與執行程式放到字典內，要使用時查表找出對應執行程式即可。  
查表的好處是，效能快，為O(1)。
```c#
// 修改前
internal decimal GetPrice(IEnumerable<Book> books)
{
    var qty = books.Count();
    if (qty = 2)
    {
        discount = 0.9m;
    }
    else if (qty = 3)
    {
        discount = 0.8m;
    }
    return bookPrice * discount;
}
// 修改後
private readonly Dictionary<int, decimal> _discount = new Dictionary<int, decimal>()
{
    {2, 0.9m },
    {3, 0.8m }
};
internal decimal GetPrice(IEnumerable<Book> books)
{
    var qty = books.Count();
    return bookPrice * _discount[qty];
}
```  
  
以上都只是基本但常使用的技巧，以上技巧能解決大部分難題，簡化條件式。  
切記，保持程式碼乾淨，易於別人理解，不要寫太過複雜，譬如`if (a && (b || c) && !d || e && !(f && !g || h))`。  
另外，有時候是想太複雜，誤解或腦補需求導致寫出來的條件式過於複雜，釐清需求也是簡化程式碼的好方法。  

----
## 範例程式碼：  
https://gist.github.com/jame2408/495cc890831d43e5c755fed99f95ac10  
註：詳細操作過程請參考 Commits 中 NestedConditionals 開頭之紀錄。
