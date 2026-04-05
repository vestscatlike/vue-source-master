### 数据响应式

>  data里面的数据有对象或者数组

1. 对象和数组的处理，vue内部是不一样的机制

2. 对象使用Object.definePeroroty get/set方法劫持对象
3. 数组的处理，劫持了数组方法(七个数组方法)
   1.  为什么数组不适用Object.definePeroroty >> 考虑到了性能问题

>  拓展：
>
> ##### 一、对象新添加属性界面不更新？（vue检测不到这个数据的更新）
>
> 对象初始化的时候，已经全部进行递归遍历劫持处理了，但是新添加的属性，没有被劫持到，所以新添加属性的时候，vue内部完全是无感知的，没有办法进行界面渲染，所以界面不更新
>
> 怎么处理？使用$set方法更新
>
> ##### 二、数组通过索引修改值界面不更新？（vue检测不到这个数据的更新）
>
> vue内部没有对数组进行劫持，只是重写了数组方法 >> 只有通过这几个数组方法修改数组，vue内部才能够检测得到 >> 调用组件的更新方法渲染界面
>
> ##### 三、$set为什么可以实现数据更新+界面渲染
>
> $set方法是vue内部提供的，只要vue检测到了数据的更新操作，就能够手动调用模板更新的方法



### slot插槽

1. 哪些场景下面会用到

   封装一个组件的时候，如果组件内部的结构不确定的时候，就可以使用插槽进行动态传入

2. 具体用法

   1. 具名插槽
      1. 。。。
   2. 默认插槽
      1. 。。。。
   3. 作用域插槽
      1. 。。。。

### keep-alive

1. Keep-alive是一个vue的内置组件，他的作用是让组件不被销毁

2. 场景：

   1. 我之前在项目里面，用到了keep-alive， 当时是一个提交的表单，但是这个表单有多个tab页，每个tab页下面都是表单数据，如果不加keep-alive的时候，用户在切换的时候，上一个填写的表单数据就会清空，用户体验比较差，因为只要切换了就得重新输入，使用keep-alive包裹了表单组件，切换的时候表单内部的数据就是不会被销毁的。

3. 其他的属性

   - `include` - 字符串或正则表达式。只有名称匹配的组件会被缓存
   - `exclude` - 字符串或正则表达式。任何名称匹配的组件都不会被缓存
   - `max` - 数字。最多可以缓存多少组件实例

4. 缓存之后的组件怎么更新

   设置了 keep-alive 缓存的组件，会多出两个生命周期钩子（`activated`与`deactivated`）：

   - 首次进入组件时：`beforeRouteEnter` > `beforeCreate` > `created`> `mounted` > `activated` > ... ... > `beforeRouteLeave` > `deactivated`
   - 再次进入组件时：`beforeRouteEnter` >`activated` > ... ... > `beforeRouteLeave` > `deactivated`

5. 缓存的是什么东西？

   1. 缓存的是当前组件的vnode
   2. Keep-alive组件内部维护了cache对象`{组件id： vnode}`
   3. 如果说后续进行二次渲染的时候，先到cache里面查找一下，如果找到，直接使用缓存的组件，没有找到，继续实例化

6. 拓展：

   1. Keep-alive是一个vue的内置组件

   2. created生命周期钩子里面，创建了缓存对象

      ```js
      created() {
        // 缓存组件对象的vnode的
        this.cache = Object.create(null)
        this.keys = []
      }
      ```

   3. 当前组件的render函数里面

      1. 获取当前keep-alive组件嵌套的默认插槽

         ```vue
         <keep-alive>
           // 默认插槽
         	<router-view></router-view>
         </keep-alive>
         ```

      2. 获取默认插槽里面的第一个节点

         > 只展示第一个节点

         ```vue
         <keep-alive>
         	<div>
             1
           </div>
           <div>
             2
           </div>
           <div>
             3
           </div>
         </keep-alive>
         ```

      3. 获取组件的配置项 >> 拿到组件的name值

         > 1. 调用keep-alive的时候会传入，include或者exclude（匹配组件名称的）
         > 2. 只有获取到组件的名称，才可以和include和exclude选项进行匹配

      4. 如果说检测到组件的name值和include或者exlude对比的时候，如果不可以缓存，直接返回最新的vnode

      5. 如果判断可以进行缓存

         1. 获取当前组件的key(唯一标识)

         2. 判断缓存对象是否已经有了当前组件vnode

         3. 如果存在，直接使用缓存对象里面的vnode

            把当前组件的key从keys数组移动到最后面(如果keep-alive组件添加了max属性以后，需要保持当前key的新鲜)

         4. 如果不存在

            1. 把当前组件的vnode添加到cache
            2. 直接返回当前组件最新vnode

