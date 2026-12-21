---
title: React 笔记 · 英豪
icon: i-ri-book-open-line
color: '#3b82f6'
nav: false
---

<ReactNotesNav current="zyh" />

## 基础篇

#### asset目录与public目录的区别
 asset中的静态资源会随着项目进行编译变化,public不会,并且都要放根目录

#### JSX
**jsx是什么,是js语法的扩展,javascript & xml,tsx则又是在jsx从中加入了typescript**  
```jsx
import './App.css'
import type {CSSProperties} from 'react' // Ts 会推断出textAlign是string类型,但是React内部的style属性要求是'center','left'这种确定的值,所以继承一下React的接口
function App() {
 const p = 3.1415926
 const fn = <T,> (params:T)=>{
  alert(params)
 }
 const fn2= ()=>{
  console.log('fn2')
 }
 const id = '100'
 const stringClassName = 'stringClassName'
 const styleObj:CSSProperties = {
  color:'red',
  width:'200px',
  height:'200px',
  backgroundColor:'lightgray',
  marginTop:'20px',
  lineHeight:'200px',
  textAlign:'center'
 }
 const html = '<h2><span>这是一个html代码片段</span></h2>'
 const arr = [1,2,3,4,5]
  return (
    /* 
    jsx插值语法规则

    1.插值语句jsx tsx 用 {} 表示,可以传入的参数有 数字、只有基础数据类型数据的数组 、HTML元素、三元表达式、函数调用

    2.如果非要传入复杂数据类型的数组的话,使用JSON.stringify()方法将其转换为字符串

    3.绑定事件用驼峰写法就行 onClick={() => functionName(params)} 传递参数使用高阶函数传一个匿名函数进行传递,不传参数不用写括号
    3.1如果想变成泛型函数,在函数名后面加上<T,>就行了

    5.绑定属性比如说 id class等也是直接用一个{} 但是class要写成className,多个的话用插值语法`${className1} ${className2}` 进行拼接,之间居然不用写逗号

    6.绑定style直接写{} 然后里面传入一个对象,颇像VUE的胡子语法 style={{width: '100px', height: '100px'}} 但是注意这里的属性名是驼峰写法,而不是连字符写法

    7.添加html代码片段 vue里面用v-html react用这个什么危险的插入innHtml的钩子 dangerouslySetInnerHTML={{__html:html}} 
    7.1顾名思义这个不是安全有XSS注入风险,还有写上这个属性的元素的不能有内容

    8.如何遍历数组生成jsx元素使用数组的map方法,然后返回一个新的数组,但是注意要加上key属性,不然会有警告
    */
    <>
      <h2>{'Hello, World!'}</h2>
      <h2>{114514}</h2>
      <h2>{[1, 2, 3]}</h2>
      <h2>{<span>这是一个HTML元素</span>}</h2>
      <h2>{true ? '条件成立' : '条件不成立'}</h2>
      <h2>{p.toFixed(2)}</h2>
      <h2>{JSON.stringify([{name:'zyh'}])}</h2>
      <button onClick={ ()=>fn(666)}>Click me</button>
      <button onClick={fn2}>Click me</button>
      <div id={id} className={`${stringClassName} aa bb cc`}>
        用来绑定class的DIV
      </div>
      <div style={styleObj}>
        用来绑定style的DIV
      </div>
      <div dangerouslySetInnerHTML={{__html:html}}></div>
      <ul>
        {arr.map((item,index)=>{
          return <li key={index}>{item}</li>
        })}
      </ul>
    </>
  )
}

export default App

```
## 工具篇
### BABEL
**什么是babel? Babel是一个JavaScript编译器,提供了JavaScript的编译过程,能够将原代码转化为目标代码**
核心功能
1.语法转换：将新版本的 JavaScript 语法转换为旧版本的语法  
2.Polyfill：通过引入额外的代码，使新功能在旧浏览器中可用  
3.JSX: 将JSX语法转换成普通的JavaScript语法  
4.插件: 为Babel提供自定义功能  

```js
// 基础测试用例 test.js 输入
//语法
const a = (params = 2) => 1 + params;
const b = [1, 2, 3]
const c = [...b, 4, 5]
class Babel {

}
new Babel()
//API
const x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10].filter((x) => x % 2 === 0)
const y = Object.assign({}, { name: 1 })

/*
转换代码 index.js
普通测试用例,babel版换为8,object.assgin为运行时API兼容ie需要使用垫片实现 */
/* 
targets 决定输出要兼容谁
targets: { ie: '11' } 的意思是「输出代码要考虑 IE 11 的语法支持」。
比如 IE 11 看不懂箭头函数，`preset-env` 就会启用对应的插件，把它变成普通 function。如果把目标换成 { node: '24' }，Node 24 本身支持箭头函数，这项转换就可以跳过。

presets 是预设列表
「预设库」`@babel/preset-env` 是其中一个预设包。它掌握各个环境支持哪些语法，再按你的 targets 选用转换插件。
比如箭头函数、`class`、展开语法，各有对应的转换插件。你可以把它理解成一套工具加一张兼容性表

transformAsync 转换函数接收源码字符串和配置，异步返回编译结果
*/
import { transformAsync } from '@babel/core' 
import fs from 'node:fs/promises'

const file = await fs.readFile('./test.js', 'utf-8')

const { code } = await transformAsync(file, {
    targets: { ie: '11' },
    presets: [['@babel/preset-env', { debug: true }]]
})

console.log(code);

// 输出
//语法
var a = function a() {
  var params = arguments.length > 0 && arguments[0] !== undefined ? arguments[0] : 2;
  return 1 + params;
};
var b = [1, 2, 3];
var c = [].concat(b, [4, 5]);
var Babel = /*#__PURE__*/_createClass(function Babel() {
  _classCallCheck(this, Babel);
});
new Babel();
//API
var x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10].filter(function (x) {
  return x % 2 === 0;
});
var y = Object.assign({}, {
  name: 1
});


```
```js
// jsx代码转换成js代码测试用例
// test.js 输入
import react from 'react'
import { createRoot } from 'react-dom/client'

const App = () => {
    return <div>我是JSX的函数式组件,这是一个div</div>
}

createRoot(document.getElementById('root')).render(<App />)

/*
转换代码 index2.js
只需要换一个预设库换成@babel/preset-react就好了
由于版本变化导入方式 变成了 import { transformAsync } from '@babel/core' 导出需要的函数
预设库也不需要导出了改成直接填入对应的预设库名称
 */
import { transformAsync } from '@babel/core'
import fs from 'node:fs/promises'
const file = await fs.readFile('./test.jsx', 'utf-8')
const js = await transformAsync(file, {
    presets: ['@babel/preset-react']
})
console.log(js.code);

// 输出
"import react from 'react';\n" +
    "import { createRoot } from 'react-dom/client';\n" +
    'import { jsxDEV as _jsxDEV } from "react/jsx-dev-runtime";\n' +
    'const App = () => {\n' +
    '  return /*#__PURE__*/_jsxDEV("div", {\n' +
    '    children: "我是JSX的函数式组件,这是一个div"\n' +
    '  }, void 0, false);\n' +
    '};\n' +
    "createRoot(document.getElementById('root')).render(/*#__PURE__*/_jsxDEV(App, {}, void 0, false));"

```

```js
// babel自定义箭头函数转换普通函数的插件--偷懒版本
import Babel from '@babel/core'
import fs from 'node:fs'

// 读取我们要转换的目标文件
const file = fs.readFileSync('./test.js', 'utf8')

// 因为下面不需要手动“捏”新节点，所以连参数里的 ({ types: t }) 都可以省掉不写
const transformFunction = () => {
    return {
        name: 'babel-transform-function', // 给你的插件起个名字
        // visitor（访问者/巡逻员）：负责去 AST 大树里蹲点抓目标
        visitor: {
            // 只要遇到 type 叫 ArrowFunctionExpression（箭头函数）的节点，就触发这个函数
            // path 是 Babel 给节点配的“全能管家”，里面包着节点数据，也自带各种操作方法
            ArrowFunctionExpression(path) {
                console.log('抓到了一个：', path.node.type)

                // 调用管家自带的“一键变身”快捷方法：
                // 它会自动帮你处理没有大括号的 return、大括号{}、async、甚至复杂的 this 指向问题
                path.arrowFunctionToExpression()
            }
        }
    }
}

// 让 Babel 开始干活，把 plugins 里的插件塞进去运行
const result = Babel.transform(file, {
    plugins: [transformFunction]
})

// 打印转换后的新代码
console.log(result.code)
```

```js
// babel自定义箭头函数转换普通函数的插件--手撸版
import Babel from '@babel/core'
import fs from 'node:fs'

const file = fs.readFileSync('./test.js', 'utf8')

// 这里的 ({ types: t }) 是 Babel 自动送给你的工具箱（@babel/types）
// 里面装着两类法宝：1. 造积木的模具（如 t.functionExpression） 2. 安检仪（如 t.isBlockStatement）
const transformFunction = ({ types: t }) => {
    return {
        name: 'babel-transform-function',
        visitor: {
            // 1. 【visitor 负责抓】：蹲点抓取所有箭头函数
            ArrowFunctionExpression(path) {
                // 从“管家 path”手里，拿出纯数据格式的“原始节点 node”
                const node = path.node

                // 2. 【t 负责查 & 造】：先准备新函数的函数体（必须是带 {} 的 BlockStatement）
                // 用安检仪 t.isBlockStatement 检查一下原箭头函数有没有自带大括号 {}：
                const body = t.isBlockStatement(node.body)
                    ? node.body // 情况 A：如果本来就有 {}（如 () => { console.log(1) }），直接拿来用
                    : t.blockStatement([t.returnStatement(node.body)]) // 情况 B：如果没写 {}（如 x => x + 1），就给它套一层 { return ... }

                // 用模具 t.functionExpression 手工捏一个“普通函数表达式”节点
                // 它的完整参数顺序是：(id, params, body, generator, async)
                const normalFunction = t.functionExpression(
                    null,        // 第1个参数 id：函数名。箭头函数没名字，传 null（代表匿名函数 function()）
                    node.params, // 第2个参数 params：参数列表（比如 (a, b)），直接把原来的搬过来
                    body,        // 第3个参数 body：上面准备好的带大括号 {} 的函数体
                    false,       // 第4个参数 generator：是不是生成器函数(function*)？箭头函数不可能是，填 false
                    node.async   // 第5个参数 async：是不是异步函数？原来是 async 就跟着是 true，否则 false
                )

                // 3. 【path 负责换】：让管家把旧的箭头函数，替换成我们刚捏好的普通函数
                path.replaceWith(normalFunction)
            }
        }
    }
}

const result = Babel.transform(file, {
    plugins: [transformFunction]
})

console.log(result.code)
```

```js
// 练习插件,删除所有console.log
// 输入 test3.js
let a = 1;
console.log(a);
let b = 2;
console.log(b);
let c = 3
console.log(c);

console.dir('111')
let fn = () => {
    let d = a + b + c
    console.log(a, b, c);
    console.warn('666');
}

// 插件代码 index5.js
import { transformAsync } from '@babel/core'
import fs from 'node:fs'

const file = fs.readFileSync('./test3.js', 'utf-8')

const clearConsoleFunction = ({ types: t }) => {
    return {
        name: 'babel-clearConsole-functon',
        visitor: {
            CallExpression(path) {
                // console.log('函数调用了');
                // console.log(path.node);
                // console.log(Object.keys(path.node));
                // console.log(path.node.callee.object?.name);
                // console.log(Object.keys(path.node.callee.object.name));

                if (path.node.callee.object?.name === 'console' && path.node.callee.property?.name === 'log') {
                    console.log('发现普通的console.log了');
                    path.remove()
                }
            }
        }
    }
}
const res = await transformAsync(file, {
    plugins: [clearConsoleFunction]
})

console.log(res.code);

// 输出
'发现普通的console.log了'
'发现普通的console.log了'
'发现普通的console.log了'
'发现普通的console.log了'
let a = 1;
let b = 2;
let c = 3;
console.dir('111');
let fn = () => {
  let d = a + b + c;
  console.warn('666');
};
```
> **一句话总口诀：`visitor` 负责抓 ➔ `t` 负责造 ➔ `path` 负责换**

### 1. `t`（`@babel/types`）：造积木的模具，不是转换魔法

很多人一开始会误以为 `t` 里面装的是“把 A 变成 B 的转换方法”，其实不是。`t` 是 Babel 送给你的 **AST 节点工具箱**，里面主要装了两类法宝：

1. **造新节点（乐高模具）**
   比如你想自己手捏一个数字 `1` 的节点，就调用 `t.numericLiteral(1)`；想手捏一个普通函数节点，就调用 `t.functionExpression(...)`。
2. **判断节点类型（安检仪）**
   都是 `t.is...` 开头，比如 `t.isIdentifier(node)` 或 `t.isBlockStatement(node)`，用来检查某个节点是不是某种特定类型。

> 💡 **注意**：如果你直接使用了 `path.arrowFunctionToExpression()` 这种偷懒快捷方法，没有自己手捏新节点，那全程其实根本用不到 `t`。

---

### 2. `visitor` 与 `ArrowFunctionExpression`：巡逻规则与蹲点目标

`ArrowFunctionExpression` **不是**从 `t` 里取出来的方法，它是用来**“蹲点”**的！

还记得我们在 AST Explorer 里看到的每个节点都有一个 `type` 吗（比如 `VariableDeclaration`、`Literal`）？如果你把一个箭头函数 `const fn = () => {}` 丢进 AST Explorer，你会看到它的 `type` 就叫做 `ArrowFunctionExpression`（箭头函数表达式）。

Babel 转换代码分为三步，这里的 `visitor`（访问者）就是第二步的**“巡逻规则”**：

1. Babel 先把你的代码文件变成一棵大树（AST）。
2. Babel 派出一个“巡逻员”，从树顶走到树底，把每个节点都逛一遍。
3. 你在 `visitor` 里写了一个 `ArrowFunctionExpression(path)`，就等于给巡逻员下了一条命令：
   > **“喂，你在逛这棵树的时候，只要遇到 `type` 叫 `ArrowFunctionExpression` 的节点，就停下来，执行我这个函数！”**

### 🔍 举一反三
* 如果以后你想专门抓 `let a = 1` 这种语句，就在 `visitor` 里写个 `VariableDeclaration(path) {}`。
* 如果想抓数字或字符串，就写 `Literal(path) {}`。
* **规律：这里的函数名和 AST 树里的 `type` 是一一对应的，树里叫啥名，这里就写啥名！**

---

