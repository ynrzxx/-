# Qt QML 新手入门指南

我来为你详细讲解 Qt 中 QML 的基础知识：

## 📌 什么是 QML？

**QML（Qt Modeling Language）** 是 Qt 框架提供的声明式编程语言，用于创建现代化的用户界面。特点：
- ✅ 语法简洁，类似 JSON
- ✅ 支持动画和状态管理
- ✅ 跨平台（桌面、移动、嵌入式）
- ✅ 易与 C++ 整合

---

## 🎯 最小示例

一个最简单的 QML 程序看起来像这样：

```qml
import QtQuick 2.15

Rectangle {
    width: 400
    height: 300
    color: "#ffffff"
    
    Text {
        text: "Hello QML!"
        anchors.centerIn: parent
        font.pixelSize: 24
    }
}
```

---

## 🔑 核心概念

### 1️⃣ **导入（Import）**
```qml
import QtQuick 2.15              // 基础组件库
import QtQuick.Controls 2.15     // 控制组件库（按钮、输入框等）
import QtQuick.Layouts 2.15      // 布局管理
```

### 2️⃣ **对象与属性**
```qml
Rectangle {
    width: 200           // 属性
    height: 100
    color: "skyblue"
    
    Text {
        text: "点击我"
        font.pixelSize: 16
    }
}
```

### 3️⃣ **属性绑定**（QML 的灵魂）
```qml
Rectangle {
    width: 200
    height: width / 2    // 高度自动绑定为宽度的一半
    
    Rectangle {
        width: parent.width * 0.8   // 子元素宽度为父元素的80%
    }
}
```

### 4️⃣ **布局与定位**
```qml
Rectangle {
    width: 300; height: 200
    
    Rectangle {
        width: 100; height: 100
        color: "red"
        anchors.left: parent.left      // 左对齐
        anchors.top: parent.top        // 顶部对齐
        anchors.margins: 10            // 外边距
    }
}
```

### 5️⃣ **交互与信号处理**
```qml
Rectangle {
    width: 200; height: 100
    color: "lightblue"
    
    MouseArea {
        anchors.fill: parent           // 填充父元素
        onClicked: {
            parent.color = "orange"    // 鼠标点击时改变颜色
            console.log("被点击了!")
        }
    }
}
```

### 6️⃣ **动画效果**
```qml
Rectangle {
    width: 100; height: 100
    color: "red"
    
    // 属性变化时自动执行动画
    Behavior on color {
        ColorAnimation { duration: 500 }  // 500ms 色彩渐变
    }
    
    MouseArea {
        anchors.fill: parent
        onClicked: parent.color = "blue"
    }
}
```

---

## 💡 实用组件

```qml
import QtQuick 2.15
import QtQuick.Controls 2.15

Rectangle {
    width: 400; height: 300
    
    Column {                    // 垂直排列组件
        anchors.centerIn: parent
        spacing: 10
        
        Text { text: "用户输入示例" }
        
        TextField {             // 输入框
            placeholderText: "请输入名字"
        }
        
        Button {                // 按钮
            text: "提交"
            onClicked: console.log("表单已提交")
        }
        
        ComboBox {              // 下拉框
            model: ["选项1", "选项2", "选项3"]
        }
    }
}
```

---

## 🔗 QML 与 C++ 交互

假设你需要在 C++ 中处理复杂逻辑：

**C++ 端：**
```cpp
class MyBackend : public QObject {
    Q_OBJECT
    Q_PROPERTY(QString name READ name WRITE setName NOTIFY nameChanged)
public:
    Q_INVOKABLE void doSomething() {
        // 处理逻辑
    }
signals:
    void nameChanged();
};
```

**QML 端：**
```qml
MyBackend {
    id: backend
}

Button {
    onClicked: backend.doSomething()
}
```

---

## 📚 学习建议

1. **从简单开始**：先掌握基本元素和属性
2. **多看官方示例**：Qt Creator 中有大量示例项目
3. **边做边学**：动手写小项目巩固知识
4. **官方文档**：https://doc.qt.io/qt-6/qmlapplications.html

---

## ❓ 常见问题

**Q：QML 性能怎么样？**
A：QML 专为UI而生，性能很好。复杂逻辑应该用 C++。

**Q：如何调试 QML？**
A：使用 Qt Creator 的调试器，或用 `console.log()` 打印日志。

**Q：能用 QML 开发移动应用吗？**
A：完全可以！Qt for Mobile 支持 iOS 和 Android。

---

祝你学习愉快！🎉
