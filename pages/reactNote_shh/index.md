---
title: React 笔记 · 海浩
icon: i-ri-quill-pen-line
color: '#8b5cf6'
nav: false
---

<ReactNotesNav current="shh" />

## JSX 与 TSX 语法

1.插值语句jsx tsx {} 可以展示字符串，数字，数组(普通类型) 元素 三元表达式 API调用

```tsx
  const str = '小明'
  const num = 12
  const arr = [1,2,3,'二二']
  const blo = true
  return (
    <>
      <div>{str}</div>
      <div>{num}</div>
      <div>{arr}</div>
      <div>{blo ? '小' : '大'}</div>
      <div>{num.toFixed()}</div>
    </>
  )
```

2.插值语句支持对象怎么做？

```tsx
// 使用JSON.stringify将对象转为字符串
const obj = {name: '小明'}
  return (
    <>
    <div>{JSON.stringify(obj)}</div>
    </>
  )
```

3.事件如何绑定?

```tsx
// 使用onClick驼峰命名
const fn = () =>{
  console.log('点击')
}
return (
  <>
  <div onClick={fn}></div>
  </>
)
```

4.如何传递参数？

```tsx
const fn = (params,e) =>{
  console.log(params,e)
}
return (
  <>
  <div onClick={(e)=>fn(123,e)}></div>
  </>
)
```

5.如何定义泛型？

```tsx
// 在T后面加一个,号，直接使用<T>会被理解为这是一个标签，需要使用,号进行纠正
  const fn = <T,>(e:T) =>{
    console.log(e)
  }
  return (
    <>
    <div onClick={(e)=>fn(e)}></div>
    </>
  )
```

6.如何绑定属性id，class，style，以及多个class？

```tsx
let id = 'id'
let cla = 'test'
let style = {color: 'red'}
return (
  <>
  <div id={id} className={`${cla},na`} style={style}></div>
  </>
)
```

7.如何添加html代码片段？类似于v-html
使用dangerouslySetInnerHTML

```tsx
let html = '<h1>我是h1</h1>'
return (
  <>
  <div dangerouslySetInnerHTML={{__html:html}}></div>
  </>
)
```

8.如何进行遍历？类似于v-for

```tsx
let arr = [1,2,3,4,5,6,7,8,9]
return (
  <>
  <div>
    {arr.map((v=>{
      return <div key={v}>{v}</div>
    }))}
  </div>
  </>
)
```

## 工具篇 (Babel与SWC)

### babel

babel 是 JavaScript 的转译器，帮助你将源码转译成所需要的源码。
它的工作就是解析代码（Parse），进行转换（Transform），最后生成（Generate）。

主要用途：

1. 在 JavaScript 中将新语法降级为旧语法
2. Babel 的预设可以快捷方便地进行语法降级以及框架的语法转换
3. Babel 有插件功能可以自定义需要的语法进行转换

```js
// test.js测试用例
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
```

```js
// babel转换代码
import babel from '@babel/core'
import presetEnv from '@babel/preset-env'
// 读取文件需要引入fs
import fs from 'node:fs'
// 通过fs.readFileSync拿到需要的文件中的代码
// 通过babel.transform加上presetEnv进行ES6转换为ES5，其中presetEnv是转换的核心
// core-js如何实现新特性，core-js@3 内部拆好了按功能分好的小零件，当babel扫描到新特性时会在代码里插入对应小模块的导入
const code = fs.readFileSync('./app.jsx', 'utf-8')
const result = babel.transform(code, {
    // 将代码中的ES6转为ES5
    // useBuiltIns 有两个属性 usage entry
    // usage是按需引入，你的代码中有用到那些新特性它会自己帮你引入
    // entry是需要在文件入口顶部写上import "core-js/stable"，这样babel就会按照你配置的浏览器进行特性替换
    // corejs则是版本号
    // 注意presets里面如果有带参数的配置需要使用presets: [[preset, options]]这种形式，不然会被错误识别成独立的解析规则导致报错
    presets: [
        [presetEnv, { useBuiltIns: "usage", corejs: 3 }],
    ],
})

console.log(result.code)

console.log(result.code)
```

