<!-- TOC -->

- [一. 前端](#一-前端)
  - [1.1 Css/Scss](#11-cssscss)
  - [1.2 Java Script](#12-java-script)
  - [1.3 Vue.js/Nuxt.js](#13-vuejsnuxtjs)
    - [1.3.1 vue.js生命周期](#131-vuejs生命周期)
    - [1.3.2 nuxt.js 生命周期](#132-nuxtjs-生命周期)
    - [1.3.3 computed(计算属性)](#133-computed计算属性)
    - [1.3.4 v-show和v-if](#134-v-show和v-if)
    - [1.3.5 v-for](#135-v-for)
    - [1.3.6 this.$set/Vue.set 响应式属性](#136-thissetvueset-响应式属性)
    - [1.3.7 自定义指令](#137-自定义指令)
  - [1.4 ElementUI](#14-elementui)
- [二. 后端](#二-后端)
  - [2.1 Spring Cloud](#21-spring-cloud)
    - [2.1.1 服务注册中心Eureka与服务的注册与发现](#211-服务注册中心eureka与服务的注册与发现)
    - [2.1.2 ApiGateWay](#212-apigateway)
    - [2.1.3 FeignClient](#213-feignclient)
    - [2.1.4 Swagger](#214-swagger)
    - [2.1.5 ServerConfig](#215-serverconfig)
  - [2.2 Spring Boot](#22-spring-boot)
  - [2.3 Mybatis](#23-mybatis)
  - [2.4 MySql](#24-mysql)
    - [2.4.1 export database/table command](#241-export-databasetable-command)
    - [2.4.1 import database/table command](#241-import-databasetable-command)
  - [2.5 Elasticsearch](#25-elasticsearch)
  - [2.6 Redis(SpringBoot集成redis)](#26-redisspringboot集成redis)
  - [2.7 Maven](#27-maven)
  - [2.8 Git](#28-git)
  - [2.9 设计模式与应用](#29-设计模式与应用)
- [三. DevOps](#三-devops)
  - [3.1 Docker](#31-docker)
  - [3.2 Jenkins](#32-jenkins)
    - [3.2.1 自动化部署maven项目](#321-自动化部署maven项目)
    - [3.2.2 多job部署, job间传值](#322-多job部署-job间传值)
  - [3.3 Shell脚本](#33-shell脚本)
  - [3.4 Nginx](#34-nginx)
    - [3.4.1 配置反向代理](#341-配置反向代理)
    - [3.4.2 配置多个vue.js单页面项目](#342-配置多个vuejs单页面项目)
    - [3.4.3 配置auth/docker化auth](#343-配置authdocker化auth)
    - [3.4.4 配置Https证书](#344-配置https证书)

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
#### 2.4.1 import database/table command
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

### 2.5 Elasticsearch
### 2.6 Redis(SpringBoot集成redis)
### 2.7 Maven
### 2.8 Git
### 2.9 设计模式与应用
## 三. DevOps
### 3.1 Docker
### 3.2 Jenkins
#### 3.2.1 自动化部署maven项目
#### 3.2.2 多job部署, job间传值
### 3.3 Shell脚本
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
        2. 静态资源要以expo文件夹为基准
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
   
   如果要访问expo/index.html 文件访问成功, 首先在ngxin根目录下创建```expo```文件夹, 并修改vue.js配置文件即build后的index.html文件  
   如下图:
   ![修改后的配置文件](https://github.com/EugeneHuang9638/treadpit/blob/master/modified-build.png), 
   ![修改配置后的index.html文件](https://github.com/EugeneHuang9638/treadpit/blob/master/modified-index.html.png)
   并将build后的包[build之后的index.html引用css/js路径变化可参考此]()整个丢进expo文件夹内, 并重新reload ngxin, 再次访问就能成功.

#### 3.4.3 配置auth/docker化auth
#### 3.4.4 配置Https证书