### v-model/.sync

1. 解决了什么问题

   1. 可以实现双向数据绑定

2. V-model 

   ```vue
   <Child v-model="msg" :msg.sync="msg"/>
   <Child v-model="msg" :value="msg" @input="msg = $event"/>
   
   <script>
   	export default {
       data() {
         return {
           msg: '黑马'
         }
       }
     }
   </script>
   ```

   

   1. 添加在组件的身上，做了什么事情
      1. 属性：属性名是 >> value == '黑马'
      2. 事件:   事件名  >> input 修改当前v-model的值的

3. .sync干啥的？

   解决的问题：v-model 一个组件只能绑定一个 问题：多个属性都需要绑定怎么办？

   做了事情：

   1. 属性：传递了一个msg属性
   2. 方法传递：update:msg >> 作用 >> 修改当前绑定的数据

   

4. v-model传递了一个属性名 value,传递了一个方法名叫input,这个属性名和方法名是否可以修改？

   通过什么属性修改？

   ```js
   export default {
     model: {
       props: '属性名',
       event: '方法名'
     }
   }
   ```

   

### nextTick

1. 当数据更新之后，想要获取更新之后的dom的时候，可以使用nextTick

2. nextTick传入一个回调函数，在DOM更新后执行，为了获取最新的DOM 

3. nextTick() 返回值是什么？如果我们不传入回调函数，返回值就是一个promise

4. nextTick是一个宏任务/微任务？

   看执行环境而定

   1. promise微任务
   2. MutationObserver微任务
   3. setImmediate 宏任务 IE10/node环境里面有的
   4. setTimeout(funciton() {}, 0)宏任务

> 总结：
>
> 1. 为什么需要nextTick
>
>    因为当我们修改了数据以后，界面的渲染是异步的
>
>    * 当我们对某一个数据进行修改的时候，触发当前数据的setter(通知订阅了当前数据的所有watcher)
>    * 把当前的更新wather通过nextTick放到nexttick内部维护的callbacks数组里面去(此时并没有执行)
>    * 所以说修改完数据立马去获取当前最新的dom结构是获取不到的（因为更新方法(watcher)还没有执行）
>
>    通过nextTick
>
>    * 数据完以后，通过nexttiick去获取最新的dom结构
>
>    * 继续把我们定义的获取dom的方法放到callbacks里面去
>
> 2. 此时nexttick里面已经有两个任务([组件的更新watcher，自己传入的nexttick函数])
>
>    1. 执行的时候是在为微任务里面按照写入的顺序执行的，执行到我们自己写的nexttick函数的时候，界面已经更新完毕了
>    2. 所以说可以拿到最新的dom结构



### mixins

1. 实现逻辑/数据复用
2. 什么时候用到了mixins
   1. 可以把vuex里面的数据通过混入对象进行定义，这样在组件里面用到的时候，就不需要每次都写mapGetters,mapMutations这些方法了，直接使用混入对象即可
   2. 。。。

### 单向数据流

数据只能由父组件流向子组件，如果想要修改父组件内部的数据，只能子组件通过自定义事件触发父组件修改数据的方法，由父组件去修改数据，不能再子组件直接修改父组件数据



### Vue模版编译原理

1. 解析阶段：使用大量的正则表达式对template字符串进行解析，将标签、指令、属性等转化为抽象语法树AST（js对象，描述当前template模板）。

2. 优化阶段：遍历AST，找到其中的一些静态节点并进行标记，方便在页面重渲染的时候进行diff比较时，直接跳过这一些静态节点，优化runtime的性能。

3. 生成阶段：将最终的AST转化为render函数字符串。

4. render函数执行就会返回虚拟当前组件的虚拟dom

   

### 对SSR(服务端渲染 >> 前后端同构)的理解