```js
// 输出代码示例（未显式配置 targets 时，部分内置 API 可能不会被改写）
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
var x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10].filter(function (x) {
  return x % 2 === 0;
});
var y = Object.assign({}, {
  name: 1
});
```

如果需要转译react代码需要额外安装@babel/preset-react这个插件
由于现在babel最新的版本为8，市面上的大部分教程以及使用都是7版本所以安装babel依旧插件时最好添加上@7
core-js有两个版本一个2一个是3，由于2版本已经废弃不在维护和更新以及不支持新es新特性所以都是安装的3版本

```powershell
#安装babel 以及es6转译es5插件
npm install --save-dev @babel/core@7 @babel/cli@7 @babel/preset-env@7
#es5支持新方法
npm install --save core-js@3
#支持转移jsx,tsx
npm install --save-dev @babel/preset-react@7
```

转译react代码

```jsx
// jsx测试代码
import react from 'react'
import {createRoot} from 'react-dom/client'

const App =() =>{
    return <div>我是谁？？？</div>
}

createRoot(document.getElementById('root')).render(<App/>)
```jsx
// app.jsx 测试代码
import React from 'react';
import { createRoot } from 'react-dom/client';

const App = () => {
  return <div>我是谁？？？</div>;
};

createRoot(document.getElementById('root')).render(<App/>);
```

```js
// babel编译代码
import babel from '@babel/core'
import presetEnv from '@babel/preset-env'
// 引入支持jsx的babel插件
import react from '@babel/preset-react'
import fs from 'node:fs'
const code = fs.readFileSync('./app.jsx', 'utf-8')
const result = babel.transform(code, {
    presets: [
        [presetEnv, { useBuiltIns: "usage", corejs: 3 }],
        // 引入编译react的插件
        [react]
    ],

})

console.log(result.code)
```

编写自定义插件完成箭头函数转译成普通函数

```js
import babel from '@babel/core'
// 读取文件需要引入fs
import fs from 'node:fs'
const code = fs.readFileSync('./test.js', 'utf-8')
// 转译插件,将箭头函数变为普通函数
// types 包括了各种AST的方法
const transformFunction = ({types: t})=>{
    return {
        name: 'transformFunction',
        visitor: {
            // 需要匹配的类型
            ArrowFunctionExpression(path) {
                const node = path.node
                // 通过AST语法树拿到函数的重要参数 async params body
                // async 函数是否为异步函数
                // params 函数的参数
                // body 函数的内容
                const arrowFunction = t.functionExpression(
                    null, // 匿名函数
                    node.params,
                    // 函数的内容需要进行额外处理
                    t.blockStatement([t.returnStatement(node.body)]),
                    node.async
                )
                path.replaceWith(arrowFunction)
            }
        }
    }
}
const result = babel.transform(code, {
    plugins:[transformFunction]
})

console.log(result.code)
```

### SWC

SWC对比babel更开箱即用，同样的代码方面的转译，转译速度更快，编写的代码更少，配置也更简单，还能够打包
为什么SWC会这么快？因为使用的是rust编写的，原生支持多线程，而babel是js编写的受限于v8引擎所以会更慢
虽然swc有打包功能，但是由于功能并不完善所以还是以转译为主
SWC的代码转译

```js
// ES6转ES5
import swc from '@swc/core'

const result = swc.transformFileSync('./test.js',{
    jsc: {
        parser: {
            syntax: 'ecmascript'
        },
        target: 'es5'
    }
})

console.log(result.code)
```

转译react代码

```js
import swc from '@swc/core'

const result = swc.transformFileSync('./app.jsx',{
    jsc: {
        parser: {
            syntax: 'ecmascript',
            jsx: true
        },
        target: 'es5'
    }
})

