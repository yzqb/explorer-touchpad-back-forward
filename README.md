# Explorer Touchpad Back/Forward

A [Windhawk](https://windhawk.net/) mod that adds two-finger horizontal swipe **Back** and **Forward** navigation to Windows File Explorer on **Windows Precision Touchpads**, just like in modern web browsers.

![Back navigation demo](./demo-back.gif)

## Usage

Hover over (or focus) a File Explorer window and swipe horizontally with two fingers:

- Swipe **right** → **Back**
- Swipe **left** → **Forward**

## Key Features

- **Browser-like feel**: Swipe distance and directional sensitivity match modern desktop browsers.
- **Horizontal scroll protection**: If the folder has a horizontal scrollbar that isn't at the edge yet, swiping scrolls normally; release and swipe again at the edge to navigate.
- **History-aware**: Works with Windows 11 tabs; when there is no Back or Forward history for the active tab, no indicator is shown.
- **Native Windows 11 look**: Smooth floating circular arrow indicator that automatically matches Light/Dark mode and your Windows accent color.
- **Non-blocking**: Runs gesture handling and animations on a background thread without blocking File Explorer.

## Requirements

- Windows 10 or Windows 11
- A **Windows Precision Touchpad**
- [Windhawk](https://windhawk.net/)

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Create a new mod in Windhawk and paste the contents of [`explorer-touchpad-back-forward.wh.cpp`](./explorer-touchpad-back-forward.wh.cpp).
3. Click **Compile Mod** and enable it.

## License

[MIT](./LICENSE)

---

# 资源管理器触摸板前进后退

一个 [Windhawk](https://windhawk.net/) 模组，使用 **Windows 精确式触摸板** 进行双指横向滑动，在文件资源管理器中实现类似现代浏览器的**前进**与**后退**导航体验。

![返回动画演示](./demo-back.gif)

## 使用方法

将鼠标悬停在（或聚焦于）文件资源管理器窗口上，用双指横向滑动：

- **向右滑** → **后退**
- **向左滑** → **前进**

## 主要特性

- **贴近浏览器手感**：触发距离与方向判定手感与主流桌面浏览器保持一致。
- **横向滚动防误触**：当文件夹存在横向滚动条且滑块未在尽头时，滑动会先正常滚动列表；松手后在边缘再次滑动才会触发前进/后退。
- **自动判断历史记录**：兼容 Windows 11 多标签页；当当前标签页无法前进或后退时，不会弹出无效动画。
- **原生视觉风格**：顺滑的圆形箭头跟手反馈，自动跟随系统浅色/深色模式与 Windows 主题色。
- **不阻塞界面**：手势处理与动画均在后台独立线程运行，不影响文件资源管理器响应。

## 系统要求

- Windows 10 或 Windows 11
- **Windows 精确式触摸板**
- [Windhawk](https://windhawk.net/)

## 安装方式

1. 安装 [Windhawk](https://windhawk.net/)。
2. 在 Windhawk 中新建 Mod，将 [`explorer-touchpad-back-forward.wh.cpp`](./explorer-touchpad-back-forward.wh.cpp) 的全部内容粘贴进去。
3. 点击 **编译 Mod** 并启用。

## 许可证

[MIT](./LICENSE)