1. 前端开发历史进程

   1. 服务端渲染

      1. 所有的html页面都是服务端拼接好之后，直接返回给前端

      优点：

      1. 首屏渲染比较快
      2. SEO(搜索引擎优化)，支持比较好，方便🕷爬虫

      缺点：

      1. 服务器压力比较大
      2. 前后端协作比较困难

   2. 前后端分离(spa页面)

      1. 后端返回一个空的结构(yarn build打包之后的结构)，还有js代码，解析js的时候才把页面展示出来

      2. 所有的页面都是通过js渲染的

         

      优点：

      1. 服务器压力比较小。
      2. 前后端协作比较方便
      3. 首次渲染完成之后，后续渲染速度比较快

      缺点：

      1. seo支持比较差
      2. 首屏加载比较慢

      

      

   3. 前后端同构(ssr)

      1. 首次渲染界面的时候，服务端拼接好页面（服务器端跑一遍vue）返回给前端。
      2. 后续的页面跳转都是前端路由(history/hash模式)进行跳转

      优点：

      1. seo支持比较好
      2. 首屏渲染比较快。

      缺点：

      1. 服务器压力比较大(node静态服务器)
      2. 对后端node服务的要求比较高，如果处理不好，整个站点就访问不了了



### computed和watch

1. computed是一个计算属性

   1. 由其他的属性计算而来，依赖别的数据

   2. 有缓存的， 只有它的依赖属性发生了变化，它才会重新计算并且触发渲染。否则不会再次触发计算

   3. 不支持异步的，如果存在异步操作，就无法监听数据的变化

   4. 书写形式有两种

      1. 函数形式(get)

         ```js
         export default {
         	compunted: {
             showName() {
               return this.name1 + this.name2
             }
           }
         }
         ```

      2. 对象形式 >> get set

         ```js
         export default {
         	compunted: {
             showName: {
               get() {
                 return this.name1 + this.name2
               },
               set() {
                 console.log('设置计算属性的时候会被触发')
               }
             }
           }
         }
         ```

         

2. watch是侦听器

   1. 监视属性变化的

   2. 支持异步的，数据变化时，就会触发对应的操作

   3. 默认为函数形式，接受两个参数，第一个参数时newValue，第二个是oldValue，

      如果想要深度监视或者一上来就调用，则需要写成对象形式，使用`deep：true，immediate：true`

      ```js
      export default {
        watch: {
          showName(newValue, oldValue) {
            console.log('当前的showName属性发生变化以后执行当前函数')
          }
        }
      }
      
      export default {
        watch: {
          showName: {
            hander(newValue, oldValue) {
              console.log('showName发生变化以后会触发')
            },
            immediate: true, // 是否首次触发
            deep: true // 是否深度监听
          }
        }
      }
      ```

      

### Computed和Method的区别(缓存)

> computed和method都可以进行复杂逻辑的计算，两者的结果是相同的。

1. computed计算属性，只有依赖发生变化才会重新计算
2. method方法，只要模板更新，他就会执行，没有缓存的特点的



### v-if和v-show的区别

> 切换组件的显示和隐藏的

1. v-if是直接销毁或生成
   * 有更高的切换消耗
   * 惰性的,如果初始化为假，则什么都不做，只有条件为真的时候才开始生成编译
2. v-show是使用css的`display：none`控制显示和隐藏
   * 有着更高的初始化渲染
   * 不管条件是真还是假，都会被编译

> 总结：v-if适合条件不大可能改变的场景；v-show适合需要频繁切换的场景





### data为什么是一个函数而不是对象

> data是函数的目的：防止多个组件数据共享(污染)

1. 如果某个组件的data属性是一个对象，如果当前组件在很多地方都引入了，由于对象是引用数据类型，会造成组件间的数据污染
2. 如果data是一个函数，vue内部解析的时候，会执行当前函数，返回一个全新的对象 >> 防止组件之间的数据共享(数据污染)



### 单页面和多页面的区别

> 我们现在使用的无论是vue还是react，没有用到ssr框架的时候，都是单页面，整个应用都在一个html里面运行