### 3. `path` 与 `node`：带 GPS 的全能管家 vs 纯数据

`ArrowFunctionExpression(path)` 括号里接收到的 `path` 是学 Babel 时**最重要**的概念：

* **`node`（节点）**：就是在 AST Explorer 里看到的那一坨纯 JSON 数据（比如 `{ type: "ArrowFunctionExpression", params: [...], body: ... }`）。它很“傻”，只管存自己的数据，**不知道自己的老爸是谁、邻居是谁，也不知道怎么修改自己**。
* **`path`（路径）**：是 Babel 给 `node` 套上的一个**“全能管家 / 带 GPS 的包装盒”**。

只要巡逻员抓到了目标，交给你的不是裸奔的 `node`，而是这个管家 `path`。通过 `path`，你可以做很多事：

| 常用属性 / 方法 | 作用解释 |
| :--- | :--- |
| `path.node` | 取出里面包着的原始 AST 节点（纯数据） |
| `path.parent` | 查一查这个节点的“老爸（父节点）”是谁 |
| `path.replaceWith(新节点)` | 把当前这个旧节点，直接替换成新节点 |
| `path.remove()` | 直接把当前这句代码从树里删掉 |
| `path.arrowFunctionToExpression()` | 管家自带的“一键快捷按钮”：自动把箭头函数转换成普通函数（自动补全 `return`、处理 `this` 指向等复杂细节） |

---

写 Babel 插件，90% 以上的核心工作其实就是在写这个 visitor。  
你甚至无意间直接领悟了一个很高级的编程设计模式，就叫**“访问者模式（Visitor Pattern）”**——核心思想就是：遍历树的工作交给框架（巡逻员）去跑，我们只管在 visitor 里守株待兔，在对应的节点下写好处理函数就行。  
不管你想用 Babel 干什么神奇的事，套路全都是一模一样的：  
想上线前自动删掉所有 console.log ➔ 让巡逻员蹲点 CallExpression（函数调用），遇到是 console.log 就 path.remove()。  
想把 let / const 降级成兼容老浏览器的 var ➔ 让巡逻员蹲点 VariableDeclaration（变量声明），把它的 kind 改成 "var"。  
想把 React 的 `<div>`（JSX 语法）转成浏览器能懂的 JS ➔ 让巡逻员蹲点 JSXElement，把它替换成 React.createElement(...)。  
所以你以后写插件的工作流超级简单：  
先把要改的代码丢进 AST Explorer，看一眼你想改的那块代码 type 叫啥名。  
回到代码里，把这个名字写进 visitor，让巡逻员去抓。  
在函数里拿到 path，想删就删、想改就改、想替换就用 t 捏个新的换上去。  
就是这么简单！你已经入门啦！🎉  


## SWC

### 1. SWC 是什么？
* **全称**：**Speedy Web Compiler**（极速 Web 编译器）
* **底层语言**：**Rust**（单线程比 Babel 快约 20 倍，多核快约 70 倍）
* **核心作用**：把现代 JS / TS / JSX 语法降级转换成兼容代码 + 模块转换 + **自带代码压缩**（同时干了 Babel + Terser 的活）。
* ⚠️ **注意**：SWC 只管“翻译”不管“类型检查”（就像它直接把 TS 的 `: string` 擦掉，不会帮你报类型错误）。

---

### 2. 拆解基础代码里的配置项

```javascript
swc.transform(file, {
    filename: 'input.js', // 1. 给这段代码字符串起个“假名字”
    sourceMaps: true,     // 2. 是否生成“代码地图”
    isModule: false,      // 3. 当成普通脚本还是模块来解析
    jsc: {                // 4. JavaScript Compiler（核心编译配置大管家）
        parser: {         // 5. 解析器：决定“怎么看懂”你的源码
            syntax: 'ecmascript'
        },
        transform: {}     // 6. 转换器：决定“怎么改造”源码（如 JSX、装饰器）
    }
}).then(output => {
    console.log(output.code); // 编译后的新代码
    console.log(output.map);  // 生成的 Source Map 地图（用于浏览器调试定位报错）
})
```

### 逐个白话解释：
1. **`filename`**：只是给已经读进来的代码字符串贴个文件名标签（**不是**让 SWC 去硬盘找这个文件）。作用是：报错时方便提示哪行出错，以及生成 Source Map 时记录原文件名。
2. **`sourceMaps`**：是否开启调试地图。设为 `true`，`output.map` 才会有内容，方便浏览器把编译后的代码报错位置映射回你原来的源码行号。
3. **`isModule`**：告诉 SWC 这段代码是不是 ES 模块（有没有 `import` / `export`）。
   * `false`：普通脚本模式（遇到 `import` 会报错）。
   * `true`：ES 模块模式。
   * `'unknown'`：让 SWC 自己扫一眼代码自动判断（实战推荐）。
4. **`jsc`**：**JS Compiler** 的缩写，SWC 最核心的配置全塞在它里面。
5. **`jsc.parser`**：对应编译第一步（源码 ➔ AST 树），告诉 SWC 你的源码是用啥语法写的。
6. **`jsc.transform`**：对应编译第二步（改造 AST 树），配置 React JSX、装饰器等特殊语法怎么转。

---

### 3. 实战高频常用配置清单（查表用）

平时写项目（或者配 `.swcrc` 文件）最常往配置里加的就是下面这几块：

#### ① 支持 TypeScript / JSX / 装饰器（在 `jsc.parser` 里配）
```javascript
jsc: {
    parser: {
        syntax: 'typescript', // 'ecmascript'（默认，普通JS） | 'typescript'（TS文件）
        jsx: true,            // 如果 syntax 是 ecmascript 且写了 JSX，开这个
        tsx: true,            // 如果 syntax 是 typescript 且写了 JSX，开这个
        decorators: true      // 是否允许 @装饰器 语法（比如写 NestJS 时需要）
    }
}
```

#### ② 指定降级到哪个 JS 版本（`jsc.target`）
```javascript
jsc: {
    // 默认其实是 'es5'（会把箭头函数、const/let 全转成老式 function 和 var）
    // 常用值：'es5' | 'es2015' (即ES6) | 'es2020' | 'es2022'
    target: 'es2015'
}
```
> 💡 **高阶替代方案 `env`**：如果你不想写死 `es5`，想跟 Babel 的 `@babel/preset-env` 一样**“按浏览器版本自动降级 + 自动打补丁（Polyfill）”**，可以在最外层配 `env`（注意：`env` 和 `jsc.target` 不能同时写）：
> ```javascript
> env: {
>     targets: 'Chrome >= 79' // 或者写 { chrome: '79' }
> }
> ```

#### ③ React JSX 转换（在 `jsc.transform` 里配）
```javascript
jsc: {
    transform: {
        react: {
            // 'automatic'：React 17+ 新写法，自动引入 jsx 运行时，不用每个文件手写 import React
            // 'classic'：老写法，会转成 React.createElement(...)
            runtime: 'automatic'
        }
    }
}
```

#### ④ 指定输出什么模块化语法（最外层 `module`）
比如你源码写了 `import`，想编译给老版 Node.js 用（转成 `require`）：
```javascript
module: {
    // 'es6'（保留 import/export） | 'commonjs'（转成 require/module.exports） | 'umd'
    type: 'commonjs'
}
```

#### ⑤ 一键开启代码压缩混淆（最外层 `minify`）
SWC 的拿手好戏！Babel 做不到压缩，SWC 一行配置搞定：
```javascript
minify: true, // 开启压缩（去空格、换行，缩短变量名，干掉死代码）
```

---

### 4. 终极合体模板（React + TypeScript + 压缩）
把上面的常用配置拼起来，一个现代前端项目的基础 SWC 配置就长这样：

```javascript
swc.transform(file, {
    filename: 'App.tsx',
    sourceMaps: true,
    isModule: true,
    minify: true, // 顺手把代码压缩了
    module: {
        type: 'es6'
    },
    jsc: {
        target: 'es2020', // 降级到 ES2020
        parser: {
            syntax: 'typescript', // 解析 TS
            tsx: true             // 支持 TSX
        },
        transform: {
            react: {
                runtime: 'automatic' 
            }
        }
    }
})
```

### `jsc.transform`：特殊语法与框架专项改造

> **核心定位**：`parser` 只负责“**认得**”特殊语法（不报语法错）；`transform` 才负责真正把这些特殊语法或框架黑魔法“**改造**”成普通 JS 代码。

#### 1. React 自动 JSX 转换（`react.runtime`）
* **痛点**：在老模式（`classic`）下，直接写 `let title = <h1>标题</h1>` 会被编译成 `React.createElement(...)`，如果不显式在文件顶部写 `import React from 'react'` 就会报错。
* **解决**：设置 `runtime: 'automatic'`（React 17+），让 SWC **自动**在文件顶部引入 JSX 编译函数（`_jsx`），以后写组件再也不用每页手写 `import React` 了。

#### 2. React 开发热更新（`react.refresh`）
* 同样写在 `transform.react` 下，开发环境中框架通常会加上 `refresh: true`。
* **作用**：开启 React 热更新（Fast Refresh）。写页面改了个按钮颜色保存后，浏览器不用整个刷新，局部就能瞬间变过来。

```javascript
jsc: {
    transform: {
        react: {
            runtime: 'automatic', // React 17+ 自动 JSX 转换
            refresh: true         // 开启开发环境热更新
        }
    }
}
```

#### 3. 装饰器语法改造（`legacyDecorator` / `decoratorMetadata`）
* **场景**：写 **NestJS**（很火的 TS 后端框架）时，代码里到处都是 `@Controller()`、`@Inject()` 这种 `@` 开头的“装饰器”语法。
* **两步配合**：
  1. **第一步（`parser`）**：开启 `decorators: true`，让 SWC 认识 `@` 不报错。
  2. **第二步（`transform`）**：开启 `legacyDecorator: true` 和 `decoratorMetadata: true`，SWC 才会真正把这些 `@` 语法改造成 Node.js 能跑通的普通函数和反射代码。

```javascript
jsc: {
    parser: {
        syntax: 'typescript',
        decorators: true          // 1. 先让 SWC 认得 @
    },
    transform: {
        legacyDecorator: true,    // 2. 改造装饰器语法
        decoratorMetadata: true   // 3. 保留类型反射元数据（NestJS 必备）
    }
}
```

#### 4. 编译期全局变量替换（`optimizer.globals`）
* **场景**：在代码里写了全局调试开关，例如：`if (__DEBUG__) { console.log('调试中') }`。
* **作用**：在 `transform.optimizer.globals.vars` 里配好把 `__DEBUG__` 替换成 `'false'`，SWC 打包时就会强行把代码里的 `__DEBUG__` 变成 `false`（配合 `minify` 压缩还能把整个 `if` 死代码直接删干净）——干的就是 Webpack 里 **`DefinePlugin`** 插件的活！

