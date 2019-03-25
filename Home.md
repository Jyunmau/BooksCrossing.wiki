为统一各页面间的数据，现对数据库数据做如下规约：

### 书籍

· bookList  数据库集合

```
[{ 
   publisher: string,  // 发布者的openid  
   phone: number,  // 发布者的联系方式 
   bookID: string,  // 系统分配的ID
   bookName: string,  // 书名  
   imgURL: string,  // 书的图片在云端的存储位置  
   state: string,  // 'borrowable'|'booked'|'onLoan'为此三者其一  
   borrower: string,  // 借阅者的openid，如果不在onLoan状态为空串  
}]
```

### 用户信息

· userList  数据库集合

```
[{
   userName: string,
   openid: string,
   phone: number,
}]
```