<!-- TOC -->

- [一. 前端](#%E4%B8%80-%E5%89%8D%E7%AB%AF)
  - [1.1 Css/Scss](#11-CssScss)
  - [1.2 Java Script](#12-Java-Script)
  - [1.3 Vue.js/Nuxt.js](#13-VuejsNuxtjs)
    - [1.3.1 vue.js生命周期](#131-vuejs%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)
    - [1.3.2 nuxt.js 生命周期](#132-nuxtjs-%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)
    - [1.3.3 computed(计算属性)](#133-computed%E8%AE%A1%E7%AE%97%E5%B1%9E%E6%80%A7)
    - [1.3.4 v-show和v-if](#134-v-show%E5%92%8Cv-if)
    - [1.3.5 v-for](#135-v-for)
    - [1.3.6 this.$set/Vue.set 响应式属性](#136-thissetVueset-%E5%93%8D%E5%BA%94%E5%BC%8F%E5%B1%9E%E6%80%A7)
    - [1.3.7 自定义指令](#137-%E8%87%AA%E5%AE%9A%E4%B9%89%E6%8C%87%E4%BB%A4)
  - [1.4 ElementUI](#14-ElementUI)
- [二. 后端](#%E4%BA%8C-%E5%90%8E%E7%AB%AF)
  - [2.1 Spring Cloud](#21-Spring-Cloud)
    - [2.1.1 服务注册中心Eureka与服务的注册与发现](#211-%E6%9C%8D%E5%8A%A1%E6%B3%A8%E5%86%8C%E4%B8%AD%E5%BF%83Eureka%E4%B8%8E%E6%9C%8D%E5%8A%A1%E7%9A%84%E6%B3%A8%E5%86%8C%E4%B8%8E%E5%8F%91%E7%8E%B0)
    - [2.1.2 ApiGateWay](#212-ApiGateWay)
    - [2.1.3 FeignClient](#213-FeignClient)
    - [2.1.4 Swagger](#214-Swagger)
    - [2.1.5 ServerConfig](#215-ServerConfig)
  - [2.2 Spring Boot](#22-Spring-Boot)
  - [2.3 Mybatis](#23-Mybatis)
  - [2.4 MySql](#24-MySql)
    - [2.4.1 export database/table command](#241-export-databasetable-command)
    - [2.4.2 import database/table command](#242-import-databasetable-command)
    - [2.4.3 mysql压缩版本()启动步骤](#243-mysql%E5%8E%8B%E7%BC%A9%E7%89%88%E6%9C%AC%E5%90%AF%E5%8A%A8%E6%AD%A5%E9%AA%A4)
    - [2.4.5 存储过程](#245-%E5%AD%98%E5%82%A8%E8%BF%87%E7%A8%8B)
  - [2.5 Elasticsearch](#25-Elasticsearch)
  - [2.6 Redis(SpringBoot集成redis)](#26-RedisSpringBoot%E9%9B%86%E6%88%90redis)
  - [2.7 Maven](#27-Maven)
    - [2.7.1 install maven仓库找不到的jar包](#271-install-maven%E4%BB%93%E5%BA%93%E6%89%BE%E4%B8%8D%E5%88%B0%E7%9A%84jar%E5%8C%85)
  - [2.8 Git](#28-Git)
  - [2.9 设计模式与应用](#29-%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%BC%8F%E4%B8%8E%E5%BA%94%E7%94%A8)
    - [2.9.1 简单工厂模式](#291-%E7%AE%80%E5%8D%95%E5%B7%A5%E5%8E%82%E6%A8%A1%E5%BC%8F)
    - [2.9.1.1 简单工厂 + java多态性完成订单流水操作](#2911-%E7%AE%80%E5%8D%95%E5%B7%A5%E5%8E%82--java%E5%A4%9A%E6%80%81%E6%80%A7%E5%AE%8C%E6%88%90%E8%AE%A2%E5%8D%95%E6%B5%81%E6%B0%B4%E6%93%8D%E4%BD%9C)
    - [2.9.2 动态代理模式](#292-%E5%8A%A8%E6%80%81%E4%BB%A3%E7%90%86%E6%A8%A1%E5%BC%8F)
    - [2.9.3 适配器模式](#293-%E9%80%82%E9%85%8D%E5%99%A8%E6%A8%A1%E5%BC%8F)
    - [2.9.4 适配器模式 + 动态代理集成第三方类库, 完成日志记录操作](#294-%E9%80%82%E9%85%8D%E5%99%A8%E6%A8%A1%E5%BC%8F--%E5%8A%A8%E6%80%81%E4%BB%A3%E7%90%86%E9%9B%86%E6%88%90%E7%AC%AC%E4%B8%89%E6%96%B9%E7%B1%BB%E5%BA%93-%E5%AE%8C%E6%88%90%E6%97%A5%E5%BF%97%E8%AE%B0%E5%BD%95%E6%93%8D%E4%BD%9C)
- [三. DevOps](#%E4%B8%89-DevOps)
  - [3.1 Docker](#31-Docker)
    - [3.1.1 搭建远程本地仓库](#311-%E6%90%AD%E5%BB%BA%E8%BF%9C%E7%A8%8B%E6%9C%AC%E5%9C%B0%E4%BB%93%E5%BA%93)
    - [3.1.2 push镜像到本地仓库](#312-push%E9%95%9C%E5%83%8F%E5%88%B0%E6%9C%AC%E5%9C%B0%E4%BB%93%E5%BA%93)
    - [3.1.3 使用ssh远程执行命令运行容器](#313-%E4%BD%BF%E7%94%A8ssh%E8%BF%9C%E7%A8%8B%E6%89%A7%E8%A1%8C%E5%91%BD%E4%BB%A4%E8%BF%90%E8%A1%8C%E5%AE%B9%E5%99%A8)
  - [3.2 Jenkins](#32-Jenkins)
    - [3.2.1 自动化部署maven项目](#321-%E8%87%AA%E5%8A%A8%E5%8C%96%E9%83%A8%E7%BD%B2maven%E9%A1%B9%E7%9B%AE)
    - [3.2.2 多job部署, job间传值](#322-%E5%A4%9Ajob%E9%83%A8%E7%BD%B2-job%E9%97%B4%E4%BC%A0%E5%80%BC)
  - [3.3 Shell脚本](#33-Shell%E8%84%9A%E6%9C%AC)
    - [3.3.1 自定义shell脚本, 完成maven多项目自动拉取远程仓库代码操作](#331-%E8%87%AA%E5%AE%9A%E4%B9%89shell%E8%84%9A%E6%9C%AC-%E5%AE%8C%E6%88%90maven%E5%A4%9A%E9%A1%B9%E7%9B%AE%E8%87%AA%E5%8A%A8%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E4%BB%93%E5%BA%93%E4%BB%A3%E7%A0%81%E6%93%8D%E4%BD%9C)
  - [3.4 Nginx](#34-Nginx)
    - [3.4.1 配置反向代理](#341-%E9%85%8D%E7%BD%AE%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86)
    - [3.4.2 配置多个vue.js单页面项目](#342-%E9%85%8D%E7%BD%AE%E5%A4%9A%E4%B8%AAvuejs%E5%8D%95%E9%A1%B5%E9%9D%A2%E9%A1%B9%E7%9B%AE)
    - [3.4.3 docker化basic auth(可配)](#343-docker%E5%8C%96basic-auth%E5%8F%AF%E9%85%8D)
    - [3.4.4 配置Https证书, 自持https访问.](#344-%E9%85%8D%E7%BD%AEHttps%E8%AF%81%E4%B9%A6-%E8%87%AA%E6%8C%81https%E8%AE%BF%E9%97%AE)

<!-- /TOC -->

## 一. 前端
### 1.1 Css/Scss
### 1.2 Java Script
### 1.3 Vue.js/Nuxt.js
#### 1.3.1 vue.js生命周期
![vue生命周期](https://github.com/EugeneHuang9638/treadpit/blob/master/vue-life-time.png)
![myself](https://github.com/EugeneHuang9638/treadpit/blob/master/vue-life-myself.jpg)

#### 1.3.2 nuxt.js 生命周期
![nuxt.js生命周期](https://github.com/EugeneHuang9638/treadpit/blob/master/nuxt-life-time.png)
#### 1.3.3 computed(计算属性)
```javascript
/* 举个栗子: 当前vue对象中有一个属性叫imageUrl, 但是因为它只是一个url,在动静分离的项目中,  
如果要显示它必须还要在它前面添加oss host和ip, 所以此时可以使用计算属性对该属性进行处理, 计  
算属性的作用比监听器更好, 因为它自带内存机制. 若this.imageUrl值没有变, 则每次获取计算属性  
时都是从内存中获取
*/
computed: {
  realImageUrl: function() {
    return 'oss host : port ' + this.imageUrl
  }
}
```
* 在vue中computed的属性可以使用箭头函数, 第一个参数为vm(当前vue对象). eg:
```javascript
computed: {
  realImageUrl: vm => {
    return 'oss host : port ' + this.imageUrl
  }
}
```
* 在nuxt中, computed的属性请使用普通函数, 如上述第一种. 若使用箭头函数的方式, 会不定时(有时能将当前vue对象依赖注入到vm参数,
  有时却不能)的出现 ```imageUrl of undefined``` 的错误

#### 1.3.4 v-show和v-if
```css
1. 首先要了解css中display: none; 该属性是将dom元素给隐藏且不占用文档流,但元素依然在网  
   页源码中可见(F12).  
2. v-show指令的功能就是上述所说. 
3. v-if指令的功能是将整个dom处于 '渲染-销毁' 这样的生命周期中. 
4. 区别:  
   v-show: 不管初始值为false/true, 都会先渲染对应的dom元素。 对于需频繁控制dom元素的隐藏/显示的需求, 消耗性能较小.  
   v-if:  懒加载dom元素, 只有当value为true的时候才会对dom元素进行渲染, 若由true -> false, 则会对dom元素的所有  
          属性(绑定的事件, 响应式数据的绑定等)进行销毁. 当由false -> true, 则会重新绑定, 所以相比v-show而言,  
          性能消耗较大.
```

#### 1.3.5 v-for
*  先看以下示例(刚接触vue的学者渲染列表数据的经典写法)
```html
<div v-for="(item, index) of items" :key="index">
  <span>{{item.xxx}}</span>
</div>
```
    强烈建议不要使用上述的写法, 若你是做h5项目下拉式的分页功能倒无大碍. 若你是做web pc使用异步请求动态分页渲染列表  
    时, 它会让你见到```非常奇怪```的数据. 你会发现后面的几页数据(不刷新页面的前提下)始终会与前面一页的数据, 但重新  
    刷新页面时, 数据又正常了。 
    
    出现这样的case主要是因为vue为了减少性能消耗添加缓存的原因. 在vue中, 你可以为每一个dom元素绑定key属性, 改属性  
    是vue使用缓存的依据. 对于上面的例子, 当在web pc使用异步请求动态分页渲染列表的情景下, 若我们使用index作为当前  
    dom元素的key, 那么在渲染后面的页数时, 后面的index基本与上一页准备销毁的dom元素的key一致, vue为了尽可能高效  
    的渲染元素, 若发现销毁队列中的dom元素中与将要渲染的dom元素的key一致, 则会采用销毁掉列中的dom元素进行渲染.

    所以, 在web pc使用异步请求动态分页渲染列表的情景下, 我们应该使用唯一标识作为dom元素的key, 这个唯一标识可以是  
    数据结构中的唯一值或者手动引入第三方uuid类库, 将uuid与dom元素的key绑定.

#### 1.3.6 this.$set/Vue.set 响应式属性
* 众所周知, vue的响应式数据是绑定在data方法中. 举个栗子:
```js
<template>
  <h1>the man's name is: {{man.name}}</h1>
  <h2 v-if="man.age">the man's age is: {{man.age}}</h2>
  <button @click="modifyAge">modify age</button>
</template>

export default {
  data () {
    return {
      man: {
        name: 'eugene'
      }
    }
  },
  methods: {
    modifyAge () {
      this.man.age = 13
    }
  },
  mounted () {
    this.man.age = 12
  }
}

/*
1. 首先, 页面上不会显示 the man's age is 12。 因为age这个属性并不是响应式属性,
2. 其次, 就算点击 modify age button 页面也不会显示 the man's age is 13。 因
   为this.$set/Vue.set方法动态添加响应式属性的前提是对象中的key不存在(在该栗子下,
   虚拟dom树挂载到页面上时, mounted钩子方法就被调用了.), 否则该方法只做更新key对
   应的value操作
3. 要在页面中显示the man's age is 12, 需要两个前提
   A. man对象中无age属性
   B. 在A的前提下调用this.$set(this.main, 'age', 12) 或 Vue.set(this.main, 'a
      ge', 12)方法
*/
```

* 场景: 在当前的vue实例中有一个名为currentUser的对象, 该对象只有一个id的属性, 现需要
  给该对象添加一个name和age属性, 以至于在页面中能够支持响应式渲染。
```js
   方法1: 在初始化vue对象的时候给currentUser对象添加name和age属性 value均为空字符串
   方法2: 使用Vue.set(this.currentUser, 'name', value) or this.$set(this.currentUser, 'name', value)
   方法3: this.currentUser = Object.assign({},  this.currentUser, {
            name: 'Eugene',
            age: 23
          })
          //一定要将Object.assign创建一个新对象并重新赋值给this.currentUser对象, 而不要这样使用
          Object.assign(this.currentUser. {
            name: 'Eugene',
            age: 23
          })
          // 因为Object.assign是将结果作为返回值返回
```


#### 1.3.7 自定义指令
1. 注册全局自定义指令
2. 解析
![自定义指令解析](https://github.com/EugeneHuang9638/treadpit/blob/master/understand-directive.jpg)
### 1.4 ElementUI
## 二. 后端
### 2.1 Spring Cloud
#### 2.1.1 服务注册中心Eureka与服务的注册与发现
#### 2.1.2 ApiGateWay
#### 2.1.3 FeignClient
#### 2.1.4 Swagger
#### 2.1.5 ServerConfig
### 2.2 Spring Boot
### 2.3 Mybatis
### 2.4 MySql
#### 2.4.1 export database/table command
```mysql
mysqldump -h host -u username -p database > target file

eg: 导出指定服务器(127.0.0.1)的test数据库到本地 test_local.sql 文件
    mysqldump -h 127.0.0.1 -u root -p test > c:\test_local.sql

eg: 导出指定服务器(127.0.0.1)的test数据库的user表到本地 test_user.sql 文件
    mysqldump -h 127.0.0.1 -u root -p test user > c:\test_user.sql
```
#### 2.4.2 import database/table command
```mysql
mysql --default-character-set=utf8 -h host -u username -p database > source file

eg: 将c盘根目录下test数据库的sql文件test_local.sql 导入本地test_local数据库
    mysql --default-character-set=utf8 -u root -p test_local < c:\test_local.sql
    或者登录到mysql(登录时需指定与sql文件同编码格式)并指定db 使用source命令
eg: mysql --default-character-set=utf8 -u root -p test_local
    source c:\test_local.sql

eg: 将c盘根目录下的test_user.sql表导入本地test_local数据库user表
    mysql --default-character-set=utf8 -u root -p test_local user < c:\test_user.sql
    或者登录到mysql(登录时需指定与sql文件同编码格式)并指定db 使用source命令
eg: mysql --default-character-set=utf8 -u root -p test_local
    source c:\test_local.sql

ps: --default-character-set=xxx  编码格式具体根据导出的db时选择的编码一致
```
#### 2.4.3 mysql压缩版本()启动步骤
```
  A. 配置mysql bin目录的环境变量
  B. 执行mysqld --initialize-insecure --user=mysql  (若执行时报xxxx120.dll文件不存在, 则需下载vcredist_x64.exe并安装)
  C. 执行mysqld -install   -> 安装服务
  D. 执行net start mysql   -> 启动服务
  E. 默认用户名是root 无密码
```
#### 2.4.5 存储过程
* 语法:
```
DELIMITER $$
DROP PROCEDURE IF EXISTS testProc2$$
CREATE PROCEDURE testProc2()
BEGIN
  DECLARE username INT;
  DECLARE done INT DEFAULT 0; -- 定义一个done变量, 用来判断cursor是否继续循环
  DECLARE my_cur CURSOR FOR SELECT `name` FROM `info`;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = true; -- 如果游标FETCH NEXT无数据了的话, 那么就会设置done为true
  OPEN my_cur;
    FETCH my_cur INTO username;
    WHILE(NOT done) DO
      INSERT INTO user_info(username) VALUES(username);
      FETCH my_cur INTO username;
    END WHILE;
  CLOSE my_cur;
END;
$$
DELIMITER ;
```
注意: 
1. 存储过程内定义的变量尽量不与需要操作的表的字段一致, 否则会将表中的字段的值填充到变量中.
2. 一般使用存储过程的场景为:
     * 需要频繁操作同一个sql语句. eg: 在权限表中, 每添加一个权限就需要将该权限与超级管理员关联起来. 此时可以创建一个将权限关联至超级管理员的存储过程
     * 当更新表字段需要同一个表中的字段作为条件时(mysql会报错``` #1093 - You can't specify target table 'xxxx' for update in FROM clause ```).
       意思就是: 不能先select出同一表中的某些值，再update这个表(在同一语句中)
       当然也可以采用嵌套子查询的方式解决, 即将select出来的结果当作一个视图, 再将视图作为条件更新表字段

### 2.5 Elasticsearch
### 2.6 Redis(SpringBoot集成redis)
### 2.7 Maven
#### 2.7.1 install maven仓库找不到的jar包
```
mvn install:install-file -Dfile=需要install到本地仓库的jar包路径 -DgroupId=jar包的groupId -DartifactId=jar包的artifactId -Dversion=jar包的版本 -Dpackaging=jar

eg: 手动安装```c:\common-auth-0.0.1-SNAPSHOT.jar```
mvn install:install-file -Dfile=c\common-auth-0.0.1-SNAPSHOT-core.jar -DgroupId=com.cloud -DartifactId=common-auth -Dversion=0.0.1-SNAPSHOT -Dpackaging=jar

```
### 2.8 Git
### 2.9 设计模式与应用
#### 2.9.1 简单工厂模式
#### 2.9.1.1 简单工厂 + java多态性完成订单流水操作
#### 2.9.2 动态代理模式
#### 2.9.3 适配器模式
#### 2.9.4 适配器模式 + 动态代理集成第三方类库, 完成日志记录操作
## 三. DevOps
### 3.1 Docker
#### 3.1.1 搭建远程本地仓库
#### 3.1.2 push镜像到本地仓库
#### 3.1.3 使用ssh远程执行命令运行容器
### 3.2 Jenkins
#### 3.2.1 自动化部署maven项目
#### 3.2.2 多job部署, job间传值
### 3.3 Shell脚本
#### 3.3.1 自定义shell脚本, 完成maven多项目自动拉取远程仓库代码操作
### 3.4 Nginx
#### 3.4.1 配置反向代理
* 在server部分添加如下配置:
```ngxin
  location /api/ {
    proxy_pass http://127.0.0.1:8001/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header REMOTE-HOST $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

表示: 当遇到后缀到/api的路由时, 反向代理到 127.0.0.1:8001,

反响代理允许重新定义或者添加http请求头
语法: proxy_set_header field value;
```
#### 3.4.2 配置多个vue.js单页面项目
*  在server部分添加如下配置:
```ngxin
location / {
    try_files $uri $uri/ /index.html;
}

if (!-e $request_filename) {
    rewrite ^/expo/.* /expo/index.html last;
}

----------------------------------------------
含义: 
  第一个配置为常见的vue.js单页面配置, 只需要添加这行配置, 并将打好的包放入ngxin访问的根目录下即可完成部署

  第二个配置为配置多个vue.js单页面的配置:
  解析:
    条件: 若请求的资源不是一个文件
    条件内语句块: 若请求uri中以expo为前缀, 则重定向到 uri为/expo/index.html

    注: 1. 要保证build后的所有文件放在ngxin根目录下的expo文件夹下.
        1. 静态资源要以expo文件夹为基准
```
eg: 在vue脚手架3.0版本之前, 初始化项目并采用[默认build的方式](https://github.com/EugeneHuang9638/treadpit/blob/master/common-build.png)打包的index.html文件内容为
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset=utf-8>
    <meta name=viewport content="width=device-width,initial-scale=1">
    <title>expo</title>
    <link href=/static/css/app.2f09759cd2fab12147a7ee7a21efe173.css rel=stylesheet>
  </head>
  <body>
    <div id=app></div>
    <script type=text/javascript src=/static/js/manifest.28e76dc415eb565ab385.js></script>
    <script type=text/javascript src=/static/js/vendor.3af6701d2adeecbcec08.js></script>
    <script type=text/javascript src=/static/js/app.04c768f7c6f8cd515016.js></script>
  </body>
</html>
```
   重点在于link标签的```script```标签, 默认为当前目录下的static文件夹下. 其实真正的规则为
   ```${assetsPublicPath}/${assetsSubDirectory}/css(js)/xxxx.css(js)```
   而```assetsPublicPath```和```assetsSubDirectory```变量可以在```config/index.js```[文件中](https://github.com/EugeneHuang9638/treadpit/blob/master/common-build.png)配置,
   所以在上述的配置中, 若请求的url为: ```127.0.0.1/expo/test``` 那么nginx内部会重定向到 ```127.0.0.1/expo/index.html``` 即进入ngxin第二种路由: 此时index.html各种静态资源在ngxin可访问的根目录下, 此时会报404.
   
   如果要访问expo/index.html 文件访问成功
   1. 首先在ngxin根目录下创建```expo```文件夹
   2. 并修改vue.js配置文件即build后的index.html文件  如下图:
      ![修改后的配置文件](https://github.com/EugeneHuang9638/treadpit/blob/master/modified-build.png), 
      ![修改配置后的index.html文件](https://github.com/EugeneHuang9638/treadpit/blob/master/modified-index.html.png)
   3. 将build后的包整个丢进expo文件夹内
   4. 重新reload ngxin, 再次访问即可

#### 3.4.3 docker化basic auth(可配)
1. 拉取准备好的镜像包
  ```
    git clone https://github.com/EugeneHuang9638/docker-nginx-basic-auth.git
  ```
2. 执行命令
  ```
    TAG=auth USERNAME=eug PASSWORD=pwd123 ./build.sh docker_build
  ```

各细节可跟踪至该[repository](https://github.com/EugeneHuang9638/docker-nginx-basic-auth.git)

#### 3.4.4 配置Https证书, 自持https访问.