```javascript
jsc: {
    transform: {
        optimizer: {
            globals: {
                vars: {
                    __DEBUG__: 'false' // 编译期把 __DEBUG__ 替换成 false
                }
            }
        }
    }
}
```
## 原理篇
### Vdom,fiber,diff
```js
//vdom
const React = {
    createElement(type, props = {}, ...children) {
        return {
            type,
            props: {
                ...props,
                children: children.map(child =>
                    typeof child === 'object'
                        ? child
                        : React.createTextElement(child)
                ),
            },
        };
    },

    createTextElement(text) {
        return {
            type: 'TEXT_ELEMENT',
            props: {
                nodeValue: text,
                children: [],
            },
        };
    },
};


// const vdom = React.createElement('div', { id: 1 }, React.createElement('span', null, '小满zs'));

// console.log(vdom)


//Fiber 是 React 16 引入的一种新的协调引擎
let nextUnitOfWork = null; // 下一个工作单元
let currentRoot = null; // 当前 Fiber 树的根
let wipRoot = null; // 正在工作的 Fiber 树
let deletions = null; // 存储需要删除的 Fiber

// Fiber 渲染入口
function render(element, container) {
    //wipRoot 表示“正在进行的工作根”，它是 Fiber 架构中渲染任务的起点
    wipRoot = {
        dom: container, //渲染目标的 DOM 容器
        props: {
            children: [element], //要渲染的元素（例如 React 元素）
        },
        alternate: currentRoot,
        //alternate 是 React Fiber 树中的一个关键概念，用于双缓冲机制（双缓冲 Fiber Tree）。currentRoot 是之前已经渲染过的 Fiber 树的根，wipRoot 是新一轮更新的根 Fiber 节点。
        //它们通过 alternate 属性相互关联
        //旧的fiber树
    };
    nextUnitOfWork = wipRoot;
    //nextUnitOfWork 是下一个要执行的工作单元（即 Fiber 节点）。在这里，将其设置为 wipRoot，表示渲染工作从根节点开始
    deletions = [];
    //专门用于存放在更新过程中需要删除的节点。在 Fiber 更新机制中，如果某些节点不再需要，就会将它们放入 deletions，
    //最后在 commitRoot 阶段将它们从 DOM 中删除
}

// 创建 Fiber 节点
function createFiber(element, parent) {
    return {
        type: element.type,
        props: element.props,
        parent,
        dom: null, // 关联的 DOM 节点
        child: null, // 子节点
        sibling: null, // 兄弟节点
        alternate: null, // 对应的前一次 Fiber 节点
        effectTag: null, // 'PLACEMENT', 'UPDATE', 'DELETION'
    };
}


// 创建 DOM 节点
function createDom(fiber) {
    const dom =
        fiber.type === 'TEXT_ELEMENT'
            ? document.createTextNode('')
            : document.createElement(fiber.type);

    updateDom(dom, {}, fiber.props);
    return dom;
}

// 更新 DOM 节点属性
function updateDom(dom, prevProps, nextProps) {
    // 移除旧属性
    Object.keys(prevProps)
        .filter(name => name !== 'children')
        .forEach(name => {
            dom[name] = '';
        });

    // 添加新属性
    Object.keys(nextProps)
        .filter(name => name !== 'children')
        .filter(name => prevProps[name] !== nextProps[name])
        .forEach(name => {
            dom[name] = nextProps[name];
        });
}

// Fiber 调度器
// 实现将耗时任务拆分成多个小的工作单元
function workLoop(deadline) {
    //deadline 表示浏览器空闲时间
    let shouldYield = false;
    //是一个标志，用来指示是否需要让出控制权给浏览器。如果时间快用完了，则设为 true，以便及时暂停任务，避免阻塞主线程

    while (nextUnitOfWork && !shouldYield) {
        nextUnitOfWork = performUnitOfWork(nextUnitOfWork);
        //performUnitOfWork 是一个函数，它处理当前的工作单元，并返回下一个要执行的工作单元。每次循环会更新 nextUnitOfWork 为下一个工作单元
        shouldYield = deadline.timeRemaining() < 1;
        //使用 deadline.timeRemaining() 来检查剩余的空闲时间。如果时间少于 1 毫秒，就设置 shouldYield 为 true，表示没有空闲时间了，就让出控制权
    }

    if (!nextUnitOfWork && wipRoot) {
        //当没有下一个工作单元时（nextUnitOfWork 为 null），并且有一个待提交的“工作根”（wipRoot），就会调用 commitRoot() 将最终的结果应用到 DOM 中
        commitRoot();
    }

    requestIdleCallback(workLoop);
    //使用 requestIdleCallback 来安排下一个空闲时间段继续执行 workLoop，让任务在浏览器空闲时继续进行
}
//requestIdleCallback 浏览器绘制一帧16ms 空闲的时间去执行的函数 浏览器自动执行 
//浏览器一帧做些什么
//1.处理时间的回调click...事件
//2.处理计时器的回调
//3.开始帧
//4.执行requestAnimationFrame 动画的回调
//5.计算机页面布局计算 合并到主线程
//6.绘制
//7.如果此时还有空闲时间，执行requestIdleCallback
requestIdleCallback(workLoop);

// 执行一个工作单元
function performUnitOfWork(fiber) {
    // 如果没有 DOM 节点，为当前 Fiber 创建 DOM 节点
    if (!fiber.dom) {
        fiber.dom = createDom(fiber);
    }
    //确保每个 Fiber 节点都在内存中有一个对应的 DOM 节点准备好，以便后续在提交阶段更新到实际的 DOM 树中

    // 创建子节点的 Fiber
    // const vdom = React.createElement('div', { id: 1 }, React.createElement('span', null, '小满zs'));
    // 子节点在children中
    const elements = fiber.props.children;
    reconcileChildren(fiber, elements);

    // 返回下一个工作单元（child, sibling, or parent）
    if (fiber.child) {
        return fiber.child;
    }

    let nextFiber = fiber;
    while (nextFiber) {
        if (nextFiber.sibling) {
            return nextFiber.sibling;
        }
        nextFiber = nextFiber.parent;
    }
    return null;
}

// Diff 算法: 将子节点与之前的 Fiber 树进行比较
function reconcileChildren(wipFiber, elements) {
    let index = 0;//
    let oldFiber = wipFiber.alternate && wipFiber.alternate.child; // 旧的 Fiber 树
    let prevSibling = null;

    while (index < elements.length || oldFiber != null) {
        const element = elements[index];
        let newFiber = null;

        // 比较旧 Fiber 和新元素
        const sameType = oldFiber && element && element.type === oldFiber.type

        //如果是同类型的节点，复用
        if (sameType) {
            newFiber = {
                type: oldFiber.type,
                props: element.props,
                dom: oldFiber.dom,
                parent: wipFiber,
                alternate: oldFiber,
                effectTag: 'UPDATE',
            };

        }

        //如果新节点存在，但类型不同，新增fiber节点
        if (element && !sameType) {
            newFiber = createFiber(element, wipFiber);
            newFiber.effectTag = 'PLACEMENT';
        }

        //如果旧节点存在，但新节点不存在，删除旧节点
        if (oldFiber && !sameType) {
            oldFiber.effectTag = 'DELETION';
            deletions.push(oldFiber);
        }

        //移动旧fiber指针到下一个兄弟节点
        if (oldFiber) {
            oldFiber = oldFiber.sibling;
        }

        // 将新fiber节点插入到DOM树中
        if (index === 0) {
            //将第一个子节点设置为父节点的子节点
            wipFiber.child = newFiber;
        } else if (element) {
            //将后续子节点作为前一个兄弟节点的兄弟
            prevSibling.sibling = newFiber;
        }

        //更新兄弟节点
        prevSibling = newFiber;
        index++;
    }
}

// 提交更新到 DOM
function commitRoot() {
    deletions.forEach(commitWork); // 删除需要删除的 Fiber 节点
    commitWork(wipRoot.child);
    currentRoot = wipRoot;
    wipRoot = null;
}

// 提交单个 Fiber 节点
function commitWork(fiber) {
    if (!fiber) {
        return;
    }

    const domParent = fiber.parent.dom;

    if (fiber.effectTag === 'PLACEMENT' && fiber.dom != null) {
        domParent.appendChild(fiber.dom);
    } else if (fiber.effectTag === 'UPDATE' && fiber.dom != null) {
        updateDom(fiber.dom, fiber.alternate.props, fiber.props);
    } else if (fiber.effectTag === 'DELETION') {
        domParent.removeChild(fiber.dom);
    }

    commitWork(fiber.child);
    commitWork(fiber.sibling);
}

//测试

// render(React.createElement('h1', null, 'hello world'), document.getElementById('root'));

// 测试用例diff

render(React.createElement('div', { id: 1 }, React.createElement('span', null, 'hello 11')), document.getElementById('root'));

render(React.createElement('div', { id: 1 }, React.createElement('span', null, 'hello 22')), document.getElementById('root'));
```
### 迷你 React Fiber 原理与函数拆解笔记

#### 一、 核心设计思想（解决什么问题）

传统的 VDOM 递归渲染一旦开始就无法中断，节点多时会长时间占用主线程，导致页面掉帧卡顿。Fiber 架构的解法分两步：

1. **数据结构链表化**：用 `child`（大儿子）、`sibling`（亲弟弟）、`parent`（老爹）把树拆成链表。只要记住当前停在哪个节点（`nextUnitOfWork`），随时可以暂停和恢复。
2. **双阶段渲染**：
   - **Render 阶段（可中断）**：在浏览器空闲时间（`requestIdleCallback`）一点点遍历节点、创建内存 DOM、做 Diff 并贴上增删改标签。**此时页面真实 DOM 纹丝不动**。
   - **Commit 阶段（不可中断）**：整棵树算完后，一口气同步把贴好标签的改动应用到真实 DOM，避免用户看到渲染了一半的残缺画面。

---

#### 二、 核心黑话与全局状态速查

| 名称 | 含义 | 作用 |
| :--- | :--- | :--- |
| **`wipRoot`** | Work In Progress Root（施工中的根） | 正在内存里悄悄构建的新 Fiber 树根节点 |
| **`currentRoot`** | 当前根 | 已经渲染在屏幕上的旧 Fiber 树根节点 |
| **`alternate`** | 替身 / 前任指针 | 连接新旧两棵树对应节点的桥梁（`新Fiber.alternate === 旧Fiber`） |
| **`nextUnitOfWork`** | 下一个工作单元 | 调度指针，永远指向下一个要处理的 Fiber 节点（1 节点 = 1 工作单元） |
| **`deletions`** | 废纸篓数组 | 存放 Diff 过程中需要被删掉的旧 Fiber 节点 |
| **`effectTag`** | 副作用标签 | 标记节点在 Commit 阶段要干嘛：`'PLACEMENT'`（增）、`'UPDATE'`（改）、`'DELETION'`（删） |

---

#### 三、 11 个函数按流水线逐一拆解

##### 阶段 1：画图纸（生成虚拟 DOM）

1. **`React.createElement(type, props, ...children)`**
   - **作用**：把标签名、属性、子元素转换成标准 JS 对象（VDOM）。
   - **细节**：遇到纯文本/数字类型的子节点时，交给 `createTextElement` 统一包装成对象，保证所有节点结构一致。

2. **`React.createTextElement(text)`**
   - **作用**：把纯文本包装成 `{ type: 'TEXT_ELEMENT', props: { nodeValue: text, children: [] } }`。
   - **技巧**：属性名刻意用 `nodeValue`，因为原生 DOM 文本节点正好有 `.nodeValue` 属性，后续 `updateDom` 可直接统一赋值。

---

##### 阶段 2：开工准备与 DOM 工具函数

3. **`render(element, container)`**
   - **作用**：渲染入口（发令枪）。**不直接操作 DOM**，只负责初始化 `wipRoot`（并把 `alternate` 指向 `currentRoot`）、设置起跑指针 `nextUnitOfWork = wipRoot`、清空 `deletions = []`。

4. **`createFiber(element, parent)`**
   - **作用**：纯工厂函数。把一张 VDOM 图纸（`element`）转成一个带有 `parent / child / sibling / dom / alternate / effectTag` 字段的 Fiber 任务单。

5. **`createDom(fiber)`**
   - **作用**：根据 Fiber 类型创建对应的真实 DOM 节点（`createTextNode` 或 `createElement`），并调用 `updateDom` 挂载初始属性。此时 DOM 仅存在于内存中，尚未挂到页面上。

6. **`updateDom(dom, prevProps, nextProps)`**
   - **作用**：同步属性到真实 DOM（跳过 `children`）。先清空旧属性，再把新属性中发生变化的值赋给 `dom[name]`。

---

##### 阶段 3：核心调度与协调引擎（Render 阶段）

7. **`workLoop(deadline)`**
   - **作用**：包工头（时间切片调度器），由浏览器空闲时通过 `requestIdleCallback` 自动触发。
   - **逻辑**：
     - 只要 `nextUnitOfWork` 有值且浏览器剩余空闲时间 `>= 1ms`，就循环调用 `performUnitOfWork` 处理单个节点。
     - 时间不够就让出主线程，并预约下一帧继续。
     - 当 `nextUnitOfWork` 为 `null` 且 `wipRoot` 存在时，说明整棵树算完了，触发 `commitRoot()`。

8. **`performUnitOfWork(fiber)`**
   - **作用**：执行**当前这 1 个**工作单元，严格干 3 件事：
     1. 兜底创建当前节点的内存 DOM（`!fiber.dom` 时调 `createDom`）。
     2. 调用 `reconcileChildren` 对当前节点的**直接子节点**做 Diff 并串成链表。
     3. 按**深度优先**规则返回下一个要处理的节点：`有 child 返回 child` -> `没 child 找 sibling` -> `没 sibling 往上找 parent.sibling` -> `退到根都没有则返回 null`。

9. **`reconcileChildren(wipFiber, elements)`**
   - **作用**：对账员（Diff 算法）。将**新图纸的子节点数组（`elements`）**与**旧树对应节点的子节点链表（`wipFiber.alternate.child`）**按位置同步遍历对比。
   - **为什么循环条件是 `index < elements.length || oldFiber != null`**：新旧长度可能不一致，新多要继续新增，旧多要继续清理。
   - **对比的 3 种结果**：
     - **同类型（`sameType`）**：复用 `oldFiber.dom`，新建 `newFiber`，`alternate` 指向 `oldFiber`，贴标 `'UPDATE'`。
     - **有新节点且类型不同（`element && !sameType`）**：调 `createFiber` 建新节点，贴标 `'PLACEMENT'`。
     - **有旧节点且类型不同或新节点没了（`oldFiber && !sameType`）**：旧节点贴标 `'DELETION'`，推进 `deletions` 废纸篓。
     - *注：当旧节点被新类型替换时（如 `<p>` 变 `<a>`），上面第 2、3 条会同时触发（建新 + 删旧）。*
   - **串联链表**：第 0 个儿子挂在 `wipFiber.child`，后续儿子全挂在前一个兄弟的 `.sibling` 上。

---

#### 阶段 4：落盘上树（Commit 阶段）

10. **`commitRoot()`**
    - **作用**：提交总闸门。先把 `deletions` 里的旧节点全交给 `commitWork` 移除，再从 `wipRoot.child` 开始递归提交整棵新树。
    - **交接班**：提交完成后，执行 `currentRoot = wipRoot`（新树转正成为当前旧树），`wipRoot = null`。

11. **`commitWork(fiber)`**
    - **作用**：递归遍历 Fiber 链表，根据 `effectTag` 真正操作 DOM：
      - `'PLACEMENT'`：`domParent.appendChild(fiber.dom)`
      - `'UPDATE'`：`updateDom(fiber.dom, fiber.alternate.props, fiber.props)`
      - `'DELETION'`：`domParent.removeChild(fiber.dom)`
    - 处理完自己后，依次递归 `commitWork(fiber.child)` 和 `commitWork(fiber.sibling)`。

---

#### 四、 全流程流转简图

```text
render(element, #root)
  └─ 初始化 wipRoot, nextUnitOfWork = wipRoot, deletions = []
       │
       ▼ (等待浏览器空闲帧)
workLoop(deadline) ◄──────────────────────────────────┐
  ├─ 若 nextUnitOfWork 存在 且 时间充足:               │
  │    performUnitOfWork(fiber)                       │
  │      ├─ 1. createDom (内存中造 DOM)               │
  │      ├─ 2. reconcileChildren (Diff + 串链表 + 贴标)│
  │      └─ 3. 返回下一个 fiber ──────────────────────┘
  │
  └─ 若 !nextUnitOfWork && wipRoot (全部算完):
       commitRoot()  [不可中断，同步改真 DOM]
         ├─ 遍历 deletions 删除废弃 DOM
         ├─ commitWork(wipRoot.child) 递归增/改 DOM
         └─ currentRoot = wipRoot; wipRoot = null
```

#### 五、 调试备忘

- **验证 Diff 时记得异步调用第二次 `render`**：如果连续同步调用两次 `render()`，第二次会在 `workLoop` 执行前直接覆盖掉第一次的 `wipRoot`，导致 `currentRoot` 始终为 `null`，看不到 `UPDATE` 复用逻辑。把第二次 `render` 包进 `setTimeout` 里即可单步断点观察 Diff 过程。
- **真实 React 与本玩具版的差异**：真实源码没有使用 `requestIdleCallback`（兼容性差、频率不够），而是用 `MessageChannel` 自研了 Scheduler；且本代码 Diff 纯靠位置对比，没有实现 `key` 机制

### Schedule调度器

#### 一、 为什么要有 Scheduler

Fiber 解决的是**“任务能不能随时暂停”**（把树拆成链表），而 Scheduler 解决的是**“什么时候干、先干谁、什么时候必须停”**。

---

#### 二、 为什么放弃浏览器自带的 `requestIdleCallback`？

原版 `requestIdleCallback(callback, { timeout })` 的工作方式：浏览器在每一帧画完有空闲时调用 `callback`，并传入 `deadline` 对象（含 `deadline.timeRemaining()` 剩余空闲时间、`deadline.didTimeout` 是否超时强制执行）。