console.log(result.code)
```

swc配置

```json
{
  "jsc": {
    "parser": {
      "syntax": "typescript", // 解析 TypeScript 语法（对应普通 JS 的 "ecmascript"）
      "tsx": true, // 是否启用 TSX（.tsx 文件必须为 true，纯 .ts 文件设为 false）
      "decorators": true, // 是否支持装饰器语法（如 NestJS、MobX 常见）
      "dynamicImport": true // 支持动态导入
    },
    "transform": {
      "react": {
        "runtime": "automatic" // 现代 React 推荐 automatic 模式
      },
      "legacyDecorator": true, // 配合传统装饰器（experimentalDecorators）使用
      "decoratorMetadata": true // 生成装饰器元数据（依赖反射机制时开启）
    },
    "target": "es2020", // 编译后的 JS 目标版本
    "externalHelpers": false, // 是否把辅助函数抽离到 @swc/helpers（设为 true 配合安装 @swc/helpers 可减小体积）
    "baseUrl": ".", // 路径解析基准目录，常配合 paths 做路径别名
    "paths": {
      "@/*": ["src/*"] // 路径映射示例，让 @/ 指向 src/
    }
  },
  "module": {
    "type": "es6", // 现代前端或 ESM 项目常用 "es6"，Node 脚本常用 "commonjs"
    "strict": true // 生成严格模式代码
  },
  "minify": false,
  "sourceMaps": true
}
```

SWC打包
**!!!注意SWC打包了解即可，SWC后续会完全废弃掉这个功能，打包使用其他工具比如vite，webpack**

安装swc/cli

```powershell
npm install -D @swc/core @swc/cli
```

移除package.json中的```"type": "module"```,因为 spack.config.js 配置文件不支持 ESM 写法（必须使用 CommonJS 的 require / module.exports）
新建spack.config.js编写以下代码
最后运行```bash npx spack```命令即可打包成功

```js
const { config } = require('@swc/core/spack')
const path = require('path')

// 打包了解即可，swc后续也不打算支持打包了
module.exports = config({
    // 文件入口
    entry: {
        web: path.join(__dirname, './test.js') //入口
    },
    // 文件出口
    output: {
        path: path.join(__dirname, './dist'), //出口
        name: 'test.js'
    }
})
```

## 原理篇 (虚拟DOM，Fiber，Diff算法)

### 虚拟 DOM（Virtual DOM）

虚拟 DOM 是用普通 JavaScript 对象来描述 UI 结构的树形数据。它不直接操作浏览器真实 DOM，而是先在内存中生成/更新这棵树，再把变更同步到真实 DOM 上。

### 为什么需要虚拟 DOM

- **跨平台渲染：** 虚拟 DOM 只是一层结构描述，不绑定浏览器 API，既可以渲染到浏览器 DOM，也可以映射成原生组件（如 React Native）。
- **心智与更新模型统一：** 把“手动查节点、改属性、插子节点”变成“描述目标结构 + 统一更新流程”，配合 diff 算法尽量复用已有节点。
- **关于性能的客观认识：** 虚拟 DOM 本身并不是在所有场景都比手写原生 DOM 快，它的优势在于**在可维护性与合理更新之间取得平衡**，避免无脑全量重绘；真正高频更新或卡顿问题，还需要靠 diff 策略和后续的 Fiber 任务调度来解决。

### 编译与创建流程

1. **编译转换：** JSX 经由 Babel / SWC 编译成函数调用，例如 `createElement(type, props, ...children)`。
2. **统一节点结构：** 虚拟 DOM 节点通常包含 `type`（标签名或组件）和 `props`（属性及 `children` 子节点）。
3. **特殊处理文本节点：** 纯文本没有标签名和 `id`、`class` 等属性，单独包装成统一结构（例如 `type: "TEXT_ELEMENT"`，用 `nodeValue` 存文本），方便后续统一遍历和渲染。

### 最小实现（`createElement`）

```js
// jsx代码通过编译工具比如babel，swc会转换成一个函数，比如react.createElement,现在手动实现一个createElement