1. SPA（单页面）

   * SPA单页面：**只有一个html页面**，只有初始化的时候会加载一次，把对应的js、css属性等相关资源加载完毕，然后使用前端路由（history/hash）的特性实现页面的跳转和UI的交互等

   优点：

   * 用户体验好、快，内容的改变不需要重新加载整个页面，避免了不必要的跳转和重复渲染；
   * 基于上面一点，SPA 相对对服务器压力小；
   * 前后端职责分离，架构清晰，前端进行交互逻辑，后端负责数据处理,前端和后端之间唯一的联系就是接口

   缺点：

   * 初次加载耗时多：为实现单页 Web 应用功能及显示效果，需要在加载页面的时候将 JavaScript、CSS 统一加载，部分页面按需加载；
   * 前进后退路由管理：由于单页应用在一个页面中显示所有的内容，所以不能使用浏览器的前进后退功能，所有的页面切换需要自己建立堆栈管理；
   * **SEO 难度较大**：首次拿到的其实是一个空页面，所以在 SEO 上其有着天然的弱势。

2. MPA多页面，传统开发模式

   * 多个独立的html页面，每个页面必须重复的加载js、css等相关资源，**多页应用跳转，需要整页资源刷新**

<img src="https://wuxiaohui-1254415986.cos.ap-nanjing.myqcloud.com/uPic/image-20221010151609618.png" alt="image-20221010151609618" style="zoom: 67%;" />

### Vue data中某一个属性的值发生改变后，视图会立即同步执行重新渲染吗？

> 不会同步更新的

流程

当模板中使用到的某一个数据发生变化以后，会通知Dep通知watcher(get的时候收集的，模板编译的时候)更新，而是把当前的更新方法通过nextTick放到callbacks数组里面，nexttick执行是在微任务里面的，所以不是同步更新

> 总结：
>
> 不会立即同步执行重新渲染。
>
> Vue 实现响应式并不是数据发生变化之后 DOM 立即变化，而是按一定的策略进行 DOM 的更新。
>
> Vue 在更新 DOM 时是异步执行的。只要侦听到数据变化， Vue 将开启一个队列，并缓冲在同一事件循环中发生的所有数据变更。
>
> **如果同一个 watcher 被多次触发，只会被推入到队列中一次**。这种在缓冲时去除重复数据对于避免不必要的计算和 DOM 操作是非常重要的。然后，在下一个的事件循环 tick 中，Vue 刷新队列并执行实际（已去重的）工作。

### 简述mixin、extends的覆盖逻辑

> 都是对当前组件功能的扩充(data/methods/computed/watch/生命周期)，逻辑复用

1. extends传入的是对象写法,而mixins是数组写法

2. mixins可以混入多个mixin，extends只能继承一个。

3. 优先级Vue.extend>extends>mixins

4. 调用方式:

   ```js
   export default {
      mixins: [mixin1, mixin2],
   	 extends: extendsTest
   }
   ```

5. 都是对父组件的扩充，包括methods、components、钩子等.

6. 触发钩子函数时，先调用extends，mixins的函数，再调用组件自己的函数。

7. 虽然也能在创建mixin时添加data、template属性，但当前组件也拥有此属性时以当前组件为准。

8. data、methods内函数、components和directives等键值对格式的对象均**以当前组件**为准

> 总结：如果混入对象和当前组件的属性冲突，以当前组件为准



### vue的自定义指令的理解

vue的原生指令实现不了需求的时候，可以写自定的指令

> 自定指令可以获取到当前组件实例或者dom元素，所以我们想要操作组件实例或者原生dom的时候都可以使用自定义指令

举例：

1. 输入框聚焦
2. 功能(按钮级别)权限校验的时候，v-permission='hasDeleteEmployees'

### 子组件可以直接改变父组件的数据吗？

> 不可以，vue推崇的推荐的是**单向数据流**

### Vue的性能优化有哪些

1. 编码阶段
   * 尽量减少data中的数据，data中的数据都会增加getter和setter，会收集对应的watcher
   * v-if和v-for不能连用如果需要使用v-for给每项元素绑定事件时使用事件代理
   * SPA 页面采用keep-alive缓存组件
   * 在更多的情况下，使用v-if替代v-show
   * key保证唯一
   * 使用路由懒加载、异步组件
   * 防抖、节流
   * 第三方模块按需导入
   * 长列表滚动到可视区域动态加载
   * 图片懒加载
2. SEO优化
   * 预渲染
3. 服务端渲染SSR
   * 打包优化
   * 压缩代码
   * Tree Shaking/Scope Hoisting
   * 使用cdn加载第三方模块
   * 多线程打包happypack
   * splitChunks抽离公共文件
   * sourceMap优化