React 最终抛弃它的原因有 4 点：
1. **兼容性问题**：Safari（苹果浏览器）默认一直不支持。
2. **执行频率和粒度不可控**：触发时机受浏览器渲染帧影响大，空闲窗口通常给到 ~50ms 甚至更不稳定，各浏览器实现差异大。
3. **没有优先级划分**：不能区分“用户点击/输入”和“普通后台渲染”，无法插队。
4. **React 想要独立跨端能力**：Scheduler 作为独立包，不仅服务浏览器，也服务 React Native 等环境。

---

#### 三、 为什么选 `MessageChannel` 做底层触发器？

先回顾浏览器 Event Loop 执行顺序：**同步代码 $\rightarrow$ 清空全部微任务 $\rightarrow$ 浏览器渲染/响应点击 $\rightarrow$ 拿 1 个宏任务执行**。

| 备选方案 | 类型 | 为什么不用？ |
| :--- | :--- | :--- |
| **`Promise.then`** | 微任务 | 微任务会在**浏览器渲染页面之前**全部清空；若不断产生新任务，浏览器根本没机会画页面，照样卡死。 |
| **`setTimeout(fn, 0)`** | 宏任务 | 浏览器规范规定：嵌套超过 5 层后，即使传 `0` 也会强制加上至少 **4ms 的空等延迟**，白白浪费帧时间。 |
| **`MessageChannel`** | **0ms 级宏任务** | 本意是给 `iframe` / `WebWorker` 跨窗口通信的 API（实例化后有 `port1` / `port2`，通过 `postMessage` 和 `onmessage` 相互发消息）。既能让出主线程给浏览器渲染和响应点击，又没有 4ms 强制延迟。 |

---

#### 四、 时间切片：不知道“有没有空”，怎么做到不卡顿？

`MessageChannel` 只是个消息通道，它**完全不知道**浏览器当前帧还剩多少空闲时间。

React 采用了一个简单且稳定的工程方案——**“固定 5ms 限时打卡”**：
1. `port2.postMessage(null)` 触发一次 `port1.onmessage`。
2. 开始干活时记录 `startTime = performance.now()`。
3. 在 `while` 循环里连续从任务队列取任务执行；每干完一个小任务，就调用 `shouldYieldToHost()` 看一眼表：
   - **`当前时间 - startTime < 5ms`**：时间还够，继续取下一个任务干。
   - **`>= 5ms`**：**立刻停手**！跳出 `while` 循环，未完成的任务继续留在队列里，再发一次 `postMessage` 预约下一轮宏任务，主动把主线程还给浏览器去画页面、响应用户输入。
4. 因为一帧有 16.6ms，React 每次最多占 5ms 就下台，留出足够空隙给浏览器；若浏览器无事可做，下一轮 0ms 延迟马上无缝接上。

---

#### 五、 优先级体系与小顶堆（Min-Heap）

##### 1. 5 种优先级与超时时间
任务进来时，会用 **`expirationTime（过期时间）= currentTime + timeout`** 来决定谁更紧急（值越小代表越快过期、越优先执行）：

| 优先级常量 | 场景说明 | 延迟超时 `timeout` |
| :--- | :--- | :--- |
| `ImmediatePriority` | 最高级，必须立刻执行 | `-1` ms（立即过期） |
| `UserBlockingPriority` | 用户阻塞级（如点击、输入） | `250` ms |
| `NormalPriority` | 普通渲染级（默认） | `5000` ms |
| `LowPriority` | 低优先级任务 | `10000` ms |
| `IdlePriority` | 空闲级（几乎不急） | `1073741823`（永不过期） |

> **为什么不直接按“优先级数字”排序，非要转成 `expirationTime`？**
> 为了防止**低优先级任务饿死**。如果一直有新来的高优先级任务，旧的低优先级任务随着时间推移，它的 `expirationTime` 最终会比新任务更小（甚至小于当前时间变成“已过期”），从而保证它一定有机会被执行到。

##### 2. 为什么用“小顶堆”存任务，不用 `Array.prototype.sort`？
- `sort()` 每次插入都做全员排序，时间复杂度高（$O(n \log n)$）。
- **小顶堆**只保证一件事：**数组第 0 个位置（堆顶）永远是 `expirationTime` 最小的那个最紧急任务**，其余元素的顺序不强求完全排好。每次插入或取出堆顶只需局部上浮/下沉（$O(\log n)$），性能开销极低。

##### 3. “5ms 让位 + 小顶堆”的联动效应
React 干满 5ms 主动停下来让给浏览器时，如果用户刚好点击按钮触发了一个高优先级任务，该任务塞进小顶堆后会**直接浮到堆顶插队**。下一轮 `onmessage` 回来时，先处理刚插队的紧急任务，原本留在堆里的低优先级任务继续留在堆里等待。

---

#### 六、 整体调度流转简图

```text
派发任务 (scheduleCallback)
  ├─ 计算 expirationTime = currentTime + timeout
  ├─ 塞入小顶堆 (taskQueue)，最紧急的自动浮到堆顶
  └─ 若当前没在调度，调 port2.postMessage() 预约宏任务
       │
       ▼ (等待浏览器把当前渲染/微任务忙完)
port1.onmessage 触发工作循环 (workLoop)
  ├─ 记录 startTime = performance.now()
  ├─ while (堆顶有任务 && 没超过 5ms):
  │    ├─ 取出堆顶最紧急任务执行（如 Fiber 的 performUnitOfWork）
  │    └─ 若任务本身返回了延续函数，留在堆顶下轮继续；否则弹出堆顶
  │
  └─ 退出 while 后：
       ├─ 堆里还有任务 -> 再发一次 postMessage 预约下一轮（把控制权还给浏览器）
       └─ 堆空了 -> 本轮调度彻底结束
```
## HOOKS
### useState
#### 一、 核心定位与基本语法

* **作用**：在函数组件中定义与视图绑定的响应式状态。普通局部变量在组件重渲染时会重新初始化，且修改不会触发页面更新；只有通过 `useState` 定义的状态变化时，才会通知 React 重新渲染组件。
* **对比 Vue 3**：类似 `ref` 和 `reactive` 的合体（无论基本类型还是对象/数组，统一用这一种方式定义）。

```jsx
const [state, setState] = useState(initialValue);
```
* **返回值（数组解构赋值）**：
  * 第 1 项 `state`：当前这次渲染的状态值（只读常量快照）。
  * 第 2 项 `setState`：触发状态更新并引发组件重渲染的函数。

##### 惰性初始化（性能优化点）
由于每次重渲染 React 都会把组件函数从头到尾重新执行一遍：
* 如果直接写 `useState(heavyCalc())`，按 JS 语法每次重渲染都会先执行 `heavyCalc()` 算出结果，React 发现初始化过了就直接把结果扔掉——**白白重复计算**。
* 改成传入**函数本身** `useState(() => heavyCalc())`，React 只会在**组件首次挂载时**调用一次该函数；后续重渲染直接跳过，不再执行。

```jsx
// ✅ 简单固定值：直接传就行，不用套箭头函数
const [count, setCount] = useState(0);

// ❌ 耗时计算/读缓存：每次重渲染都会白跑一遍 JSON.parse
const [config, setConfig] = useState(JSON.parse(localStorage.getItem('cfg')));

// ✅ 惰性初始化：仅首次挂载执行一次
const [config, setConfig] = useState(() => JSON.parse(localStorage.getItem('cfg')));
```

---

#### 二、 更新规则：不可变数据（Immutable）

React 底层使用 **`Object.is(旧值, 新值)`** 判断状态是否变化。**只比对基本值或对象的内存地址（引用）**，如果引用地址没变，React 会直接跳过更新。

##### 1. 基本数据类型（Number / String / Boolean）
直接往 `set` 方法传入新值即可：
```jsx
const [count, setCount] = useState(0);
setCount(1);
```

##### 2. 复杂数据类型（Array / Object）
**严禁直接修改原数组或原对象**（没有 Vue 2 `$set` 或 Vue 3 `.value` 直接改属性的机制）。必须用**展开运算符 `...`** 或纯方法**创建新引用进行整体覆盖**，否则要么视图不更新，要么原有字段丢失。

* **更新对象**：
  ```jsx
  const [user, setUser] = useState({ name: '张三', age: 25 });

  // ✅ 正确：生成新对象，保留未改字段，覆盖目标字段
  setUser({ ...user, age: 26 });
  setUser(Object.assign({}, user, { age: 26 }));

  // ❌ 错误 1：直接修改原属性，引用地址没变，页面不更新
  user.age = 26;
  setUser(user);

  // ❌ 错误 2：漏掉原有字段，覆盖后 name 会丢失
  setUser({ age: 26 });
  ```

* **更新数组**（避免直接调用 `push / pop / splice / sort` 等会修改原数组的方法；应先浅拷贝或使用返回新数组的纯方法）：
  ```jsx
  const [list, setList] = useState(['a', 'b']);

  // ✅ 新增：展开运算符生成新数组
  setList([...list, 'c']);

  // ✅ 删除：filter 返回新数组
  setList(list.filter(item => item !== 'a'));

  // ✅ 修改某一项：map 返回新数组
  setList(list.map(item => (item === 'b' ? 'B' : item)));

  // ✅ 必须用 splice/sort 等会改原数组的方法时，先拷贝临时数组再覆盖
  const nextList = [...list];
  nextList.sort();
  setList(nextList);
  ```

---

#### 三、 核心机制：渲染快照、闭包与批量更新

##### 1. 一次渲染 = 一张快照（State as a Snapshot）
与 Vue 3 的 `setup()` 只执行一次、靠 `ref` 盒子随时修改不同，React 每次渲染都会**重新调用一遍组件函数**。
* 函数里的 `count` 是一个 `const` 常量，就像是给**本次渲染拍下的一张死照片（快照）**。
* 调用 `setCount(1)` **不会修改当前渲染作用域里的 `count` 变量**，它只是去 React 外部（Fiber 节点）登记：“下次重新调用组件时，把新值变成 `1`”。
* 因此，同一轮渲染内连续写代码或紧接着打印，看到的永远是同一张当前快照：

```jsx
const [count, setCount] = useState(0);

function handleClick() {
  // 当前渲染快照里 count 永远是 0，下面三行等价于连续调用三次 setCount(1)
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
  console.log(count); // 输出仍是 0，最终页面只变成 1
}
```

##### 2. 异步闭包陷阱
因为函数（如事件回调、`setTimeout`）是在某一次渲染的作用域里创建的，它会通过 **JS 闭包**死死抓住那一次渲染的快照不放：
```jsx
function handleClick() {
  setCount(count + 1); // 下一次渲染页面会变成 1
  setTimeout(() => {
    alert(count); // 3 秒后弹窗依然是 0（因为定时器出生在值为 0 的那次渲染里）
  }, 3000);
}
```

##### 3. 批量更新（Batching）与函数式更新
* **批量更新（不是防抖）**：React 会把同一轮同步代码（或同一事件）里的多次 `setState` 合并成**只触发一次重渲染**。
* **函数式更新（`prev => ...`）**：当新状态依赖上一次的最新值时，应传入回调函数。React 不会立刻取值，而是把回调函数按顺序排进更新队列，在计算新状态时像接力棒一样把上一步的结果传给下一个 `prev`：

```jsx
function handleClick() {
  // React 排队依次计算：0 -> 1 -> 2 -> 3，且依然只会合并重渲染 1 次
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
}
```

---

#### 四、 避坑备忘

1. **严格模式（`React.StrictMode`）下的双调用现象**：
   * **仅在开发环境（Dev）生效，打包上线后的生产环境（Prod）绝不会调用两次。**
   * 开发环境下，组件函数体以及 `setState(prev => ...)` 回调都会被故意执行两遍，用来提前暴露不纯的副作用（例如误用 `arr.push` 直接修改了原数组或外部变量）。
2. **只能在组件顶层调用**：
   不能写在 `if` 条件判断、循环或嵌套函数里。`useState` 底层依赖 Fiber 节点上按调用顺序排列的链表（`memoizedState`），必须保证每次渲染时 Hook 的调用顺序和数量完全一致。
### useReducer&useImmerReducer
#### 一、 useReducer 核心定位与基本语法

* **作用**：`useState` 的进阶替代方案，适合管理**修改逻辑比较复杂、存在多种操作动作**的状态。
* **定位对比**：不像 Vue 3 的 `reactive`（不可直接改原对象），它更像是一个**只在当前组件内部生效的“迷你版 Pinia / Vuex”**——把所有修改数据的逻辑集中收口到一个函数里。

```tsx
const [state, dispatch] = useReducer(reducer, initialArg, init?);
```

##### 参数与返回值说明
* **返回值（数组解构）**：
  * `state`：当前这次渲染的最新状态值（只读快照）。
  * `dispatch`：派发动作的函数。
* **3 个参数**：
  1. **`reducer`（必传）**：负责计算新状态的纯函数 `(state, action) => newState`，**必须返回新状态**。
  2. **`initialArg`（必传）**：初始状态值（如果传了第 3 个参数，它会作为参数传给第 3 个参数）。
  3. **`init`（可选，惰性初始化）**：回调函数 `(initialArg) => initState`，**仅在组件首次挂载时执行一次**，用于对初始值做复杂加工。

*(最佳实践：将纯函数 `reducer` 和静态 `initData` 提取到组件外部，避免每次重渲染时重复创建。)*

---

#### 二、 参数分工与更新规则

##### 1. 分清 `dispatch` 和 `reducer` 的参数
* **`dispatch(action)`**：你调用它时**只传 1 个参数（即 `action` 指令对象）**，不需要传 `state`。约定格式通常为 `{ type: '动作名', payload: 数据 }`。
* **`reducer(state, action)`**：React 接到 `dispatch` 后自动调用它，把仓库里**当前的最新 `state`** 作为第 1 个参数塞进来，把你的 `action` 作为第 2 个参数传进来。

```tsx
// 建议写在组件外部
function countReducer(state: number, action: { type: string; payload: number }) {
  switch (action.type) {
    case "add":
      return state + action.payload;
    case "sub":
      return state - action.payload;
    default:
      return state;
  }
}

// 组件内部调用：dispatch 只传 action，不传 state
const [count, countDispatch] = useReducer(countReducer, 1, (arg) => arg + 1);
countDispatch({ type: "add", payload: 1 });
```

##### 2. 必须保持纯函数（不可变更新）
* 和 `useState` 一样，原生 `useReducer` 必须返回**全新的引用**（不能直接写 `item.count++` 修改原对象，要用 `map` + `{ ...v }` 浅拷贝更新，删除用 `filter`）。
* **严格模式坑点**：开发环境下 `<StrictMode>` 会故意把 `reducer` **调用两次**以检测副作用。如果误写了 `item.count++` 直接修改原对象，点一次增加会直接加 2；保持纯函数写法则完全不受影响。

