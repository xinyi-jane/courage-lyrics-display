# 勇气 - 歌词展示

一个具有黑客帝国风格的数字雨背景效果的歌词滚动展示应用。支持歌词从左到右滚动显示，并允许用户实时输入自定义文本。

## 🚀 在线访问

- **项目地址**: [https://xinyi-jane.github.io/courage-lyrics-display/](https://xinyi-jane.github.io/courage-lyrics-display/)

## ✨ 功能特性

### 视觉效果
- ✨ 黑客帝国风格的数字雨背景
- 🎨 绿色主题配色方案
- 💫 歌词发光效果和半透明背景
- 📱 响应式设计，支持移动设备

### 歌词显示
- 📜 歌词从左到右滚动显示
- 🎯 支持多行同时显示（最多5行）
- 🔄 自动循环播放
- ⚡ 用户输入立即显示

### 交互功能
- ⌨️ 文本输入框
- 🖱️ 提交按钮
- ⌨️ 支持回车键快速提交
- 🎨 用户输入与原始歌词颜色区分

## 📁 项目结构

```
courage-lyrics-display/
├── index.html          # 主HTML文件
├── style.css           # 样式文件
├── .nojekyll           # 禁用 Jekyll 处理
├── README.md           # 项目说明文档
└── js/                 # JavaScript模块目录
    ├── main.js         # 主入口文件
    ├── canvas.js       # Canvas初始化和配置
    ├── matrix.js       # 数字雨效果模块
    ├── lyrics.js       # 歌词显示逻辑模块
    └── input.js        # 用户输入处理模块
```

## 🛠️ 技术栈

- **HTML5**: 页面结构
- **CSS3**: 样式和响应式设计
- **JavaScript (ES6 Modules)**: 
  - ES6 模块系统 (import/export)
  - Canvas API
  - DOM API
  - 全局命名空间模式

## 📖 使用方法

1. **打开项目**
   - 直接在浏览器中打开 `index.html` 文件
   - 或使用本地服务器运行（推荐）

2. **查看歌词**
   - 页面加载后，歌词会自动开始滚动显示
   - 原始歌词以绿色显示

3. **输入自定义文本**
   - 在页面底部的输入框中输入文本
   - 点击"提交"按钮或按回车键
   - 输入的文本会立即以蓝色显示并开始滚动

4. **响应式支持**
   - 调整浏览器窗口大小，画布和歌词位置会自动调整

## 🎨 模块说明

### 1. `canvas.js`
Canvas 初始化和配置，导出全局 `window.App.canvas` 和 `window.App.ctx`。

### 2. `matrix.js`
实现黑客帝国风格的数字雨背景效果。

### 3. `lyrics.js`
歌词显示和管理，支持多行同时显示和滚动效果。

### 4. `input.js`
处理用户输入，支持按钮点击和回车键提交。

### 5. `main.js`
应用主入口，协调所有模块，实现主绘制循环。

## 📱 浏览器兼容性

- 支持所有现代浏览器（Chrome、Firefox、Safari、Edge）
- 需要支持 ES6 模块的浏览器
- 需要支持 Canvas API

## 🔗 相关链接

- **主仓库**: [https://github.com/xinyi-jane/xinyi-jane.github.io](https://github.com/xinyi-jane/xinyi-jane.github.io)
- [GitHub Pages 文档](https://docs.github.com/en/pages)

## 📝 许可证

MIT License

---

*Built with ❤️ using Vanilla Web Development*

