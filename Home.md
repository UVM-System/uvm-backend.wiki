## 1. 数据库

### 1.1 数据库准备

#### 1.1.1 创建数据库

```sql
CREATE DATABASE uvm;
```

#### 1.1.2 创建数据库表

* 商家表（`business`）

```sql
USE uvm;
CREATE TABLE business (
	id BIGINT NOT NULL COMMENT "商家id" AUTO_INCREMENT,
	`name` VARCHAR(50) NOT NULL COMMENT "商家名称",
	`info` TEXT NULL COMMENT "商家信息",
	`register_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
	PRIMARY KEY (id)
);
```

* 用户表 (`user`)

```sql
USE uvm;
CREATE TABLE `user` (
	`id` BIGINT NOT NULL COMMENT "用户id" AUTO_INCREMENT,
	`name` VARCHAR(50) NOT NULL COMMENT "昵称",
	`deal_times` INT NOT NULL DEFAULT 0 COMMENT "交易次数",
	`business_id` BIGINT NOT NULL COMMENT "所属商家id",
	`last_deal_time` DATETIME ON UPDATE CURRENT_TIMESTAMP COMMENT '最后交易时间',
	PRIMARY KEY (id)
);
```

* 售货柜 (`machine`)

```sql
USE uvm;
CREATE TABLE `machine` (
	`id` BIGINT NOT NULL COMMENT "售货机id" AUTO_INCREMENT,
	`business_id` BIGINT NOT NULL COMMENT "所属商家id",
	`location` VARCHAR(100) NOT NULL COMMENT "地理位置",
	`product_categories` VARCHAR(2000) NOT NULL COMMENT "商品种类",
	`model_id` BIGINT NOT NULL COMMENT "识别模型id",
	PRIMARY KEY (id)
);
```

* 模型 (`model`)

```sql
USE uvm;
CREATE TABLE `model` (
	`id` BIGINT NOT NULL COMMENT "模型id" AUTO_INCREMENT,
	`name` VARCHAR(100) NOT NULL COMMENT "模型名称",
	`url` VARCHAR(150) NOT NULL COMMENT "模型路径",
	`product_categories` VARCHAR(2000) NOT NULL COMMENT "识别的商品种类",
	`update_time` DATETIME ON UPDATE CURRENT_TIMESTAMP COMMENT "更新时间",
	PRIMARY KEY (id)
);
```

* 商品 (`product`)

```sql
USE uvm;
CREATE TABLE `product` (
	`id` BIGINT NOT NULL COMMENT "商品id" AUTO_INCREMENT,
    `business_id` BIGINT NOT NULL COMMENT "所属商家id",
	`name` VARCHAR(100) NOT NULL COMMENT "商品名称",
	`info` VARCHAR(150) NOT NULL COMMENT "商品信息",
	`number` INT NOT NULL COMMENT "商品数量",
	`update_time` DATETIME ON UPDATE CURRENT_TIMESTAMP COMMENT "最后更新时间",
	PRIMARY KEY (id)
);
```

* 订单 (`order`)

```sql
USE uvm;
CREATE TABLE `order` (
	`id` BIGINT NOT NULL COMMENT "订单id" AUTO_INCREMENT,
	`user_id` BIGINT NOT NULL COMMENT "用户id",
	`business_id` BIGINT NOT NULL COMMENT "商家id",
	`machine_id` BIGINT NOT NULL COMMENT "售货机id",
	`order_number` VARCHAR(50) NOT NULL COMMENT "交易单号",
	`status` VARCHAR(10) NOT NULL COMMENT "交易状态",
	`product_and_number` VARCHAR(1000) NOT NULL COMMENT "交易的商品及其数量",
	`price` INT NOT NULL DEFAULT 0 COMMENT "金额",
	`created_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT "下单时间",
	PRIMARY KEY (id)
);
```

## 2. 后端接口

- 请求成功的响应：

```json
{
	"message": "success",
	"data": data
}
```

- 请求失败的响应：

```json
{	"message": error}
```

### 2.1 用户端(`/user`)

#### 2.1.1 登录

##### 2.1.1.1 用户登录授权(`/wxLogin`)

POST

- 参数：

```json
{
    "code": string,
    "avatarUrl": string, 
    "nickName": string  
}
```

- 返回值：

```json
{
    "message": "success",
    "data": {
        "message": "登录成功",
        "id": uint
    }
}
```

##### 2.1.1.2 获取用户基本信息(`/getUserInfo`)

GET

- 参数：

```json
{
	"userId": uint
}
```

- 返回值：

```json
{
    "message": "success",
    "data": {
        "code": 1,
        "message": "读取用户基本信息成功",
        "avatarUrl": string,
		"nickName": string,
	 }
}
```

#### 2.1.2 扫码

#### 2.1.3 购物车

#### 2.1.4 支付

#### 2.1.5  查询

#### 2.1.6 订单(`/order`)

##### 2.1.6.1 提交订单(`/add`)

POST

application/json

- 参数

```json
{
    "UserId": uint,
    "BusinessId": uint,
    "MachineId": uint,
    "Status": bool,
    "OrderNumber": string,
    "ProductAndNumber": string(productId|number|price|name),
    "TotalPrice": float64
}
```

- 返回值

```json
{
    "code": 1,
    "data": {
        "id": uint,
        "message": "订单添加成功"
    },
    "message": "success"
}
```

##### 2.1.6.2 获取用户订单(`/orderList`)

GET

- 参数

```
{
	"UserId": uint
}
```

- 返回值

```json
{
    "code": 1,
    "data": {
        "orders": [{
            "id": uint,
            "user_id": uint, 
            "business_id": uint, 
            "machine_id": uint,
            "order_number": string,
            "status": bool,
            "order_content": string(productId|number|price|name),
            "price": float64,
            "created_time": time.Time
        }],
        "message": "获取用户订单列表成功"
    },
    "message": "success"
}
```



#### 2.1.7 售货柜信息(`/machine`)

##### 2.1.7.1 获取售货柜商品列表(`/goodsList`)

GET

- 参数

```
{
"MachineId": uint
}
```

- 返回值

```json
{
"message":"success",
"data": {
    "goods_list": [{
        "product_id": uint,
        "name": string,
        "info": string,
        "number": int, 
        "price": float64,
        "image_url": string
     }]
}
}
```

### 2.2 商家端(`/business`)

#### 2.2.1 商家

##### 2.2.1.1 增加商家(`/add`)

POST

- 参数: 

```json
{    "name": string,    "info": string}
```

- 返回值

```json
{    
    "message": "success",
    "data": {
        "code": 1,
        "message": "增加成功",
        "id": uint
    }
}
```

##### 2.2.1.2 删除商家(`/delete`)

POST

- 参数

```json
{
	"ID": uint
}
```

- 返回值

```json
{
	"message": "success",
	"data": {
		"message": "删除成功"
	}
}
```

##### 2.2.1.3 更新商家(`/update`)

POST

- 参数

```json
{
    "ID": uint, 
    "Name": string, 
    "Info": string
}
```

- 返回值

```json
{
"message": "success",
    "data": {
        "message": "更新成功", 
        "id": uint, 
        "name": string, 
        "info": string, 
        "register time": time.Time()
    }
}
```

#### 2.2.2 商品管理(`/product`)

##### 2.2.2.1 增加商品(`/add`)

POST 

multipart / form-data

- 参数

```json
{
	"BusinessId": uint,
    "Name": string,
    "EnglishName": string,
    "Info": string,
    "Price": float64, 
    "upload": []byte,
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "商品增加成功",
        "id": uint,
    }
}
```

##### 2.2.2.2 根据商家id查询商品列表(`/productList`)

GET

- 参数

```json
{
    "BusinessId": uint,
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "读取商品列表成功",
        "product_list": [{
            "id": uint,
            "business_id": uint,
            "name": string,
            "english_name": string,
            "image_url": string,
            "info": string, 
            "number": int, 
            "price": float64,
            "update_time": time.Time()          
        }]
    }
}
```

##### 2.2.2.3 更新商品(`/update`)

POST

- 参数

```json
{
	"id": uint, 
	"BusinessId": uint,
    "Name": string,
    "EnglishName": string,
    "Info": string,
    "Price": float64, 
    "upload": []byte,
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "商品更新成功",
        "id": uint,
    }
}
```

##### 2.2.3.4 根据商品英文名称查询商品(`/getInfoByEN`)

GET

- 参数

```json
{
    EnglishName: string
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "根据英文名查找商品成功",
        "product":{
            "id": uint,
            "business_id": uint,
            "name": string,
			"english_name": string,
            "image_url": string,
            "info": string, 
            "number": int, 
            "price": float64,
            "update_time": time.Time()             
        }
    }
}
```

#### 2.2.3 订单管理(`/order`)

##### 2.2.3.1 获取某日期某状态的订单(`/orderList`)

GET

- 参数

```json
{
    "BusinessId": uint,
    "Date": string
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "获取指定日期及状态的商家订单列表成功",
        "orders": [{
            "id": uint,
            "user_id": uint, 
            "business_id": uint,
            "machine_id": uint,
            "order_number": string,
            "status": bool, 
            "order_content": json string,
            "price": float64,
            "number": int,
            "created_time": time.Time
        }],
    }
}
```

##### 2.2.3.2 订单详情(`/detail`)

GET

- 参数

```json
{
    "OrderNumber": string
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "获取订单成功",
        "order": {
            "id": uint,
            "user_id": uint, 
            "business_id": uint,
            "machine_id": uint,
            "order_number": string,
            "status": bool, 
            "order_content": json string,
            "price": float64,
            "number": int,
            "created_time": time.Time            
        }
    }
}
```

#### 2.2.4 售货柜管理(`/machine`)

##### 2.2.4.1 添加售货柜(`/add`)

POST

- 参数

```json
{
    "BusinessId": uint, 
    "Location": string, 
    "ModelId": uint

}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "售货柜添加成功",
        "id": uint,
    }
}
```

##### 2.2.4.2 获取商家售货柜列表(`\machineList`)

GET

- 参数

```json
{
    "BusinessId": uint
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "售货柜列表查询成功",
        "machines": [{
            "id": uint,
            "business_id": uint,
            "location": string,
            "model_id": uint,
            "deployed_time": time.Time
        }]
    }
}
```

##### 2.2.4.3 获取某售货柜商品列表(`\goodsList`)

GET

- 参数

```json
{
"MachineId": uint
}
```

- 返回值

```json
{
"message":"success",
"data": {
    "goods_list": [{
        "product_id": uint,
        "name": string,
        "info": string,
        "number": int, 
        "price": float64,
        "image_url": string
     }]
}
}
```

##### 2.2.4.4 获取某售货柜月销售信息(`\orderStatistics`)

GET 

- 参数

```json
{
    "MachineId": uint
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "获取订单统计数据成功",
        "order_statistics": [{
        	"start_time": string,
        	"order_count": int,
        	"goods_count": int,
            "income": flaot64
    	}]
    }
}
```

##### 2.2.4.5 获取某售货柜销售月TOP10排行榜信息(`\monthlyRanking`)

GET

- 参数

```json
{
    "MachineId": uint,
    "Date": string
}
```

- 返回值

```json
{
    "message": "success",
    "data": {
        "message": "获取月份排行榜成功",
        "rankings": [{
            "name": string,
            "english_name": string,
            "sale": float64
        }]
    }
}
```

### 2.3 服务提供商

#### 2.3.1 模型

#### 2.3.2 统计信息

### 2.4 下载商品图片(`product/image/download`)

GET

- 参数

```json
{
    "url": string
}
```

- 返回值

```
[]byte
```