---

#### 三、 什么时候用 `useState` vs `useReducer`？

| 对比维度 | `useState` | `useReducer` |
| :--- | :--- | :--- |
| **适用场景** | 独立、简单的状态（开关、输入框、计数） | 同一份复杂数据有多种操作动作（如表格/购物车的增删改查、编辑态切换） |
| **代码组织** | 修改逻辑分散在各个事件回调里 | 所有修改逻辑集中收口在 `reducer` 的 `switch` 中，视图与逻辑分离 |

---

#### 四、 简化不可变写法：`use-immer`（`useImmerReducer` / `useImmer`）

原生 `useReducer` 修改嵌套数组/对象时，需要反复写 `state.map(v => v.id === id ? { ...v, ... } : v)`，非常繁琐。实际 React 项目中常用 `use-immer` 库（Redux Toolkit 也内置了 Immer）解决。

* **核心原理**：底层使用 **`Proxy`**（与 Vue 3 响应式同源），提供一个草稿代理对象 `draft`。你可以像写 Vue 一样直接修改属性或调用 `push` / `splice`，Immer 会在幕后自动帮你生成全新的不可变引用。

```tsx
import { useImmerReducer } from "use-immer";

function dataReducer(draft: List, action: Action) {
  switch (action.type) {
    case "ADD": {
      const item = draft.find((v) => v.id === action.id);
      if (item) item.count++; // ✅ 直接修改 draft，不需要 return，只需 break
      break;
    }
    case "DELETE":
      // ✅ 若使用 filter 返回全新数组，直接 return 即可（注意不能先改 draft 再 return）
      return draft.filter((v) => v.id !== action.id);
    default:
      break;
  }
}

const [data, dataDispatch] = useImmerReducer(dataReducer, initData);
```

##### 使用 Immer 两条注意
1. **不需要写展开运算符覆盖**：直接修改 `draft` 即可，记得每个分支写 `break`。
2. **禁止混用“修改 `draft`”与“`return` 新值”**：要么原地修改 `draft` 不写 `return`；要么不碰 `draft` 直接 `return` 新数组/新对象（如 `filter`），同时做两件事会报错。
### UseSyncExternalStore
#### 一、 核心定位与作用

* **作用**：让 React 组件安全地**订阅 React 外部的数据源**（即不是通过 `useState` / `useReducer` 管理的数据），一旦外部数据变化，自动同步触发组件重新渲染。
* **什么是“外部数据源（External Store）”**：
  * 浏览器原生状态：`window.innerWidth`、`localStorage`、`navigator.onLine`（网络状态）、URL 路由历史等。
  * 第三方状态管理库：如 **Zustand**、**Redux** 自己在 React 外部维护的全局仓库。
* **定位说明**：日常写业务组件很少直接手写它，主要是给 **Zustand / Redux / Router 等基础库作者**用来桥接 React 的工具；做浏览器原生监听时偶尔会用到。

---

#### 二、 语法与参数拆解（控制权反转）

```tsx
const value = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

React 管不着外部数据，因此采用“反转控制”的方式向你索要 2 个必传函数（外加 1 个 SSR 可选函数）：

##### 1. `subscribe(callback)` —— 订阅变化
* React 会自动往你的 `subscribe` 里塞入一个 **`callback`（相当于 React 内部藏好的“触发重渲染刷新按钮”）**。
* **你要做的事**：
  1. 把这个 `callback` 挂到外部数据源的监听上（比如 `addEventListener` 或加入外部 `listeners` 集合），确保外部数据一变就有人按响这个按钮；
  2. **必须 `return` 一个取消订阅的清理函数**（组件卸载时由 React 自动调用，防止内存泄漏）。

##### 2. `getSnapshot()` —— 获取当前快照
* 首次渲染以及 `callback` 铃响触发重渲染时，React 会调用该函数去外部读取**最新的数据值**并返回给你。

##### 3. `getServerSnapshot()` —— 服务端快照（可选）
* 仅在做服务端渲染（如 Next.js）时使用，用于在没有 `window` / `localStorage` 的 Node 服务器环境下提供初始默认值。纯客户端项目可忽略。

---

#### 三、 典型用法示例

##### 1. 订阅浏览器原生事件（监听窗口宽度）
```tsx
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void) {
  // 把 React 给的“刷新按钮”绑到 resize 上
  window.addEventListener('resize', callback);
  // 返回解绑函数
  return () => window.removeEventListener('resize', callback);
}

function getSnapshot() {
  return window.innerWidth;
}

function App() {
  const width = useSyncExternalStore(subscribe, getSnapshot);
  return <h1>当前窗口宽度：{width}px</h1>;
}
```

##### 2. 订阅自定义全局仓库（Zustand 底层简化原理）
```tsx
// 外部纯 JS 仓库（脱离 React）
let count = 0;
const listeners = new Set<() => void>();

export function addCount() {
  count++;
  // 数据变化后，按响所有已订阅组件的 callback 按钮
  listeners.forEach((cb) => cb());
}

const store = {
  subscribe(callback: () => void) {
    listeners.add(callback);
    return () => listeners.delete(callback);
  },
  getSnapshot() {
    return count;
  },
};

// 组件内接入
function Counter() {
  const num = useSyncExternalStore(store.subscribe, store.getSnapshot);
  return <button onClick={addCount}>外部 count：{num}</button>;
}
```

---

#### 四、 核心原理与必踩大坑

##### 1. 为什么不用 `useState` + `useEffect` 自己监听？
* **防并发模式下的“画面撕裂（Tearing）”**：
  在 React 18+ 的时间切片（5ms 切片）并发渲染中，组件 A 读完外部旧值后可能暂停让出主线程；若此时外部数据突然被改了，恢复渲染后组件 B 就会读到新值，导致同一屏幕出现“一半旧数据、一半新数据”的不一致撕裂。
* `useSyncExternalStore` 会在渲染期间主动对比快照，一旦发现外部数据在渲染中途变了，会强制同步重新对齐，保证整张页面数据一致。

##### 2. 超级大坑：`getSnapshot` 返回的引用地址必须稳定
React 每次拿到 `getSnapshot()` 的结果都会用 `Object.is` 对比。
* **❌ 错误写法（直接死循环报错）**：每次调用都在里面 `JSON.parse(...)` 或 `return { ... }` 生成全新对象，会导致 `Object.is` 永远判为“数据变了”，引发无限重渲染。
* **✅ 正确做法**：`getSnapshot` 直接返回原始基本类型（如 `localStorage.getItem('key')` 字符串），然后在组件内配合 `useMemo` 解析；或者在外部做好缓存，只有原始数据真变了才更新缓存对象。
### UseTransition
#### 一、概念与作用

`useTransition` 是 React 18 引入的并发渲染 Hook，用于**在不阻塞 UI 交互的情况下更新状态**。

React 默认将所有状态更新视为**紧急更新**（高优先级）。当某次更新涉及大量 DOM 渲染或复杂计算时，主线程会被长时间占用，导致输入框掉帧、点击无响应。

通过 `useTransition` 可以把非紧急的状态更新标记为 **Transition（过渡更新）**：
- **可中断**：渲染过渡状态期间，如果用户触发了高优先级交互（如继续打字、点击按钮），React 会立即中断当前过渡渲染，优先响应用户，再重新渲染最新状态。
- **保持旧界面**：配合 `Suspense` 或切换重组件时，可以保留当前页面直到新内容渲染就绪，避免白屏或闪烁。

#### 二、基本语法

```tsx
import { useTransition } from 'react';

const [isPending, startTransition] = useTransition();
```

- **参数**：无。
- **返回值**：
  - `isPending`（`boolean`）：是否存在正在进行的过渡更新，常用于展示轻量 Loading 或禁用按钮。
  - `startTransition(action)`（函数）：把传入回调内触发的状态更新标记为低优先级的过渡更新。

#### 三、常见使用场景

#### 1. 输入框过滤大列表（防止打字卡顿）

输入框绑定值必须同步、高优先级更新；大列表的过滤结果放进 `startTransition` 中低优先级更新。

```tsx
import { useState, useTransition } from 'react';