const React = {
    // 原版会接受一个类型type, 以及属性props, 还有所有的子集children
    createElement(type, props, ...children) {
        return {
            type,
            props: {
                ...props,
                children: children.map(child=> {
                    // 判断child是否为文本节点，是文本节点就调用创建文本节点的函数进行处理
                    if (typeof child  === 'object') {
                        return child
                    } else {
                        return React.createTextElement(child)
                    }
                })
            }
        }
    },
    // 由于文本节点只能拿到纯文本，没有id等属性，所以我们需要自己构建一个文本节点为它赋予这些缺失的属性
    createTextElement(text) {
        return {
            type: 'TEXT_Element',
            // 文本节点有个关键属性是nodeValue, 用于存储文本的值
            props: {
                nodeValue: text,
                children: []
            }
        }
    }
}

const vDom = React.createElement('div',{id:1},React.createElement('span',null,'hello'))
console.log(vDom,111)
```

### Fiber架构

React 15 在渲染大组件时采用同步递归，一旦开始就无法中断，容易长时间占用主线程导致卡顿。React 16 起引入 Fiber 架构，核心是把“不可中断的同步递归”改造成**可拆分、可中断、可按优先级调度**的更新机制。

### 核心目标与机制

- **可中断的渲染与任务切片：** 把大任务拆成多个小工作单元（Unit of Work）或任务切片。每推进一段就检查时间与调度状态，遇到更高优先级的交互（如输入、点击、动画）可以先暂停并让出主线程，之后再接着未完成的工作。
- **优先级调度：** 按交互紧急程度安排先后顺序。用户直接操作的输入、点击、选项框等强交互优先级高，优先响应；大列表渲染、非紧急更新等弱交互优先级低，可以延后或分批执行。
- **双缓存树：** 维护两棵 Fiber 树——代表当前屏幕状态的 `current` 树，以及在内存中构建/更新的 `workInProgress` 树。先在 `workInProgress` 上完成计算，再切换指针应用变更，降低中途打断或更新出错对当前界面的影响。

### 为什么参考 `requestIdleCallback` 却不直接用它

- **思路借鉴：** 浏览器在帧尾空闲期执行回调的思路，启发了任务切片与让出主线程的设计。
- **不直接绑死的原因：** 因为react需要自己把控优先级的调用已经渲染时机，浏览器的空闲时间和触发时机不够稳定，所以只是参考了`requestIdleCallback`的触发时机

### 为什么大组件渲染会卡顿

- 浏览器按帧推进渲染（常见 60fps，每帧周期约 16.6ms），单帧内需要完成事件处理、JavaScript 执行、样式计算、布局、绘制等工作。
- 早期的递归更新一旦开始就会一口气走完；如果组件树很大、计算耗时过长，就会挤占主线程时间，导致掉帧、输入卡顿。

用自己的话来说：fiber架构是react为了优化大组件渲染卡顿参考浏览器渲染的一帧里最后一个任务requestIdleCallback制作的架构，实现了异步可以拆分，可以中断，可以按照优先级调度的更新系统。

可能会问的问题：
浏览器渲染的一帧有那些任务？
fiber的优先级是怎么判断的？
为什么不直接使用浏览器的requestIdleCallback而是自己实现？

### `requestIdleCallback` 与 `MessageChannel`

### 1. `requestIdleCallback` 机制与局限

- **执行位置：** 在单帧的事件、定时器、`requestAnimationFrame`、布局与绘制完成后，若还有剩余时间才会触发。
- **核心参数：** 回调接收 `deadline`，常用 `deadline.timeRemaining()`（剩余空闲毫秒数）和 `deadline.didTimeout`（是否因超时强制执行）；可传 `{ timeout }` 设最大等待时间。
- **React 不直接用的原因：**
  1. 兼容性与浏览器实现差异大。
  2. 空闲时间触发节奏和精细控制不够符合框架调度需求。
  3. 需要按更新紧急程度和优先级精细调度，而不是只等“闲下来”。

### 2. 为什么选 `MessageChannel`

- 它属于异步宏任务，在后续事件循环中触发，不会直接堵死当前页面更新。
- 相比嵌套后的 `setTimeout`（常见约 `4ms` 延迟），`MessageChannel` 触发延迟更短、节奏更可控（不支持时可降级为 `setTimeout`）。
- 常见用法是创建一对互联端口（`port1`、`port2`）收发消息触发回调。

### 3. 优先级与简易调度器思路

- **五级优先级与过期时间：** `ImmediatePriority`、`UserBlockingPriority`、`NormalPriority`、`LowPriority`、`IdlePriority`；超时时间越短（`expirationTime` 越小），排序越靠前。
- **核心流程：**
  1. `scheduleCallback` 计算 `expirationTime`，把任务按升序插入 `taskQueue`。
  2. 通过 `MessageChannel` 发送消息，在 `onmessage` 回调中进入 `workLoop`。
  3. 每次取队首（最早过期 / 优先级最高）任务执行，完成后出队继续。

实现react简易版调度器

```js

