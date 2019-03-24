为统一各页面间的数据，现对数据做如下规约：

### 书籍

```
[{ 
   publisher: string,  // 发布者的openid  
   bookID: string,  
   bookName: string,  
   state: string,  // 'borrowable'|'booked'|'onLoan'为此三者其一  
   borrower: string,  // 借阅者的openid  
   phone: string,  // 发布者的联系方式  
}]
```