function SearchList({ items }: { items: string[] }) {
  const [query, setQuery] = useState('');
  const [filteredList, setFilteredList] = useState(items);
  const [isPending, startTransition] = useTransition();

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    const value = e.target.value;
    // 高优先级：立即更新输入框
    setQuery(value);

    // 低优先级：可被后续输入中断
    startTransition(() => {
      const nextList = items.filter((item) => item.includes(value));
      setFilteredList(nextList);
    });
  }

  return (
    <div>
      <input value={query} onChange={handleChange} placeholder="输入关键词..." />
      {isPending && <span>更新中...</span>}
      <ul>
        {filteredList.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

#### 2. 切换重型 Tab（不卡死页面切换）

点击包含大量渲染逻辑的 Tab 时，把切换状态放进 `startTransition`，用户在加载完成前仍可随时切回其他 Tab。

```tsx
import { useState, useTransition } from 'react';

function TabContainer() {
  const [tab, setTab] = useState('home');
  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab: string) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <div>
      <button onClick={() => selectTab('home')}>首页</button>
      <button onClick={() => selectTab('posts')}>
        文章列表 {isPending && '(加载中...)'}
      </button>
      <hr />
      {tab === 'home' && <HomeTab/>}
      {tab === 'posts' && <HeavyPostsTab/>}
    </div>
  );
}
```

#### 3. React 19 异步 Action（自动管理 Pending）

在 React 19 中，`startTransition` 支持传入 `async` 函数（称为 **Action**），异步执行期间 `isPending` 会自动保持为 `true`，无需手动维护 `loading` 状态。

```tsx
import { useState, useTransition } from 'react';

function UpdateProfile() {
  const [name, setName] = useState('');
  const [error, setError] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  function handleSubmit() {
    startTransition(async () => {
      const err = await updateNameApi(name);
      if (err) {
        setError(err);
        return;
      }
      // 成功后的后续逻辑
    });
  }

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={handleSubmit} disabled={isPending}>
        {isPending ? '保存中...' : '保存'}
      </button>
      {error && <p>{error}</p>}
    </div>
  );
}
```

#### 四、核心对比

#### 1. `useTransition` vs `useDeferredValue`

| 对比维度 | `useTransition` | `useDeferredValue` |
| --- | --- | --- |
| **作用对象** | 包裹**状态更新函数**（`setState`） | 包裹**值**（通常是接收的 `props` 或 `state`） |
| **适用场景** | 能直接控制 `setState` 调用位置 | 只能拿到值（如子组件接收父组件传入的 props） |
| **加载状态** | 自带 `isPending` 布尔值 | 需手动判断 `value !== deferredValue` |

#### 2. `useTransition` vs 防抖（Debounce）

- **防抖**：固定延迟触发（例如停手 300ms 后才执行），设备性能再好也要干等；且一旦开始渲染大数据，依然会阻塞主线程。
- **`useTransition`**：**无固定延迟**，立刻在后台开始渲染；一旦有更高优先级事件进入就立刻让出主线程，高性能设备上几乎无感，低性能设备上也能保证交互流畅。

#### 五、注意事项（踩坑点）

1. **不能用于受控输入框的值本身**：`setInputValue` 必须写在 `startTransition` 外面，否则输入会出现卡顿或丢字。
2. **`startTransition` 回调本身是同步执行的**：它只是在执行期间给内部的 `setState` 打上低优先级标记，函数体本身会立刻运行完毕。
3. **React 18 与 React 19 的异步差异**：
   - React 18 中，`startTransition` 内不能直接放异步逻辑（`setTimeout` / `await` 之后的 `setState` 不会生效）。
   - React 19 中虽然支持 `async` Action，但 `await` 之后如果还有需要标记为过渡的状态更新，仍需再包一层 `startTransition(() => setState(...))`。
4. **不要滥用**：`useTransition` 会触发两次渲染（一次更新 `isPending: true`，一次执行过渡渲染），普通的轻量状态更新不需要使用。
### UseDeferredValue

#### 一、概念与作用

`useDeferredValue` 是 React 18 引入的并发渲染 Hook，用于**延迟更新 UI 的某一部分**。

当某个状态频繁变化（如输入框打字），且依赖该状态的组件渲染开销很大时，直接渲染会导致页面卡顿。`useDeferredValue` 可以为你生成一个该值的**“延迟版本”**：
- **优先响应紧急更新**：当原始值变化时，React 会先用**旧的延迟值**完成一次快速渲染（保证输入框跟手），随后在后台用**新值**尝试重新渲染。
- **可中断**：如果后台渲染还没完成，原始值又变了，React 会直接放弃旧的后台渲染，转而用最新值重新开始。
- **保留旧界面**：配合 `Suspense` 使用时，数据加载期间会继续展示旧内容，避免界面突然闪烁回退到 `fallback`。

#### 二、基本语法

```tsx
import { useDeferredValue } from 'react';

const deferredValue = useDeferredValue(value, initialValue?);
```

- **参数**：
  - `value`：需要延迟的值（可以是任意类型，通常是原始值或组件外/memo 后的对象）。
  - `initialValue`（可选，React 19 新增）：组件**首次渲染**时使用的初始值。如果省略，首次渲染不会延迟，直接使用 `value`。
- **返回值**：
  - `deferredValue`：当前渲染周期对应的延迟值。首次渲染等于 `value`（或 `initialValue`）；后续更新时，会先返回旧值，待后台渲染完成后再更新为新值。

#### 三、常见使用场景

**1. 搜索输入 + 重型列表渲染（配合 `React.memo`）**

输入框绑定实时值 `query`，耗时列表组件接收延迟值 `deferredQuery`。

```tsx
import { useState, useDeferredValue, memo } from 'react';

// 必须用 memo 包裹：否则父组件每次更新 query 时，子组件依然会跟着同步重渲染
const HeavyList = memo(function HeavyList({ text }: { text: string }) {
  const items = [];
  for (let i = 0; i < 10000; i++) {
    items.push(<li key={i}>结果：{text} - {i}</li>);
  }
  return <ul>{items}</ul>;
});

function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);

  // 通过对比实时值与延迟值，判断当前是否处于“展示旧内容”的状态
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="输入关键词..."
      />
      <div style={{ opacity: isStale ? 0.5 : 1, transition: 'opacity 0.2s' }}>
        <HeavyList text="{deferredQuery}"/>
      </div>
    </div>
  );
}
```

**2. 配合 `Suspense` 保留旧内容**

当搜索词变化触发 `Suspense` 数据请求时，把 `deferredQuery` 传给查询组件。新数据返回前，页面会继续展示上一次的结果，而不是立刻切回 `Loading...` 骨架屏。

```tsx
import { Suspense, useState, useDeferredValue } from 'react';

function App() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <Suspense fallback={<p>首次加载中...</p>}>
        <div style={{ opacity: isStale ? 0.5 : 1 }}>
          <SearchResults query="{deferredQuery}"/>
        </div>
      </Suspense>
    </div>
  );
}
```

#### 四、核心对比

**1. `useDeferredValue` vs `useTransition`**

| 对比维度 | `useDeferredValue` | `useTransition` |
| --- | --- | --- |
| **控制对象** | 包裹**某个值**（`props` 或 `state`） | 包裹**触发更新的函数**（`setState`） |
| **适用场景** | 无法修改状态更新代码（如值来自父组件 `props` 或第三方库） | 能直接控制 `setState` 的调用处 |
| **加载状态** | 无内置状态，需手动判断 `value !== deferredValue` | 自带 `isPending` 布尔值 |

**2. `useDeferredValue` vs 防抖（Debounce）/ 节流（Throttle）**

- **防抖 / 节流**：依赖固定时间间隔（如 300ms），高性能设备也要白白等待；且主要用于**减少网络请求次数**，无法解决大列表渲染本身阻塞主线程的问题。
- **`useDeferredValue`**：**无固定延迟**，完全由设备性能决定，快设备几乎无感，慢设备可随时中断渲染保证交互流畅；但它**不会减少网络请求**（只优化渲染调度）。

#### 五、注意事项（踩坑点）

1. **必须配合 `React.memo` 才有性能优化效果**：如果渲染耗时的子组件没有用 `memo` 包裹，父组件在 `query` 变化时依然会触发子组件同步重渲染，`useDeferredValue` 就失去了意义。
2. **传入的值最好是原始值，或在渲染外创建的对象**：如果在渲染函数内部每次都新创建一个对象传给 `useDeferredValue({ query })`，每次引用都不同，会导致不必要的后台重复渲染。
3. **不等于防抖请求**：如果子组件里在 `useEffect` 中发请求，快速输入时 `useDeferredValue` 并不会像防抖那样合并请求，减少接口频率仍需使用防抖。
4. **注意 `isStale` 视觉反馈**：因为界面会短暂保留旧数据，通常建议用 `value !== deferredValue` 给列表加一点半透明效果，提示用户新内容正在更新中。
### UseEffect

#### 一、核心心智模型：纯函数、副作用与“同步”

在写 `useEffect` 之前，先建立两个底层认知：

1. **纯函数 vs 副作用函数**
   - **纯函数**：相同输入永远得到相同输出，不对外界产生任何影响。React 的组件渲染过程（计算 JSX）必须是纯的。
   - **副作用**：与 React 渲染之外的外部世界产生交互的行为，例如：网络请求、操作真实 DOM、定时器、绑定全局事件、WebSocket 订阅。
2. **不要只把 `useEffect` 当生命周期**
   - 过去常把 `useEffect` 类比为挂载/更新/卸载，但 React 官方更推荐的心智模型是：**与外部系统保持同步**。
   - 每次渲染都有属于它自己的 `props`、`state` 和 `Effect`。`useEffect` 做的事情是：**当依赖的数据变了，先断开旧的同步（执行清理函数），再建立新的同步（执行 setup）**。

#### 二、语法与执行流程

```tsx
import { useEffect } from 'react';

useEffect(() => {
  // 1. setup：建立同步（发请求、绑事件、开定时器）

  return () => {
    // 2. cleanup（可选）：断开同步（取消请求、解绑事件、清定时器）
  };
}, [dep1, dep2]); // 3. dependencies（可选）：依赖项数组
```

**三种依赖项的行为差异：**

| 依赖项写法 | 执行时机 | 适用场景 |
| --- | --- | --- |
| **不传** | 每次组件渲染完成后都执行 | 极少使用，容易引发性能问题或死循环 |
| **空数组 `[]`** | 仅在首次挂载后执行一次，卸载时清理 | 初始化数据、全局事件监听（如 `window.resize`） |
| **指定依赖 `[a, b]`** | 首次挂载执行 + 每次 `a` 或 `b` 变化后执行 | 根据参数变化重新拉取数据、同步外部状态 |

**真实的执行顺序（重点）：**
1. 组件渲染并把 DOM **绘制到屏幕上之后**，`useEffect` 才会异步执行（因此不会阻塞浏览器首屏绘制）。
2. 当依赖变化触发重渲染时：先渲染新 UI -> **执行上一次 Effect 返回的 `cleanup`** -> **执行本次的新 `setup`**。
3. 组件卸载时：执行最后一次的 `cleanup`。

#### 三、实战高频场景

**1. 数据请求（带竞态条件处理）**

快速切换 `userId` 时，前一个请求可能比后一个请求晚返回，导致页面显示旧数据。利用清理函数配合 `AbortController`（或布尔标记 `ignore`）可以彻底解决竞态问题：

```tsx
import { useEffect, useState } from 'react';

function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUser() {
      try {
        const res = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        const data = await res.json();
        setUser(data);
      } catch (err: any) {
        if (err.name !== 'AbortError') console.error(err);
      }
    }

    fetchUser();

    // userId 变化或组件卸载时，直接取消未完成的旧请求
    return () => controller.abort();
  }, [userId]);

  return <div>{user ? user.name : '加载中...'}</div>;
}
```

**2. 订阅外部事件与定时器**

凡是“开启”或“绑定”的资源，都必须在清理函数中成对“关闭”或“解绑”，防止内存泄漏：

```tsx
useEffect(() => {
  const handleResize = () => console.log(window.innerWidth);
  window.addEventListener('resize', handleResize);

  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

#### 四、反模式：什么时候**不需要** `useEffect`？

滥用 `useEffect` 是 React 开发中最常见的问题，以下两种情况**绝对不要用**：

1. **根据现有 `props` 或 `state` 派生计算新数据**
   - ❌ 错误：在 `useEffect` 里监听 `firstName` 和 `lastName`，然后 `setFullName`。这会多触发一次无意义的渲染。
   - ✅ 正确：直接在渲染期间计算 `const fullName = firstName + ' ' + lastName;`。
2. **处理用户的交互事件**
   - ❌ 错误：点击提交按钮先 `setSubmitted(true)`，再在 `useEffect` 里监听 `submitted` 去发 POST 请求。
   - ✅ 正确：直接把发请求的逻辑写在按钮的 `onClick` / `onSubmit` 事件处理函数里。

> **判断口诀**：如果是因为**用户点了某个东西**触发的逻辑，放事件处理函数；如果是因为**组件显示在屏幕上**需要和外部保持同步，才放 `useEffect`。

#### 五、常见踩坑点

1. **严格模式（`<StrictMode>`）下执行两次**：开发环境下 React 会故意执行 `挂载 -> 清理 -> 再挂载`，专门用来暴露你漏写清理函数的 Bug，生产环境不会执行两次。
2. **不能直接把 `async` 写在 `useEffect` 回调上**：`useEffect(async () => ...)` 会返回 `Promise`，而 React 要求返回值只能是清理函数或 `undefined`。必须在内部定义 `async` 函数再调用。
3. **警惕对象/函数作为依赖导致的死循环**：每次渲染在组件内部新创建的对象 `{}` 或函数 `() => {}`，引用地址都会变。如果放进依赖数组，会导致 `useEffect` 每次渲染都重跑；如果里面又调用了 `setState`，就会直接死循环。
4. **不要对依赖数组撒谎**：`setup` 里用到了哪些响应式值，就老老实实放进依赖数组。如果因为放进去导致频繁触发，应该用 `useCallback` / `useMemo`、函数式更新 `setCount(c => c + 1)`，或把静态常量移到组件外部来解决，而不是删掉依赖项。
### UseLayoutEffect

#### 一、核心概念：它是什么？解决什么问题？

`useLayoutEffect` 是 `useEffect` 的一个特殊版本，两者的 API 签名完全一致，**唯一且最核心的区别在于执行时机**：

- `useEffect`：在浏览器**完成画面绘制之后**异步执行。
- `useLayoutEffect`：在 React 完成 DOM 更新之后、**浏览器真正把画面绘制到屏幕之前**同步执行。

**它主要解决什么问题？—— 消除界面闪烁（Flicker）**
如果你需要在组件渲染后读取真实 DOM 的尺寸或位置（例如 `getBoundingClientRect()`），并根据测量结果立刻修改位置或样式：
- 用 `useEffect`：浏览器会先画一次“旧位置”，紧接着 `useEffect` 改状态重渲染，再画一次“新位置”，肉眼会看到明显的**画面跳动/闪烁**。
- 用 `useLayoutEffect`：测量和重渲染都在浏览器绘制前同步完成，浏览器最终只会画一次“正确位置”，用户完全看不到闪烁。

#### 二、基本语法与执行流程

```tsx
import { useLayoutEffect } from 'react';

useLayoutEffect(() => {
  // setup：DOM 已更新，但浏览器尚未绘制
  return () => {
    // cleanup：清理逻辑
  };
}, [dep1, dep2]);
```

**浏览器渲染流水线中的位置：**
1. 状态变化，React 执行组件函数计算新的 JSX。
2. React 将变更提交到真实 DOM。
3. **执行 `useLayoutEffect`（同步阻塞）**。如果这里面触发了 `setState`，React 会立刻同步完成新一轮渲染和 DOM 更新。
4. **浏览器将最终的 DOM 绘制到屏幕上**（用户看到画面）。
5. 执行 `useEffect`（异步不阻塞）。

#### 三、典型使用场景

**动态测量 DOM 并调整位置（如 Tooltip / Popover 防溢出）**

假设一个提示框默认显示在目标元素上方，但如果上方空间不够，就需要立刻翻转到下方：

```tsx
import { useState, useRef, useLayoutEffect } from 'react';

function Tooltip({ targetRect, children }: { targetRect: DOMRect; children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const [tooltipHeight, setTooltipHeight] = useState(0);

  // 在浏览器绘制前同步测量真实高度
  useLayoutEffect(() => {
    if (ref.current) {
      const { height } = ref.current.getBoundingClientRect();
      setTooltipHeight(height);
    }
  }, []);

  // 根据测量出的高度决定放上面还是放下面
  let tooltipY = targetRect.top - tooltipHeight;
  if (tooltipY < 0) {
    // 上方空间不足，翻转到目标元素下方
    tooltipY = targetRect.bottom;
  }

  return (
    <div
      ref={ref}
      style={{
        position: 'fixed',
        left: targetRect.left,
        top: tooltipY,
      }}
    >
      {children}
    </div>
  );
}
```

#### 四、核心对比：`useLayoutEffect` vs `useEffect`

| 对比维度 | `useLayoutEffect` | `useEffect` |
| --- | --- | --- |
| **执行时机** | DOM 更新后、**浏览器绘制前** | DOM 更新后、**浏览器绘制后** |
| **执行方式** | **同步**执行（会阻塞浏览器绘制） | **异步**执行（不阻塞浏览器绘制） |
| **性能影响** | 内部耗时过长会导致页面掉帧、白屏变久 | 性能友好，不影响首屏展示速度 |
| **适用场景** | 读取 DOM 布局并同步修改样式、防动画/弹窗闪烁 | 网络请求、事件监听、定时器、埋点等绝大多数副作用 |

#### 五、注意事项（踩坑点）

1. **优先使用 `useEffect`**：官方明确建议，99% 的场景都应该先写 `useEffect`。只有当你**亲眼看到界面因为布局计算产生了闪烁**时，再把 `useEffect` 换成 `useLayoutEffect`。
2. **严禁在里面写耗时逻辑或发网络请求**：因为它是同步阻塞渲染的，如果在里面做复杂计算，会直接卡住整个页面的绘制。
3. **SSR（服务端渲染）报错警告**：在 Next.js 等服务端渲染框架中，服务端没有浏览器环境和真实 DOM，直接使用 `useLayoutEffect` 会在控制台报警告。常见解法：
   - 尽量改用 `useEffect`；
   - 或者通过状态判断仅在客户端挂载后再渲染该组件。
### UseRef

#### 一、核心概念：它是什么？解决什么问题？

`useRef` 是 React 提供的一个用于**引用不需要参与渲染的值**的 Hook。它返回一个在整个组件生命周期内都保持不变的可变对象：`{ current: initialValue }`。

它主要具备两个核心特性：
1. **跨渲染持久化**：组件重新渲染时，普通局部变量（`let a = 0`）会被重新初始化，而 `useRef` 里的 `current` 值会一直保留。
2. **修改不触发重渲染**：直接修改 `ref.current = xxx` 不会像 `setState` 那样触发组件重新渲染。

因此，它最核心的两大用途是：
- **直接操作真实 DOM 元素**（如聚焦输入框、滚动条定位、测量尺寸）。
- **保存不需要展示在 UI 上的可变数据**（如定时器 ID、WebSocket 实例、上一次的 state 值）。

#### 二、基本语法

```tsx
import { useRef } from 'react';

const ref = useRef(initialValue);
```

- **参数**：`initialValue` 是 `ref.current` 的初始值，只在组件**首次渲染**时生效，后续渲染会被忽略。
- **返回值**：一个只有一个属性的对象 `{ current: initialValue }`。

**TypeScript 常用类型写法：**
```tsx
// 1. 绑定 DOM 元素（初始值必须传 null）
const inputRef = useRef<HTMLInputElement>(null);

// 2. 保存可变数据（如定时器 ID）
const timerRef = useRef<number | null>(null);
```

#### 三、常见使用场景

**1. 操作真实 DOM（以聚焦输入框为例）**

把 `ref` 对象传给 JSX 标签的 `ref` 属性，React 会在 DOM 挂载后自动把真实 DOM 节点赋值给 `ref.current`，卸载时重置为 `null`。

```tsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleFocus() {
    // 直接调用原生 DOM 方法
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} placeholder="点击按钮聚焦" />
      <button onClick={handleFocus}>聚焦输入框</button>
    </div>
  );
}
```

**2. 保存跨渲染的可变数据（以秒表定时器为例）**

定时器 ID 不需要显示在页面上，放进 `useState` 会造成多余渲染，放进普通变量会在每次重渲染时丢失，放进 `useRef` 是最标准的解法：

```tsx
import { useState, useRef } from 'react';

function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const timerRef = useRef<number | null>(null);

  function handleStart() {
    if (timerRef.current !== null) return;
    timerRef.current = window.setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);
  }

  function handleStop() {
    if (timerRef.current !== null) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  }

  return (
    <div>
      <p>已计时：{seconds} 秒</p>
      <button onClick={handleStart}>开始</button>
      <button onClick={handleStop}>暂停</button>
    </div>
  );
}
```

#### 四、核心对比：`useRef` vs `useState` vs 普通变量

| 对比维度 | `useRef` | `useState` | 普通局部变量（`let`） |
| --- | --- | --- | --- |
| **跨渲染保留值** | ✅ 保留 | ✅ 保留 | ❌ 每次渲染重置 |
| **修改是否触发重渲染** | ❌ 不触发 | ✅ 触发 | ❌ 不触发 |
| **修改方式** | 同步直接修改 `ref.current = x` | 异步调度 `setState(x)` | 同步直接修改 |
| **适用场景** | DOM 引用、定时器 ID、缓存非 UI 数据 | 需要在页面上展示和更新的数据 | 仅在当次渲染中使用的临时计算值 |

#### 五、为什么用 `useRef` 而不是 `document.getElementById`？

两者获取到的**底层都是同一个原生 DOM 节点**，没有任何功能区别，但 React 中必须优先使用 `useRef`，原因如下：

1. **组件复用不冲突（最核心）**：
   - 如果一个组件在页面上渲染了 3 次，写死 `id="my-input"` 会导致全局 ID 重复，`document.getElementById` 永远只能拿到第一个。
   - `useRef` 是**组件实例级别的局部引用**，渲染 3 个组件就会各自独立维护自己的 `ref`，互不干扰。
2. **与 React 生命周期自动同步**：
   - React 会在 DOM 挂载后自动把节点赋给 `ref.current`，并在组件卸载时自动重置为 `null`，避免操作到已经销毁的“僵尸节点”。
3. **性能更好**：
   - `document.querySelector` 需要遍历整棵 DOM 树去查找；`useRef` 是直接持有对象引用，无需查找。
4. **跨端与 SSR 兼容**：
   - 在服务端渲染（Next.js）或 React Native 环境中根本不存在全局的 `document` 对象，直接调用会报错，而 `useRef` 是框架原生支持的。

#### 六、拓展对比：React `useRef` vs Vue 3 `ref`

虽然名字里都有 `ref`，且都能用来绑定 DOM，但两者在**数据响应式**上的定位完全不同：

| 对比维度 | React `useRef` | Vue 3 `ref` |
| --- | --- | --- |
| **是否具备响应式** | ❌ **非响应式**，修改 `.current` **不会**触发视图更新 | ✅ **响应式**，修改 `.value` **会**自动触发视图更新 |
| **访问属性** | 始终通过 `xxx.current` 读写 | JS 中通过 `xxx.value` 读写，模板 `<template>` 中自动解包 |
| **核心定位** | 仅用于**操作 DOM** 或 **保存不参与渲染的变量**（视图更新靠 `useState`） | 身兼两职：既用于**定义响应式状态**（等价于 React 的 `useState`），也用于**绑定 DOM**（Vue 3.5+ 推荐用 `useTemplateRef` 区分） |
| **DOM 绑定写法** | `<input ref={inputRef} />` | `<input ref="inputRef" />`（变量名需与字符串一致） |

> **一句话区分**：Vue 的 `ref` 约等于 React 的 **`useState` + `useRef`**；而在 React 里，想更新画面用 `useState`，不想更新画面只存引用才用 `useRef`。

#### 七、注意事项（踩坑点）

1. **不要在渲染期间读写 `ref.current`**：
   - 组件渲染过程必须是纯函数。如果在渲染逻辑中直接写 `ref.current = ref.current + 1` 或把 `ref.current` 直接渲染到 JSX 里，会导致界面展示不可预测。
   - **正确做法**：只在**事件处理函数**或 **`useEffect` / `useLayoutEffect`** 中读写 `ref.current`。
2. **不要把需要更新 UI 的数据只放在 `useRef` 里**：
   - 改了 `ref.current` 视图不会变。只要这个值需要反映在屏幕上，就必须用 `useState`。
3. **给子组件传递 `ref`（React 18 vs React 19）**：
   - **React 18 及之前**：不能直接给自定义函数组件传 `ref`，子组件必须用 `forwardRef` 包裹。
   - **React 19**：函数组件可以直接把 `ref` 当作普通 `props` 接收（`function MyInput({ ref }) { ... }`），不再需要 `forwardRef`。
4. **避免在初始值里直接执行耗时函数**：
   - `useRef(createExpensiveObj())` 虽然只用一次返回值，但每次组件重渲染时 `createExpensiveObj()` 依然会被执行一遍。如果初始化开销大，可以先传 `null`，再在需要时懒初始化。
### UseImperativeHandle

#### 一、核心概念：它是什么？解决什么问题？

`useImperativeHandle` 是 React 提供的一个用于**自定义暴露给父组件的 `ref` 内容**的 Hook。

可以简单理解为：

```text
父组件创建遥控器
        ↓