const ImmediatePriority = 1; // 立即执行的优先级, 级别最高 [点击事件，输入框，]
const UserBlockingPriority = 2; // 用户阻塞级别的优先级, [滚动，拖拽这些]
const NormalPriority = 3; // 正常的优先级 [redner 列表 动画 网络请求]
const LowPriority = 4; // 低优先级  [分析统计]
const IdlePriority = 5;// 最低阶的优先级, 可以被闲置的那种 [console.log]

// 获取当前时间
function getCurrentTime() {
    return performance.now();
}

class SimpleScheduler {
    constructor() {
        this.taskQueue = []; // 任务队列
        this.isPerformingWork = false; // 当前是否在执行任务

        // 使用 MessageChannel 处理任务调度
        const channel = new MessageChannel();
        this.port = channel.port2;
        channel.port1.onmessage = this.performWorkUntilDeadline.bind(this);
    }

    // 调度任务
    scheduleCallback(priorityLevel, callback) {
        const curTime = getCurrentTime();
        let timeout;
        // 根据优先级设置超时时间
        switch (priorityLevel) {
            case ImmediatePriority:
                timeout = -1;
                break;
            case UserBlockingPriority:
                timeout = 250;
                break;
            case LowPriority:
                timeout = 10000;
                break;
            case IdlePriority:
                timeout = 1073741823;
                break;
            case NormalPriority:
            default:
                timeout = 5000;
                break;
        }

        const task = {
            callback,
            priorityLevel,
            expirationTime: curTime + timeout // 直接根据当前时间加上超时时间
        };

        this.push(this.taskQueue, task); // 将任务加入队列
        this.schedulePerformWorkUntilDeadline();
    }

    // 通过 MessageChannel 调度执行任务
    schedulePerformWorkUntilDeadline() {
        if (!this.isPerformingWork) {
            this.isPerformingWork = true;
            this.port.postMessage(null); // 触发 MessageChannel 调度
        }
    }

    // 执行任务
    performWorkUntilDeadline() {
        this.isPerformingWork = true;
        this.workLoop();
        this.isPerformingWork = false;
    }

    // 任务循环
    workLoop() {
        let curTask = this.peek(this.taskQueue);
        while (curTask) {
            const callback = curTask.callback;
            if (typeof callback === 'function') {
                callback(); // 执行任务
            }
            this.pop(this.taskQueue); // 移除已完成任务
            curTask = this.peek(this.taskQueue); // 获取下一个任务
        }
    }

    // 获取队列中的任务
    peek(queue) {
        return queue[0] || null;
    }

    // 向队列中添加任务
    push(queue, task) {
        queue.push(task);
        queue.sort((a, b) => a.expirationTime - b.expirationTime); // 根据优先级排序，优先级高的在前 从小到大
    }

    // 从队列中移除任务
    pop(queue) {
        return queue.shift();
    }
}

// 测试
const scheduler = new SimpleScheduler();

scheduler.scheduleCallback(LowPriority, () => {
    console.log('Task 1: Low Priority');
});

scheduler.scheduleCallback(ImmediatePriority, () => {
    console.log('Task 2: Immediate Priority');
});

scheduler.scheduleCallback(IdlePriority, () => {
    console.log('Task 3: Idle Priority');
});

scheduler.scheduleCallback(UserBlockingPriority, () => {
    console.log('Task 4: User Blocking Priority');
});

