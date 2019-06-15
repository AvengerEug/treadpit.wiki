<!-- TOC -->

- [一. 前端](#%E4%B8%80-%E5%89%8D%E7%AB%AF)
  - [1.1 Css/Scss](#11-cssscss)
  - [1.2 Java Script](#12-java-script)
  - [1.3 Vue.js/Nuxt.js](#13-vuejsnuxtjs)
    - [1.3.1 vue.js生命周期](#131-vuejs%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)
    - [1.3.2 nuxt.js 生命周期](#132-nuxtjs-%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)
    - [1.3.2 computed(计算属性)](#132-computed%E8%AE%A1%E7%AE%97%E5%B1%9E%E6%80%A7)
    - [1.3.3 v-show和v-if](#133-v-show%E5%92%8Cv-if)
    - [1.3.4 v-for](#134-v-for)
    - [1.3.5 this.$set/Vue.set 响应式属性](#135-thissetvueset-%E5%93%8D%E5%BA%94%E5%BC%8F%E5%B1%9E%E6%80%A7)
  - [1.4 Nginx](#14-nginx)
  - [1.5 ElementUI](#15-elementui)
- [二. 后端](#%E4%BA%8C-%E5%90%8E%E7%AB%AF)
  - [2.1 Spring Cloud](#21-spring-cloud)
  - [2.2 Spring Boot](#22-spring-boot)
  - [2.3 Mybatis](#23-mybatis)
  - [2.4 Mysql](#24-mysql)
  - [2.5 Elasticsearch](#25-elasticsearch)
  - [2.6 Redis(SpringBoot集成redis)](#26-redisspringboot%E9%9B%86%E6%88%90redis)
  - [2.7 Maven](#27-maven)
  - [2.8 Git](#28-git)
  - [2.9 设计模式与应用](#29-%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%BC%8F%E4%B8%8E%E5%BA%94%E7%94%A8)
- [三. 部署](#%E4%B8%89-%E9%83%A8%E7%BD%B2)
  - [3.1 Docker](#31-docker)

<!-- /TOC -->

## 一. 前端
### 1.1 Css/Scss
### 1.2 Java Script
### 1.3 Vue.js/Nuxt.js
#### 1.3.1 vue.js生命周期
![vue生命周期](https://github.com/EugeneHuang9638/treadpit/blob/master/vue-life-time.png)

#### 1.3.2 nuxt.js 生命周期
![nuxt.js生命周期](https://github.com/EugeneHuang9638/treadpit/blob/master/nuxt-life-time.png)
#### 1.3.2 computed(计算属性)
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

#### 1.3.3 v-show和v-if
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

#### 1.3.4 v-for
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

#### 1.3.5 this.$set/Vue.set 响应式属性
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
```
   1. 首先, 页面上不会显示 the man's age is 12。 因为age这个属性并不是响应式属性,
   2. 其次, 就算点击 modify age button 页面也不会显示 the man's age is 13。 因
      为this.$set/Vue.set方法动态添加响应式属性的前提是对象中的key不存在(在该栗子下,
      虚拟dom树挂载到页面上时, mounted钩子方法就被调用了.), 否则该方法只做更新key对
      应的value操作
   3. 要在页面中显示the man's age is 12, 需要两个前提
      A. man对象中无age属性
      B. 在A的前提下调用this.$set(this.main, 'age', 12) 或 Vue.set(this.main, 'a
         ge', 12)方法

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

### 1.4 Nginx
### 1.5 ElementUI
## 二. 后端
### 2.1 Spring Cloud
### 2.2 Spring Boot
### 2.3 Mybatis
### 2.4 Mysql
### 2.5 Elasticsearch
### 2.6 Redis(SpringBoot集成redis)
### 2.7 Maven
### 2.8 Git
### 2.9 设计模式与应用
## 三. 部署
### 3.1 Docker