把遥控器交给子组件
        ↓
子组件决定遥控器有哪些按钮
        ↓
父组件按下遥控器按钮
        ↓
子组件执行内部真正的操作
```

对应关系：

- `useRef`：保存遥控器
- `<Child ref={childRef}>`：把遥控器交给子组件
- `useImperativeHandle`：给遥控器安装按钮
- `childRef.current?.plus()`：按下遥控器上的按钮

它的作用是**收权与封装**：子组件可以选择只暴露几个方法，而不是让父组件直接操作子组件内部的 DOM 或状态。

#### 二、基本语法与箭头函数返回对象

```tsx
useImperativeHandle(ref, createHandle, dependencies);
```

- **`ref`**：父组件传给子组件的 `ref`
- **`createHandle`**：创建暴露对象的函数
- **`dependencies`**：可选依赖项数组（依赖项发生变化时，暴露对象会重新生成）

```tsx
useImperativeHandle(
  ref,
  () => ({
    plus,
    subTract,
  }),
  [plus, subTract],
);
```

**箭头函数返回对象的两种等价写法：**

- 手动写 `return`（最直观，不易混淆）：
  ```tsx
  useImperativeHandle(ref, () => {
    return {
      plus,
      subTract,
    };
  });
  ```
- 省略 `return`（隐式返回表达式）：
  ```tsx
  useImperativeHandle(ref, () => ({
    plus,
    subTract,
  }));
  ```

规则对照：
- `() => { ... }`：花括号是函数执行区块
- `() => (...)`：小括号里是被返回的表达式
- `() => ({ ... })`：小括号里是一个对象表达式（如 `() => 123` 等价于 `() => { return 123; }`）

#### 三、React 19 与 React 18 写法差异

**1. React 19**

可以直接从 props 接收 `ref`：

```tsx
function Child({ ref }: { ref: React.Ref<ChildHandle> }) {
  useImperativeHandle(ref, () => ({
    plus,
    subTract,
  }));
}
```

**2. React 18 及更早版本**

需要使用 `forwardRef`：

```tsx
import { forwardRef, useImperativeHandle } from "react";

const Child = forwardRef<ChildHandle>((props, ref) => {
  useImperativeHandle(ref, () => ({
    plus,
    subTract,
  }));

  return <div>子组件</div>;
});
```

#### 四、完整计数器示例与 TypeScript 类型拆解

**定义遥控器功能（`plus` 增加、`subTract` 减少）：**

```tsx
interface ChildHandle {
  plus: () => void;
  subTract: () => void;
}
```

**父组件：**

```tsx
import { useRef } from "react";

function Father() {
  // 创建遥控器
  const childRef = useRef<ChildHandle>(null);

  return (
    <>
      <h2>父组件</h2>

      {/* 点击时读取遥控器并调用子组件方法 */}
      <button onClick={() => childRef.current?.plus()}>
        父组件让子组件加一
      </button>

      <button onClick={() => childRef.current?.subTract()}>
        父组件让子组件减一
      </button>

      {/* 把遥控器交给子组件 */}
      <Child ref="{childRef}"/>
    </>
  );
}
```

**子组件：**

```tsx
import { useImperativeHandle, useState } from "react";

function Child({ ref }: { ref: React.Ref<ChildHandle> }) {
  const [count, setCount] = useState(0);

  const plus = () => {
    setCount((oldCount) => oldCount + 1);
  };

  const subTract = () => {
    setCount((oldCount) => oldCount - 1);
  };

  // 给父组件传来的遥控器安装按钮
  useImperativeHandle(ref, () => {
    return {
      plus,
      subTract,
    };
  });

  return (
    <div>
      <h2>子组件</h2>

      {/* 直接绑定现成函数 */}
      <button onClick={plus}>子组件加一</button>

      <h3>{count}</h3>

      <button onClick={subTract}>子组件减一</button>
    </div>
  );
}
```

**执行链路与 TypeScript 类型拆解：**

```text
父组件创建遥控器 → 交给子组件 → 子组件安装按钮 → 父组件点击 → 子组件执行内部方法
```

- `{ ref }`：解构 props，等价于 `props.ref`。
- `: { ref: React.Ref<ChildHandle> }`：约束参数对象必须包含 `ref`，且其承载的数据符合 `ChildHandle`。
- `useRef<ChildHandle>(null)`：初始无遥控器对象；就绪后 `childRef.current` 具备方法拼写、参数、返回值提示，未暴露方法不可调用。

#### 五、事件绑定规则、更新机制与生命周期坑点

**1. 事件绑定规则（区分函数本身与调用）**

| 写法 | 行为与适用场景 | 评价 |
| --- | --- | --- |
| `onClick={plus}` | 渲染时绑定函数，点击时调用 `plus()`；适合无参、无额外判断的现成函数 | ✅ 推荐 |
| `onClick={() => childRef.current?.plus()}` | 渲染时绑定箭头函数，点击时判空并调用；适合遥控器、传参（如 `() => deleteItem(10)`）、额外逻辑 | ✅ 推荐 |
| `onClick={plus()}` | 渲染时立刻执行 `plus()`，不是点击触发 | ❌ 错误 |
| `onClick={() => plus}` | 点击时只返回函数引用，没有执行 | ❌ 易混错误 |
| `onClick={childRef.current?.plus}` | 渲染时读取一次遥控器，首屏可能为 `null` | ⚠️ 不推荐 |

**2. 数字连续更新问题**

快速连续操作时，直接 `setCount(count + 1)` / `setCount(count - 1)` 可能读到过期数字；应使用函数式更新：

```tsx
const plus = () => {
  setCount((oldCount) => oldCount + 1);
};

const subTract = () => {
  setCount((oldCount) => oldCount - 1);
};
```

**3. 重新渲染 vs 重新挂载**

- **重新渲染**：父组件重绘时，若子组件位置与类型不变，`count` 保留当前值，`useState(0)` 的 `0` 只在首次挂载生效。
- **重新挂载**：条件移除后重建、组件类型变化或 React 无法识别原位置时，子组件重建，`count` 会回到 `0`（这通常是重新挂载导致，不是 `useRef` 清空）。

#### 六、使用边界与 Vue 3 对比

**适合 vs 不适合：**

- **适合**：聚焦输入框、清空表单、滚动到指定位置、播放/暂停视频、重置表单内部状态、调用第三方组件方法、父组件执行子组件无法直接表达的操作。
- **不适合**：单纯传数据、控制显隐状态（优先 `<Modal open={isOpen} />` 而非 `childRef.current?.openModal()`）、启用/禁用组件、仅随外部值渲染。

**Vue 3 `defineExpose` 对比：**

| 对比维度 | React `useImperativeHandle` | Vue 3 `defineExpose` |
| --- | --- | --- |
| **暴露内部属性** | `useImperativeHandle` | `defineExpose` |
| **子组件默认暴露程度** | 默认不暴露 | 默认不暴露 |
| **父组件保存引用** | `useRef` | 模板 Ref |
| **父组件调用** | `childRef.current?.myMethod()` | `childRef.value?.myMethod()` |
| **暴露内容** | 方法和只读对象 | 暴露属性和方法 |
| **类型约束** | `useRef<ChildHandle>(null)` | TypeScript 组件类型约束 |
| **更新机制** | 手动通过依赖项更新句柄 | 根据响应式系统自动更新 |

#### 七、注意事项清单

1. 不要过度使用 `ref`，优先使用 `props` 和声明式数据流。
2. 暴露时只提供必要方法，不要暴露真实 DOM 或内部状态。
3. 使用函数式更新避免旧值问题。
4. 添加依赖项避免闭包拿到旧值。
5. 使用 TypeScript 定义暴露句柄。
6. 父组件调用遥控器时优先使用箭头函数。
7. 区分组件重新渲染和组件重新挂载。
8. 区分函数本身（`plus`）与函数调用（`plus()`）。
### UseContext

#### 一、核心概念：它是什么？解决什么问题？

`useContext` 是 React 提供的**跨层级共享数据**的 Hook。

平时父组件给孙组件传数据，必须一层一层通过 `props` 往下递（俗称 **prop drilling / 属性透传**），中间的父组件明明不用这个数据，也得当“二传手”。

用 `useContext` 之后，可以直接建立一条“广播通道”：

```text
爷爷组件（创建并广播 Context）
        ↓  跳过中间层手动传 props
父亲组件（可直接 useContext 读取/修改）
        ↓
孙子组件（可直接 useContext 读取/修改）
```

对应关系：

- `createContext`：创建频道
- `<ThemeContext value={...}>`（React 19）/ `<ThemeContext.Provider value={...}>`（React 18）：发射信号，提供数据
- `useContext(ThemeContext)`：打开收音机，读取并订阅数据

#### 二、基本语法与 React 18 / 19 写法差异

```tsx
import { createContext, useContext } from 'react';

// 1. 创建 Context（通常在组件外部创建）
const ThemeContext = createContext(defaultValue);

// 2. 在上层组件提供数据
// React 19 新写法（推荐）：
<ThemeContext value={{ theme, setTheme }}>
  <Father />
</ThemeContext>

// React 18 及之前写法：
<ThemeContext.Provider value={{ theme, setTheme }}>
  <Father />
</ThemeContext.Provider>

// 3. 在任意后代组件读取数据
const themeContext = useContext(ThemeContext);
```

- **参数**：`createContext` 返回的 Context 对象本身（不是里面的 `value`）。
- **返回值**：距离当前组件最近的**上层** Provider 提供的 `value`；如果外层没有包裹 Provider，则返回 `createContext(defaultValue)` 里的默认值。
- **自动更新**：一旦 Provider 的 `value` 发生变化，所有调用了 `useContext(ThemeContext)` 的后代组件都会自动重新渲染。

> **补充（React 19）**：除了 `useContext`，React 19 还新增了 `use(ThemeContext)`，效果类似，但 `use()` 可以在 `if` / 循环等条件语句里调用，而 `useContext` 必须遵循 Hook 规则写在组件顶层。

#### 三、完整主题切换示例（本次练习代码）

通过 `ThemeContext` 同时共享当前主题色 `theme` 和修改函数 `setTheme`，让父组件和孙组件都能直接读取并切换背景色：

```tsx
import React, { useState, useContext } from "react";