scheduler.scheduleCallback(NormalPriority, () => {
    console.log('Task 5: Normal Priority');
});
```

### React中的Hook

### React Hook：useState

`useState` 用来在函数组件里声明状态。普通变量改了页面不会变，必须通过状态更新函数改状态，React 才会触发重新渲染来更新视图。

#### 1. 基本用法与 TypeScript 类型推导

`useState` 接收初始值，返回一个数组 `[state, setState]`（习惯叫 `setXxx`）。
- 传入基本类型或有明确初始值的数组/对象时，TS 通常会自动推导类型。
- **什么时候需要自己写泛型？** 初始值是空数组 `[]`、初始值是 `null` 但后面会存对象，或者推导类型不准时，需要显式写泛型，比如：
  - `const [list, setList] = useState<string[]>([])`
  - `const [user, setUser] = useState<User | null>(null)`

#### 2. 复杂数据类型：一定要“不可变更新”

React 把状态当作只读的，不能直接改原数组或原对象（改了原引用，有时 React 不会触发更新，也会破坏状态可预测性）。

**数组操作避坑：**

- **尽量别直接用（会改原数组）：** `push`、`unshift`、`pop`、`shift`、`splice`、直接 `arr[i] = ...`、`reverse`、`sort`。
- **推荐用（返回新数组）：** `[...arr]`、`concat`、`map`、`filter`、`slice`。如果要用 `reverse` 或 `sort`，先解构拷贝一份再操作。

```tsx
import "./App.css";
import { useState } from "react";

function App() {
  const [arr, setArr] = useState(["一条悟,", "二条悟,", "三条悟,"]);

  function handleClick() {
    // 1. 新增元素（末尾 / 开头）
    // setArr([...arr, "五条悟,"]);
    // setArr(["五条悟,", ...arr]);

    // 2. 删除元素（用 filter 过滤掉不需要的）
    // setArr(arr.filter((item) => item !== "二条悟,"));

    // 3. 替换元素（用 map 找到目标项返回新值，其余原样返回）
    // setArr(arr.map((item) => (item === "三条悟," ? "五条悟," : item)));

    // 4. 指定位置插入元素（用 index 控制插入点，slice 切分前后段）
    // const index = 2;
    // setArr([...arr.slice(0, index), "五条悟,", ...arr.slice(index)]);

    // 5. 反转数组（先 [...arr] 拷贝新数组，再 reverse，避免改原数组）
    const nextList = [...arr];
    nextList.reverse();
    setArr(nextList);
  }

  return (
    <>
      <h1>{arr.map((item) => item)}</h1>
      <button onClick={handleClick}>更改值</button>
    </>
  );
}

export default App;
```

对象操作避坑：setObj 不会像老式 class 组件那样自动合并对象属性。如果直接传 { age: 18 }，原来的 name、date 就会丢掉。需要用展开语法 { ...obj, ... } 或 Object.assign({}, obj, ...) 继承原有属性再覆盖要改的字段。

```tsx
import "./App.css";
import { useState } from "react";

function App() {
  // 惰性初始化：传一个函数返回初始值，只在组件首次渲染时执行一次
  const [obj, setObj] = useState(() => {
    const now = new Date();
    const year = now.getFullYear();
    const month = now.getMonth() + 1;
    // 注意：getDate() 才是几号（1-31），getDay() 是星期几（0-6，周日是 0）
    const day = now.getDate();
    const date = `${year}-${month}-${day}`;

    return {
      name: "五条悟",
      date,
      age: 28,
    };
  });

  function handleClick() {
    // 方式一：展开语法（最常用、最直观）
    // setObj({
    //   ...obj,
    //   date: "二零二四年十二月二十四号",
    // });

    // 方式二：Object.assign（第一个参数传 {} 建新对象，别直接把 obj 当第一个参数）
    setObj(Object.assign({}, obj, { age: 18 }));
  }

  return (
    <>
      <button onClick={handleClick}>更改值</button>
      <div>日期：{obj.date}</div>
      <div>姓名：{obj.name}</div>
      <div>年龄：{obj.age}</div>
    </>
  );
}