4. 用户体验
   * 骨架屏
   * PWA
   * 还可以使用缓存(客户端缓存、服务端缓存)优化、服务端开启gzip压缩等。



### webpack/vue-cli打包优化

* Vue-cli3 里面使用dll-plugin >> 打包过的东西会被缓存起来不会重复构建

  [https://juejin.cn/post/6920037483485462541](https://juejin.cn/post/6920037483485462541)

  > 用法 `vue add dll`

  有些时候，如果所有的JS文件都打成一个JS文件，会导致最终生成的JS文件很大，这个时候，我们就要考虑拆分 `bundles`。

  `DllPlugin` 和 `DLLReferencePlugin` 可以实现拆分 `bundles`，并且可以大大提升构建速度，`DllPlugin` 和 `DLLReferencePlugin` 都是 `webpack` 的内置模块。

  我们使用 `DllPlugin` 将不会频繁更新的库进行不会进行编译，当这些依赖的版本没有变化时，就不需要重新编译。我们新建一个 `webpack` 的配置文件，来专门用于编译动态链接库

> 把一些第三方包提前打包好，缓存起来，后续在run dev run build的时候不会对这些包重复编译

* vue-cli4里面不推荐使用了dll-plugin >> 使用性能更好的HardSourceWebpackPlugin

  > 安装hard-source-webpack-plugin >> 插件里面配置new HardSourceWebpackPlugin()

  1. `HardSourceWebpackPlugin` 为模块提供中间缓存，缓存默认的存放路径是: `node_modules/.cache/hard-source`。

  2. 配置 `hard-source-webpack-plugin`，首次构建时间没有太大变化，但是第二次开始，构建时间大约可以节约 80%。

  3. [HardSourceWebpackPlugin文档中](https://link.juejin.cn/?target=https%3A%2F%2Fwww.npmjs.com%2Fpackage%2Fhard-source-webpack-plugin) 列出了一些你可能会遇到的问题以及如何解决，例如热更新失效，或者某些配置不生效等。

* Vue-cli5 里面直接配置cache属性即可。

  [https://webpack.js.org/configuration/cache/#cache](https://webpack.js.org/configuration/cache/#cache)

  ```js
  configureWebpack: config => {
    ......
    config.cache = {
      type: 'filesystem',
      allowCollectingMemory: true
    }
    ......
  }
  ```

> 提升构建速度的。
>
> 第三方库按需引入,提升用户体验，用户首次访问项目的时候，不会一次性获取所有文件，而是把当前页面的js返回。
>
> happypack，作者不维护了，作者自己推荐thread-loader ,vue-cli已经内置了，默认开启的。

添加HardSourceWebpackPlugin以后和不添加的时间变化

![CleanShot 2022-10-11 at 18.26.44@2x](https://wuxiaohui-1254415986.cos.ap-nanjing.myqcloud.com/uPic/CleanShot%202022-10-11%20at%2018.26.44@2x.png)

首次运行，需要写缓存

![image-20221011182912032](https://wuxiaohui-1254415986.cos.ap-nanjing.myqcloud.com/uPic/image-20221011182912032.png)

后续运行直接读缓存

![image-20221011182937216](https://wuxiaohui-1254415986.cos.ap-nanjing.myqcloud.com/uPic/image-20221011182937216.png)

添加`HardSourceWebpackPlugin`插件以后

![image-20221011183032771](https://wuxiaohui-1254415986.cos.ap-nanjing.myqcloud.com/uPic/image-20221011183032771.png)



## 

> vue-cli内置的功能
>
> [https://cli.vuejs.org/zh/guide/cli-service.html#%E7%BC%93%E5%AD%98%E5%92%8C%E5%B9%B6%E8%A1%8C%E5%A4%84%E7%90%86](https://cli.vuejs.org/zh/guide/cli-service.html#%E7%BC%93%E5%AD%98%E5%92%8C%E5%B9%B6%E8%A1%8C%E5%A4%84%E7%90%86)
>
> - `cache-loader` 会默认为 Vue/Babel/TypeScript 编译开启。文件会缓存在 `node_modules/.cache` 中——如果你遇到了编译方面的问题，记得先删掉缓存目录之后再试试看。
> - `thread-loader` 会在多核 CPU 的机器上为 Babel/TypeScript 转译开启。

### 动态组件

