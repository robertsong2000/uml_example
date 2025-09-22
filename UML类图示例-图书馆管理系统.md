# UML类图示例：图书馆管理系统

## 概述

本示例展示了一个完整的图书馆管理系统的UML类图，包含了系统中主要的业务实体及其关系。

## 类图结构

```
┌─────────────────────┐
│    LibraryBook     │
├─────────────────────┤
│ - bookId: String    │
│ - title: String     │
│ - author: String    │
│ - isbn: String      │
│ - status: BookStatus│
├─────────────────────┤
│ + borrow()          │
│ + returnBook()      │
│ + reserve()         │
│ + getDetails()      │
└─────────────────────┘
         ▲
         │
         │ inherits
         │
┌─────────────────────┐
│   ReferenceBook    │
├─────────────────────┤
│ - category: String  │
│ - edition: int      │
├─────────────────────┤
│ + lookup()          │
│ + cite()            │
└─────────────────────┘

┌─────────────────────┐        ┌─────────────────────┐
│      Member        │        │    LibraryCard     │
├─────────────────────┤        ├─────────────────────┤
│ - memberId: String  │1     1│ - cardId: String    │
│ - name: String      ├────────┤ - issueDate: Date  │
│ - email: String     │        │ - expiryDate: Date │
│ - phone: String     │        ├─────────────────────┤
├─────────────────────┤        │ + validate()       │
│ + register()        │        │ + renew()          │
│ + updateInfo()     │        │ + cancel()         │
│ + borrowBook()      │        └─────────────────────┘
│ + returnBook()      │
└─────────────────────┘
         │
         │
         │ 1..*  borrows
         │
┌─────────────────────┐
│    BorrowRecord     │
├─────────────────────┤
│ - recordId: String  │
│ - borrowDate: Date  │
│ - dueDate: Date     │
│ - returnDate: Date  │
├─────────────────────┤
│ + calculateFine()   │
│ + extendDueDate()   │
│ + markReturned()    │
└─────────────────────┘

┌─────────────────────┐
│   BookStatus        │
├─────────────────────┤
│ AVAILABLE           │
│ BORROWED            │
│ RESERVED            │
│ MAINTENANCE         │
└─────────────────────┘

┌─────────────────────┐
│    Librarian        │
├─────────────────────┤
│ - employeeId: String│
│ - position: String  │
├─────────────────────┤
│ + addBook()         │
│ + removeBook()      │
│ + processReturn()   │
│ + manageInventory() │
└─────────────────────┘
```

## 类说明

### 1. LibraryBook（图书）- 基类
**属性：**
- `bookId`: String - 图书唯一标识
- `title`: String - 图书标题
- `author`: String - 作者
- `isbn`: String - 国际标准书号
- `status`: BookStatus - 图书状态

**方法：**
- `borrow()`: 借阅图书
- `returnBook()`: 归还图书
- `reserve()`: 预约图书
- `getDetails()`: 获取图书详细信息

### 2. ReferenceBook（参考书）- 子类
**特殊属性：**
- `category`: String - 分类（如科技、文学等）
- `edition`: int - 版本号

**特殊方法：**
- `lookup()`: 查找引用
- `cite()`: 引用格式化

### 3. Member（会员）
**属性：**
- `memberId`: String - 会员ID
- `name`: String - 姓名
- `email`: String - 邮箱
- `phone`: String - 电话

**方法：**
- `register()`: 注册会员
- `updateInfo()`: 更新个人信息
- `borrowBook()`: 借阅图书
- `returnBook()`: 归还图书

### 4. LibraryCard（借书卡）
**属性：**
- `cardId`: String - 借书卡ID
- `issueDate`: Date - 发卡日期
- `expiryDate`: Date - 有效期

**方法：**
- `validate()`: 验证有效性
- `renew()`: 续期
- `cancel()`: 注销

### 5. BorrowRecord（借阅记录）
**属性：**
- `recordId`: String - 记录ID
- `borrowDate`: Date - 借阅日期
- `dueDate`: Date - 应还日期
- `returnDate`: Date - 实际归还日期

**方法：**
- `calculateFine()`: 计算罚金
- `extendDueDate()`: 续借
- `markReturned()`: 标记已归还

### 6. BookStatus（书籍状态）- 枚举
**状态值：**
- `AVAILABLE`: 可借阅
- `BORROWED`: 已借出
- `RESERVED`: 已预约
- `MAINTENANCE`: 维护中

### 7. Librarian（图书管理员）
**属性：**
- `employeeId`: String - 员工ID
- `position`: String - 职位

**方法：**
- `addBook()`: 添加图书
- `removeBook()`: 移除图书
- `processReturn()`: 处理归还
- `manageInventory()`: 管理库存

## 关系说明

### 1. 继承关系（Inheritance）
- `ReferenceBook` → `LibraryBook`
- 表示参考书是图书的一种特殊类型

### 2. 关联关系（Association）
- `Member` — `LibraryCard` (1:1)
  - 每个会员拥有一张借书卡
  - 每张借书卡对应一个会员

### 3. 一对多关系（One-to-Many）
- `Member` → `BorrowRecord` (1:*)
  - 一个会员可以有多条借阅记录
  - 每条借阅记录属于一个会员

## 设计要点

### 1. 封装性
- 所有属性都是私有的（-）
- 所有方法都是公有的（+）
- 通过方法访问和修改属性

### 2. 可扩展性
- 使用继承实现代码复用
- 通过关联关系建立灵活的对象连接
- 枚举类型便于状态管理

### 3. 业务逻辑完整性
- 涵盖了图书馆的核心业务：借书、还书、预约
- 包含了完整的用户管理功能
- 支持图书的库存管理

## 可能的扩展

### 1. 添加接口
```
┌─────────────────────┐
│   Borrowable       │
├─────────────────────┤
│ + borrow()          │
│ + returnItem()      │
│ + getDueDate()      │
└─────────────────────┘
```

### 2. 添加抽象类
```
┌─────────────────────┐
│   Publication      │
├─────────────────────┤
│ - title: String     │
│ - publisher: String │
│ - publishDate: Date │
├─────────────────────┤
│ + getInfo()         │
│ + search()          │
└─────────────────────┘
```

### 3. 添加更多关联类
- `Reservation`（预约记录）
- `Fine`（罚金记录）
- `Category`（图书分类）

## 总结

这个类图示例展示了一个完整的图书馆管理系统的静态结构，包含了主要的业务实体、它们的属性和方法，以及相互之间的关系。通过这个类图，开发人员可以：

1. 理解系统的业务实体和数据结构
2. 设计数据库表结构
3. 指导面向对象的代码实现
4. 识别系统的功能需求
5. 建立清晰的系统架构

这个示例可以作为设计和实现图书馆管理系统的基础模型。