export default App;
```

#### 2. 更新机制：合并更新（批处理）与函数式更新

- 同一轮操作里多次调用 setState，React 会把更新合并（批处理），避免频繁重复渲染。

- 容易踩的坑： 如果直接连续写 setCount(count + 1) 三次，拿到的 count 都是同一轮里的旧值，结果只会 +1；如果想要每次都基于上一次最新结果累加，要传函数 (prev) => prev + 1。

```ts
setCount((prev) => prev + 1);
setCount((prev) => prev + 1);
setCount((prev) => prev + 1); // 这样才会真正 +3
```

### React Hook：useReducer

useReducer和useSate都是数据管理的hook, 只不过useReducer更倾向于数据的集中管理
useReducer的优势，对于数据有更好的辨别性，可维护性

基本使用

```tsx
import "./App.css";
import { useReducer } from "react";

// 初始值
const initialSate = { count: 0 };

type Sate = typeof initialSate

// 初始化函数 只会执行一次
function init(state:Sate) {

  return {count: Math.abs(state.count)}
}

// 修改状态的函数 只有调用dispatch时才会执行
function reducer(state: Sate, action: {type: 'add' | 'sub'}) {
  switch (action.type) {
    case 'add':
      return {count: state.count++}
    case 'sub':
      return {count: state.count--}
  }
}

function App() {
  // useReducer接受三个参数分别为处理更新状态，数据的初始值，以及一个可选的处理初始值的初始化函数
  // reducer 可以接受两个参数分别是state、action, state为数据, action为修改的状态, 最后会返回一个新的state
  // initialSate 是state的初始值
  // init 是一个可选的函数，用于初始化state。如果有init函数那么就会使用init返回的值作为默认值，没有就会继续使用initialSate
  // dispatch 提交需要修改的类型，会去触发reducer进行逻辑上的数据修改
  const [state, dispatch] = useReducer(reducer, initialSate, init);
  return (
    <>
      <button onClick={()=>dispatch({type: 'add'})}>+1</button>
      <button onClick={()=>dispatch({type: 'sub'})}>-1</button>
      <div>{state.count}</div>
    </>
  );
}

export default App;
```

购物车案例

踩坑注意：
react修改数组中的元素最好采用返回的函数进行修改比如map,filter，元素如果是对象则需要使用到解构
涉嫌到渲染数字，要附加增减按钮最好给数字加`span`标签进行保护，避免被翻译给覆盖导致视图不更新

```tsx
import "./App.css";
import { useReducer } from "react";

const initData = [
  { name: "小蛙(只)", price: 100, count: 1, id: 1, isEdit: false },
  { name: "中蛙(只)", price: 200, count: 1, id: 2, isEdit: false },
  { name: "大蛙(只)", price: 300, count: 1, id: 3, isEdit: false },
];

type Date = typeof initData;