interface ThemeContextType {
  theme: string;
  setTheme: (theme: string) => void;
}

// 初始值先用类型断言占位（前提是确保使用处都被 Provider 包裹）
const ThemeContext = React.createContext<ThemeContextType>(
  {} as ThemeContextType,
);

const UseContextDemo = () => {
  const [theme, setTheme] = useState("lightblue");
  return (
    <>
      <h1>UseContextDemo</h1>
      <hr />
      {/* React 19 可直接用 <ThemeContext value={...}> */}
      <ThemeContext value={{ theme, setTheme }}>
        <Father />
      </ThemeContext>
    </>
  );
};

const Child = () => {
  const themeContext = useContext(ThemeContext);
  const style: React.CSSProperties = {
    width: "200px",
    height: "200px",
    border: "1px solid #000",
    borderRadius: "6px",
    textAlign: "center",
    lineHeight: "200px",
    backgroundColor: themeContext.theme,
    marginBottom: "20px",
  };
  return (
    <>
      <div style={style}>
        我是孙组件
        <button
          onClick={() =>
            themeContext.setTheme(
              themeContext.theme === "lightblue" ? "darkgray" : "lightblue",
            )
          }
        >
          切换
        </button>
      </div>
    </>
  );
};

const Father = () => {
  const themeContext = useContext(ThemeContext);
  const style: React.CSSProperties = {
    width: "200px",
    height: "200px",
    border: "1px solid #000",
    borderRadius: "6px",
    textAlign: "center",
    lineHeight: "200px",
    backgroundColor: themeContext.theme,
    marginBottom: "20px",
  };
  return (
    <>
      <div style={style}>
        我是父组件
        <button
          onClick={() =>
            themeContext.setTheme(
              themeContext.theme === "lightblue" ? "darkgray" : "lightblue",
            )
          }
        >
          切换
        </button>
      </div>

      <Child />
    </>
  );
};

export default UseContextDemo;
```

**执行链路：**

```text
点击任意“切换”按钮
        ↓
调用 themeContext.setTheme(...)
        ↓
更新 UseContextDemo 里的 theme 状态
        ↓
ThemeContext 的 value 变化
        ↓
Father 和 Child 同时重新渲染，背景色同步切换
```

#### 四、本次练习踩坑：为什么 `style` 里写 `textAlign: "center"` 会报错？

如果在组件里直接这样写：

```tsx
const style = {
  width: "200px",
  textAlign: "center",
};
return <div style={style}>我是孙组件</div>; // ❌ ts(2322)
```

**推断过程（TypeScript 类型拓宽）：**
1. `const style = { ... }` 单独定义且**没标类型**，虽然用了 `const`，但对象属性依然可变，TS 会把 `"center"` **拓宽成 `string`**。
2. 传给 `<div style={style}>` 时，React 要求 `style` 符合 `React.CSSProperties`，而 `textAlign` 只允许固定字面量联合类型（`"left" | "center" | "right" | ...`），不接受任意 `string`。
3. 同时没标类型时，属性名拼写错误（如 `broder`、`borerRadius`）也不会在定义处立刻报错。

**三种解决方式：**
- **推荐**：显式标注类型 `const style: React.CSSProperties = { ... }`（既防类型拓宽，又能抓拼写错误）。
- 给单个属性加断言：`textAlign: "center" as const`。
- 直接内联写在 JSX 上：`<div style={{ textAlign: "center" }}>`（触发上下文类型推断）。

#### 五、拓展对比：React `useContext` vs Vue 3 `provide / inject`

| 对比维度 | React `useContext` | Vue 3 `provide / inject` |
| --- | --- | --- |
| **提供数据** | `<Ctx value={...}>` / `<Ctx.Provider value={...}>` | `provide('key', value)` |
| **读取数据** | `useContext(Ctx)` | `inject('key', defaultValue)` |
| **修改共享数据** | 通常连同 `setState` 函数一起放进 `value` | 传入响应式 `ref` / `reactive` 或修改方法 |
| **嵌套覆盖** | 内层 Provider 会覆盖外层 Provider（就近原则） | 子组件再次 `provide` 同名 key 会覆盖上层 |
| **类型安全** | 依赖 `createContext<T>(...)` 泛型约束 | 配合 `InjectionKey<T>` 实现类型推导 |

#### 六、注意事项（踩坑清单）

1. **必须在 Provider 内部消费**：`useContext` 只能读取**组件树上层**的 Provider；如果放在同一层或外层，只能拿到 `createContext` 的默认值。
2. **`{} as ThemeContextType` 的风险**：这种断言只是骗过 TS 编译器。如果某个组件忘了包在 `<ThemeContext>` 里，运行时调用 `themeContext.setTheme()` 会直接报错（`undefined is not a function`）。更严谨的做法是默认值传 `null`，再配合自定义 Hook 判空报错。
3. **就近原则（嵌套覆盖）**：如果外层和内层同时包了同一个 `ThemeContext`，组件会拿到**离自己最近的那一层** `value`。
4. **性能注意（`value` 引用变化）**：`<ThemeContext value={{ theme, setTheme }}>` 每次父组件重渲染都会创建新对象，导致所有消费该 Context 的子组件都跟着重渲染。项目变大后，可以用 `useMemo` 包裹 `value`，或把高频变化和低频变化的数据拆成多个 Context。
5. **不要把所有状态都塞进 Context**：简单的父子传值依然优先用 `props`；只有**主题、当前登录用户、语言设置、全局配置**这类真正需要跨多层共享的数据才用 `useContext`。
6. **区分 React 18 / 19**：React 19 可以直接写 `<ThemeContext value={...}>`；如果团队项目还是 React 18，必须写 `<ThemeContext.Provider value={...}>`。
### UseMemo & React.memo

#### 一、核心概念：它们分别缓存什么？

在 React 中，只要父组件的状态发生变化重新渲染，**默认会连带执行组件内部的全部计算，并重新渲染所有子组件**（哪怕相关数据根本没变）。

`React.memo` 和 `useMemo` 就是用来做**跳过多余工作**的两个性能优化工具：

| 工具 | 缓存对象 | 一句话理解 |
| --- | --- | --- |
| **`React.memo`** | **整个组件** | 只要传入的 `props` 没变，就跳过子组件重新渲染 |
| **`useMemo`** | **计算结果（值）** | 只要依赖项没变，就复用上次算好的值，不重跑计算函数 |

#### 二、基本语法

**1. `React.memo`（包裹组件）**

```tsx
import React from 'react';

// 默认会对新旧 props 做浅比较（Object.is）
const UserCard = React.memo((props: { user: User }) => {
  return <div>{props.user.name}</div>;
});
```

- **可选第二参数**：`React.memo(Component, (prevProps, nextProps) => boolean)`，自定义比较函数（返回 `true` 表示相同、跳过渲染；返回 `false` 表示需要重新渲染）。

**2. `useMemo`（缓存计算结果）**

```tsx
import { useMemo } from 'react';

const total = useMemo(() => {
  // 只有依赖项 goods 变化时，才会重新执行这里的计算
  return goods.reduce((sum, item) => sum + item.price * item.count, 0);
}, [goods]);
```

- **参数**：
  - `calculateValue`：无参纯计算函数，返回要缓存的值。
  - `dependencies`：依赖项数组；任意一项变化时重新计算。
- **返回值**：计算函数的返回值（首次渲染执行一次，后续依赖不变直接返回缓存值）。

#### 三、完整示例（本次练习代码）

包含两个对照场景：
1. **`Father` + `UserCard`（`React.memo`）**：输入框 `value` 变化时，由于 `user` 没变，`UserCard` 不会重新渲染；点击“修改user”创建新对象后，`UserCard` 才会重新渲染。
2. **`App` 购物车总价（`useMemo`）**：输入搜索词 `search` 触发父组件重渲染时，由于 `goods` 没变，`total` 不会重新计算（控制台不会打印 `"total"`）；只有点 `+` / `-` 改数量时才会重新计算。

> 注：示例中已将个人地址、手机号替换为占位信息。

```tsx
import React, { useState, useMemo } from "react";

function UseMemoDemo() {
  return (
    <>
      <h1>useMemoDemo</h1>
      <Father />
      <br />
      <App />
    </>
  );
}

interface User {
  name: string;
  address: string;
  phone: number;
}

// 1. React.memo：props.user 引用没变时跳过重新渲染
const UserCard = React.memo((props: { user: User }) => {
  console.log("子组件重新渲染");
  const { name, address, phone } = props.user;
  const styles: React.CSSProperties = {
    borderRadius: "6px",
    backgroundColor: "lightgreen",
    textAlign: "center",
    width: "fit-content",
    height: "fit-content",
    color: "black",
    padding: "20px 40px",
    marginTop: "20px",
  };
  return (
    <div style={styles}>
      <p>{name}</p>
      <p>{address}</p>
      <p>{phone}</p>
    </div>
  );
});

const Father = () => {
  const [value, setValue] = useState("");
  const [user, setUser] = useState<User>({
    name: "张三",
    address: "某市某区某小区1栋101",
    phone: 13800000000,
  });

  return (
    <>
      <h1>父组件</h1>
      {/* 展开生成新对象，引用变化 -> 触发 UserCard 重渲染 */}
      <button onClick={() => setUser({ ...user, name: "李四" })}>
        修改user
      </button>
      {/* 输入框变化 -> 仅 Father 重渲染，UserCard 跳过 */}
      <input
        type="text"
        onChange={(e) => setValue(e.target.value)}
        value={value}
      />
      <UserCard user={user} />
    </>
  );
};

// 2. useMemo：缓存购物车总价计算
function App() {
  const [search, setSearch] = useState("");
  const [goods, setGoods] = useState([
    { id: 1, name: "苹果", price: 10, count: 1 },
    { id: 2, name: "香蕉", price: 20, count: 1 },
    { id: 3, name: "橘子", price: 30, count: 1 },
  ]);

  const handleAdd = (id: number) => {
    setGoods(
      goods.map((item) =>
        item.id === id ? { ...item, count: item.count + 1 } : item,
      ),
    );
  };

  const handleSub = (id: number) => {
    setGoods(
      goods.map((item) =>
        item.id === id ? { ...item, count: item.count - 1 } : item,
      ),
    );
  };

  // 搜索框变化时不会重新打印 "total"，只有 goods 变化才重新计算
  const total = useMemo(() => {
    console.log("total");
    return goods.reduce((sum, item) => sum + item.price * item.count, 0);
  }, [goods]);

  return (
    <div>
      <h1>父组件</h1>
      <input
        type="text"
        value={search}
        onChange={(e) => setSearch(e.target.value)}
      />
      <table border={1} cellPadding={5} cellSpacing={0}>
        <thead>
          <tr>
            <th>商品名称</th>
            <th>商品价格</th>
            <th>商品数量</th>
          </tr>
        </thead>
        <tbody>
          {goods.map((item) => (
            <tr key={item.id}>
              <td>{item.name}</td>
              <td>{item.price * item.count}</td>
              <td>
                <button onClick={() => handleAdd(item.id)}>+</button>
                <span>{item.count}</span>
                <button onClick={() => handleSub(item.id)}>-</button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>
      <h2>总价：{total}</h2>
    </div>
  );
}

export default UseMemoDemo;
```

#### 四、本次练习踩坑：没包 `React.memo`，子组件居然也没重渲染？

原因是 **Vite + React 19 新模板默认开启了 React Compiler（`babel-plugin-react-compiler`）**：

```ts
// vite.config.ts
plugins: [
  react(),
  babel({ presets: [reactCompilerPreset()] }), // 自动注入缓存逻辑
],
```

- 编译器在编译时会自动分析依赖：发现 `Father` 里的 `<UserCard user={user} />` 只依赖 `user`，于是在 `value` 变化时直接复用了上次的组件元素，相当于**自动帮你做了 `React.memo` / `useMemo`**。
- **想手动复现优化前后的对比效果**，有两种做法：
  1. **只关当前组件（推荐）**：在函数第一行加 `"use no memo";`。
  2. **全局关闭**：注释掉 `vite.config.ts` 里的 `babel({ presets: [reactCompilerPreset()] })` 并重启 dev 服务。
- **学习意义**：虽然开启 React Compiler 的新项目里不用手动到处包 `React.memo` / `useMemo`，但在老项目（如 React 18）和面试中依然必须掌握它们的原理与用法。

#### 五、拓展对比：React `useMemo` vs Vue 3 `computed`

| 对比维度 | React `useMemo` | Vue 3 `computed` |
| --- | --- | --- |
| **依赖收集** | 手动写在第二个参数 `[goods]` 数组里 | 自动追踪响应式依赖 |
| **返回值** | 直接返回计算结果（如数字 `total`） | 返回一个只读 `ComputedRef`，JS 中需 `.value` |
| **主要定位** | 性能优化（缓存昂贵计算或稳定引用） | 声明派生状态 + 自动缓存 |
| **是否需要依赖数组** | ✅ 必须显式传入 | ❌ 无需手动传入 |

#### 六、注意事项（踩坑清单）

1. **`React.memo` 是浅比较（Shallow Compare）**：
   - 传基本类型（string / number / boolean）直接比值；
   - 传**对象 / 数组 / 函数**时比较的是**引用地址**。如果父组件每次渲染都新建 `{}` 或 `() => {}`，`React.memo` 会直接失效（这时才需要搭配 `useMemo` / `useCallback` 稳定引用）。
2. **`useMemo` 不要滥用**：`useMemo` 本身也有存储和对比依赖的开销，像简单的 `a + b`、几条数据的 `.reduce()` 没必要处处包；真正适合用在**大数据量筛选/排序/汇总**或**需要稳定引用地址传给 `React.memo` 子组件 / `useEffect` 依赖**的场景。
3. **修改对象状态要返回新引用**：像示例里 `setUser({ ...user, name: "李四" })` 展开生成新对象，`React.memo` 才能识别到 `props` 变了并重新渲染；直接改原对象属性再传回去不会触发更新。
4. **不要对依赖数组撒谎**：计算函数里用到了哪些状态/props，就要完整写进依赖数组，否则会读到旧值（闭包陷阱）。
## 组件篇