function reducer(
  state: Date,
  action: {
    type: "add" | "sub" | "edit" | "delete" | "UPDATE_NAME";
    id: number;
    name?: string;
  },
) {
  switch (action.type) {
    case "add":
      return state.map((item) =>
        item.id === action.id ? { ...item, count: item.count + 1 } : item,
      );
    case "sub":
      console.log(state);
      return state.map((item) =>
        item.id === action.id
          ? { ...item, count: Math.max(1, item.count - 1) }
          : item,
      );
    case "edit":
      return state.map((item) =>
        item.id === action.id ? { ...item, isEdit: !item.isEdit } : item,
      );
    case "UPDATE_NAME":
      return state.map((item) =>
        item.id === action.id ? { ...item, name: action.name! } : item,
      );
    case "delete":
      return state.filter((item) => item.id !== action.id);
    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(reducer, initData);
  return (
    <>
      <h1>购物车</h1>
      <table cellPadding={0} cellSpacing={0} width={600} border={1}>
        <thead>
          <tr>
            <td align="center">名称</td>
            <td align="center">价格</td>
            <td align="center">数量</td>
            <td align="center">操作</td>
          </tr>
        </thead>
        <tbody>
          {state.map((item) => (
            <tr key={item.id}>
              <td align="center">
                {item.isEdit ? (
                  <input
                    type="text"
                    value={item.name}
                    onChange={(e) =>
                      dispatch({
                        type: "UPDATE_NAME",
                        id: item.id,
                        name: e.target.value,
                      })
                    }
                    onBlur={() => dispatch({ type: "edit", id: item.id })}
                  />
                ) : (
                  item.name
                )}
              </td>
              <td align="center">{item.price}</td>
              <td align="center">
                <button onClick={() => dispatch({ type: "add", id: item.id })}>
                  +
                </button>
                {/* 需要span标签进行包裹不然默认翻译会修改dom节点导致视图不会更新 */}
                <span>{item.count}</span>
                <button onClick={() => dispatch({ type: "sub", id: item.id })}>
                  -
                </button>
              </td>
              <td align="center">
                <button onClick={() => dispatch({ type: "edit", id: item.id })}>
                  修改
                </button>
                <button
                  onClick={() => dispatch({ type: "delete", id: item.id })}
                >
                  删除
                </button>
              </td>
            </tr>
          ))}
        </tbody>
        <tfoot>
          <tr>
            <td colSpan={3} align="center">
              总价
            </td>
            <td align="center">
              {state.reduce((a, b) => a + b.price * b.count, 0)}
            </td>
          </tr>
        </tfoot>
      </table>
    </>
  );
}

export default App;
```

### React Hook：useImmer

`useImmer`（来自 `use-immer` 库）用来简化复杂状态的更新。它符合 React“数据只读、返回新数据触发更新”的理念，但写起来不用一层层解构继承属性，也不用担心 `push`、下标修改会破坏原数据——在回调函数里直接改 `draft`（草稿）就行，底层会自动生成新的不可变数据。

#### 1. 修改嵌套对象和数组

- **深层对象**：直接在 `draft` 上改属性，不用写多重 `...` 展开。
- **数组**：可以直接用 `push`、`pop`、下标赋值等写法修改 `draft` 里的数组，不用手动先拷贝一份再拼新数组。
- **注意**：在 `draft` 回调里直接改属性/数组即可，通常不要再额外 `return` 新值，避免改法和返回值混在一起导致混乱。

```tsx
import { useImmer } from 'use-immer';

function App() {
  const [user, setUser] = useImmer({
    name: "五条悟",
    profile: { level: "特级", tags: ["六眼"] },
  });

  function handleUpdate() {
    setUser((draft) => {
      // 直接改深层对象属性
      draft.profile.level = "最强";
      // 数组直接 push / 按下标改
      draft.profile.tags.push("无下限");
      draft.profile.tags[0] = "六眼（已强化）";
    });
  }

  return (
    <div>
      <p>{user.name} - {user.profile.level} - {user.profile.tags.join(" / ")}</p>
      <button onClick={handleUpdate}>更新数据</button>
    </div>
  );
}
```

#### 2. 配合 useImmerReducer 使用

- 搭配 `useImmerReducer` 时，各个 `case` 分支里可以直接修改 `draft`，不用每个分支都写一遍繁琐的 `...state` 返回新对象。
- 写完修改后用 `break` 结束当前 `case`；最后的 `default` 主要用来做未知 `action` 的兜底，而不是把所有 `case` 汇总到 `default` 里统一返回。

```tsx
import { useImmerReducer } from "use-immer";

type State = { count: number; list: string[] };
type Action = { type: "add"; item: string } | { type: "inc" };

function reducer(draft: State, action: Action) {
  switch (action.type) {
    case "inc":
      draft.count += 1;
      break;
    case "add":
      draft.list.push(action.item);
      break;
    default:
      break;
  }
}

function CounterList() {
  const [state, dispatch] = useImmerReducer(reducer, { count: 0, list: [] });

  return (
    <div>
      <button onClick={() => dispatch({ type: "inc" })}>计数：{state.count}</button>
      <button onClick={() => dispatch({ type: "add", item: "新项" })}>添加</button>
    </div>
  );
}
```
