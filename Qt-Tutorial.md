# Qt 框架完整使用教程

## 📚 目录
1. [Qt 基础入门](#基础入门)
2. [Qt 环境安装](#环境安装)
3. [Qt Creator 使用](#qt-creator-使用)
4. [信号与槽机制](#信号与槽机制)
5. [常用组件](#常用组件)
6. [布局管理](#布局管理)
7. [文件操作](#文件操作)
8. [数据库操作](#数据库操作)
9. [网络编程](#网络编程)
10. [QML 与 C++ 交互](#qml-与-c交互)
11. [最佳实践](#最佳实践)

---

## 基础入门

### 什么是 Qt？

Qt 是一个跨平台的 C++ 应用程序框架，用于开发图形用户界面（GUI）和命令行应用程序。

**主要特性：**
- ✅ 跨平台（Windows、Linux、macOS、iOS、Android）
- ✅ 丰富的控件库
- ✅ 强大的信号与槽机制
- ✅ 支持 QML 声明式编程
- ✅ 完善的文档和示例

### Qt 的两种编程方式

| 方式 | 语言 | 用途 | 难度 |
|------|------|------|------|
| **Qt Widgets** | C++ | 传统桌面应用 | ⭐⭐⭐ |
| **Qt QML** | QML + C++ | 现代 UI、移动应用 | ⭐⭐ |

---

## 环境安装

### Windows 安装步骤

1. **下载 Qt 安装器**
   - 访问 [qt.io](https://www.qt.io/download) 
   - 下载离线或在线安装器

2. **运行安装程序**
   ```
   • 选择安装路径（推荐 C:\Qt）
   • 选择 Qt 版本（推荐 6.0 及以上）
   • 选择编译器（推荐 MinGW 或 MSVC）
   • 选择 Qt Creator IDE
   ```

3. **验证安装**
   ```bash
   # 检查 Qt 版本
   qmake -version
   ```

### Linux 安装

```bash
# Ubuntu/Debian
sudo apt-get install qt6-base-dev qt6-declarative-dev qtcreator

# CentOS/RHEL
sudo yum install qt6-qtbase-devel qt6-qtdeclarative-devel qtcreator

# Arch
sudo pacman -S qt6-base qt6-declarative qtcreator
```

### macOS 安装

```bash
# 使用 Homebrew
brew install qt qt-creator
```

---

## Qt Creator 使用

### 创建第一个项目

1. **打开 Qt Creator** → `File` → `New Project`

2. **选择项目类型**
   ```
   • Qt Widgets Application（桌面应用）
   • Qt Quick Application（QML 应用）
   • Console Application（控制台应用）
   ```

3. **配置项目**
   - 项目名称：`HelloWorld`
   - 项目位置：选择合适的目录
   - 编译器：选择安装的编译器

4. **项目结构**
   ```
   HelloWorld/
   ├── CMakeLists.txt          # 构建配置文件
   ├── main.cpp                # 入口文件
   ├── mainwindow.h            # 主窗口头文件
   ├── mainwindow.cpp          # 主窗口实现
   ├── mainwindow.ui           # UI 设计文件（拖拽设计）
   └── resources.qrc           # 资源文件
   ```

### Qt Creator 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+/` | 注释/取消注释 |
| `Ctrl+D` | 删除当前行 |
| `Ctrl+R` | 运行项目 |
| `Ctrl+B` | 编译项目 |
| `F1` | 显示帮助 |
| `Ctrl+K` | 跳转到文件 |

---

## 信号与槽机制

### 信号与槽概述

**信号（Signal）**：对象状态改变时发出的通知
**槽（Slot）**：接收信号并做出响应的函数

### 基本示例

```cpp
// mainwindow.h
#ifndef MAINWINDOW_H
#define MAINWINDOW_H

#include <QMainWindow>
#include <QPushButton>
#include <QLabel>

class MainWindow : public QMainWindow {
    Q_OBJECT
    
public:
    MainWindow(QWidget *parent = nullptr);
    ~MainWindow();

private slots:
    void onButtonClicked();  // 槽函数
    
private:
    QPushButton *button;
    QLabel *label;
};

#endif // MAINWINDOW_H
```

```cpp
// mainwindow.cpp
#include "mainwindow.h"
#include <QVBoxLayout>

MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent) {
    
    QWidget *centralWidget = new QWidget(this);
    QVBoxLayout *layout = new QVBoxLayout(centralWidget);
    
    button = new QPushButton("点击我", this);
    label = new QLabel("未点击", this);
    
    layout->addWidget(button);
    layout->addWidget(label);
    centralWidget->setLayout(layout);
    setCentralWidget(centralWidget);
    
    // 连接信号与槽
    connect(button, &QPushButton::clicked, this, &MainWindow::onButtonClicked);
}

void MainWindow::onButtonClicked() {
    label->setText("按钮已点击！");
}

MainWindow::~MainWindow() {}
```

### 连接信号与槽的方法

```cpp
// 方法1：传统方式（需要 Q_OBJECT 宏）
connect(sender, SIGNAL(signalName()), receiver, SLOT(slotName()));

// 方法2：现代方式（推荐，类型安全）
connect(button, &QPushButton::clicked, this, &MainWindow::onButtonClicked);

// 方法3：Lambda 表达式
connect(button, &QPushButton::clicked, [this]() {
    label->setText("Lambda 槽函数");
});

// 断开连接
disconnect(button, &QPushButton::clicked, this, &MainWindow::onButtonClicked);
```

### 自定义信号

```cpp
// 在头文件中声明信号
class MyObject : public QObject {
    Q_OBJECT
    
signals:
    void customSignal(const QString &message);  // 自定义信号
    
public slots:
    void doSomething();
};

// 在实现文件中发出信号
void MyObject::doSomething() {
    emit customSignal("信号已发出");
}
```

---

## 常用组件

### 基本组件

#### 按钮（QPushButton）

```cpp
QPushButton *button = new QPushButton("点击", this);
connect(button, &QPushButton::clicked, [](){ 
    qDebug() << "按钮被点击"; 
});

// 设置快捷键
button->setShortcut(Qt::CTRL + Qt::Key_P);

// 设置样式
button->setStyleSheet("QPushButton { color: white; background-color: blue; }");
```

#### 标签（QLabel）

```cpp
QLabel *label = new QLabel("标签文本", this);
label->setAlignment(Qt::AlignCenter);       // 居中对齐
label->setPixmap(QPixmap("image.png"));     // 显示图片
label->setText("新文本");                    // 修改文本
```

#### 输入框（QLineEdit）

```cpp
QLineEdit *lineEdit = new QLineEdit(this);
lineEdit->setPlaceholderText("请输入内容");
lineEdit->setText("默认值");

// 获取输入内容
QString text = lineEdit->text();

// 清空内容
lineEdit->clear();

// 设置输入掩码（例如电话号码）
lineEdit->setInputMask("(999) 999-9999");
```

#### 文本编辑器（QTextEdit）

```cpp
QTextEdit *textEdit = new QTextEdit(this);
textEdit->setPlainText("纯文本内容");
textEdit->setHtml("<b>富文本内容</b>");

// 获取内容
QString content = textEdit->toPlainText();
```

#### 复选框（QCheckBox）

```cpp
QCheckBox *checkBox = new QCheckBox("同意条款", this);
checkBox->setChecked(true);

connect(checkBox, &QCheckBox::stateChanged, [checkBox](){
    if(checkBox->isChecked()) {
        qDebug() << "已勾选";
    } else {
        qDebug() << "未勾选";
    }
});
```

#### 单选框（QRadioButton）

```cpp
QRadioButton *radio1 = new QRadioButton("选项1", this);
QRadioButton *radio2 = new QRadioButton("选项2", this);

// 创建按钮组
QButtonGroup *group = new QButtonGroup(this);
group->addButton(radio1, 1);
group->addButton(radio2, 2);

connect(group, QOverload<int>::of(&QButtonGroup::buttonClicked),
        [](int id){ qDebug() << "选中了:" << id; });
```

#### 组合框（QComboBox）

```cpp
QComboBox *comboBox = new QComboBox(this);
comboBox->addItem("选项1");
comboBox->addItem("选项2");
comboBox->addItems({"选项3", "选项4"});

// 获取当前选中项
QString current = comboBox->currentText();
int index = comboBox->currentIndex();

// 连接变化信号
connect(comboBox, QOverload<int>::of(&QComboBox::currentIndexChanged),
        [comboBox](int index){
            qDebug() << comboBox->itemText(index);
        });
```

#### 列表框（QListWidget）

```cpp
QListWidget *listWidget = new QListWidget(this);
listWidget->addItem("项目1");
listWidget->addItem("项目2");
listWidget->addItems({"项目3", "项目4"});

// 获取选中项
QListWidgetItem *item = listWidget->currentItem();
QString text = item->text();

// 删除项目
delete listWidget->takeItem(listWidget->row(item));
```

#### 表格（QTableWidget）

```cpp
QTableWidget *table = new QTableWidget(3, 3, this);  // 3行3列
table->setHorizontalHeaderLabels({"列1", "列2", "列3"});

// 设置单元格内容
table->setItem(0, 0, new QTableWidgetItem("数据"));

// 获取内容
QString data = table->item(0, 0)->text();
```

---

## 布局管理

### 布局类型

#### 垂直布局（QVBoxLayout）

```cpp
QWidget *window = new QWidget();
QVBoxLayout *layout = new QVBoxLayout(window);

layout->addWidget(new QPushButton("按钮1"));
layout->addWidget(new QPushButton("按钮2"));
layout->addWidget(new QPushButton("按钮3"));

window->show();
```

#### 水平布局（QHBoxLayout）

```cpp
QWidget *window = new QWidget();
QHBoxLayout *layout = new QHBoxLayout(window);

layout->addWidget(new QPushButton("左"));
layout->addWidget(new QPushButton("中"));
layout->addWidget(new QPushButton("右"));

window->show();
```

#### 网格布局（QGridLayout）

```cpp
QWidget *window = new QWidget();
QGridLayout *layout = new QGridLayout(window);

// 添加组件到网格位置（行，列，行跨度，列跨度）
layout->addWidget(new QPushButton("按钮1"), 0, 0);
layout->addWidget(new QPushButton("按钮2"), 0, 1);
layout->addWidget(new QPushButton("按钮3"), 1, 0, 1, 2);  // 跨2列

window->show();
```

#### 表单布局（QFormLayout）

```cpp
QWidget *window = new QWidget();
QFormLayout *layout = new QFormLayout(window);

layout->addRow("姓名:", new QLineEdit());
layout->addRow("年龄:", new QLineEdit());
layout->addRow("邮箱:", new QLineEdit());

window->show();
```

### 布局设置

```cpp
layout->setSpacing(10);        // 组件间距
layout->setContentsMargins(10, 10, 10, 10);  // 边距
layout->addStretch();          // 添加伸缩空间
layout->addSpacing(20);        // 添加固定间距
```

---

## 文件操作

### 读写文件

```cpp
#include <QFile>
#include <QTextStream>
#include <QIODevice>

// 写入文件
void writeFile(const QString &filename, const QString &content) {
    QFile file(filename);
    if(file.open(QIODevice::WriteOnly | QIODevice::Text)) {
        QTextStream out(&file);
        out << content;
        file.close();
    }
}

// 读取文件
QString readFile(const QString &filename) {
    QFile file(filename);
    QString content;
    if(file.open(QIODevice::ReadOnly | QIODevice::Text)) {
        QTextStream in(&file);
        content = in.readAll();
        file.close();
    }
    return content;
}
```

### 文件对话框

```cpp
#include <QFileDialog>

// 打开文件
QString filename = QFileDialog::getOpenFileName(this, 
    "打开文件", 
    "/home", 
    "文本文件 (*.txt);;所有文件 (*)");

// 保存文件
QString savePath = QFileDialog::getSaveFileName(this,
    "保存文件",
    "/home",
    "文本文件 (*.txt);;Word 文件 (*.doc)");

// 选择文件夹
QString folder = QFileDialog::getExistingDirectory(this,
    "选择文件夹",
    "/home");
```

### 目录操作

```cpp
#include <QDir>

QDir dir("/path/to/directory");

// 列出所有文件
QStringList files = dir.entryList(QDir::Files);

// 创建目录
dir.mkdir("newdir");

// 删除目录
dir.rmdir("olddir");

// 遍历目录
for(const QString &file : files) {
    qDebug() << file;
}
```

---

## 数据库操作

### 连接数据库

```cpp
#include <QSqlDatabase>
#include <QSqlQuery>
#include <QSqlError>

// 创建数据库连接
QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE");
db.setDatabaseName("mydatabase.db");

if(!db.open()) {
    qDebug() << "数据库打开失败:" << db.lastError().text();
}
```

### 执行 SQL 查询

```cpp
QSqlQuery query;

// 创建表
query.exec("CREATE TABLE users ("
           "id INTEGER PRIMARY KEY,"
           "name TEXT,"
           "email TEXT)");

// 插入数据
query.prepare("INSERT INTO users (name, email) VALUES (?, ?)");
query.addBindValue("张三");
query.addBindValue("zhangsan@example.com");
if(!query.exec()) {
    qDebug() << "插入失败:" << query.lastError().text();
}

// 查询数据
query.exec("SELECT * FROM users");
while(query.next()) {
    int id = query.value("id").toInt();
    QString name = query.value("name").toString();
    QString email = query.value("email").toString();
    qDebug() << id << name << email;
}

// 更新数据
query.prepare("UPDATE users SET email = ? WHERE name = ?");
query.addBindValue("newemail@example.com");
query.addBindValue("张三");
query.exec();

// 删除数据
query.exec("DELETE FROM users WHERE id = 1");
```

---

## 网络编程

### TCP 客户端

```cpp
#include <QTcpSocket>
#include <QHostAddress>

QTcpSocket *socket = new QTcpSocket(this);

// 连接到服务器
socket->connectToHost(QHostAddress::LocalHost, 8888);

// 连接信号
connect(socket, &QTcpSocket::connected, [this](){
    qDebug() << "已连接到服务器";
    socket->write("Hello Server");
});

connect(socket, &QTcpSocket::readyRead, [this](){
    QByteArray data = socket->readAll();
    qDebug() << "接收:" << data;
});

connect(socket, QOverload<QAbstractSocket::SocketError>::of(&QTcpSocket::error),
        [this](QAbstractSocket::SocketError error){
            qDebug() << "连接错误:" << error;
        });
```

### TCP 服务器

```cpp
#include <QTcpServer>
#include <QTcpSocket>

class TcpServer : public QTcpServer {
    Q_OBJECT
    
protected:
    void incomingConnection(qintptr socketDescriptor) override {
        QTcpSocket *socket = new QTcpSocket(this);
        socket->setSocketDescriptor(socketDescriptor);
        
        connect(socket, &QTcpSocket::readyRead, [socket](){
            QByteArray data = socket->readAll();
            qDebug() << "接收:" << data;
            socket->write("Echo: " + data);
        });
    }
};

// 启动服务器
TcpServer server;
if(server.listen(QHostAddress::Any, 8888)) {
    qDebug() << "服务器启动成功";
}
```

### HTTP 请求

```cpp
#include <QNetworkAccessManager>
#include <QNetworkRequest>
#include <QUrl>

QNetworkAccessManager *manager = new QNetworkAccessManager(this);

QUrl url("https://api.example.com/data");
QNetworkRequest request(url);

QNetworkReply *reply = manager->get(request);

connect(reply, &QNetworkReply::finished, [reply](){
    if(reply->error() == QNetworkReply::NoError) {
        QByteArray data = reply->readAll();
        qDebug() << "响应:" << data;
    } else {
        qDebug() << "错误:" << reply->errorString();
    }
    reply->deleteLater();
});
```

---

## QML 与 C++ 交互

### 暴露 C++ 类到 QML

```cpp
// myclass.h
#ifndef MYCLASS_H
#define MYCLASS_H

#include <QObject>

class MyClass : public QObject {
    Q_OBJECT
    Q_PROPERTY(QString name READ name WRITE setName NOTIFY nameChanged)
    
public:
    explicit MyClass(QObject *parent = nullptr);
    
    QString name() const;
    void setName(const QString &newName);
    
    Q_INVOKABLE void doSomething();
    
signals:
    void nameChanged();
    void customSignal(const QString &message);
    
private:
    QString m_name;
};

#endif // MYCLASS_H
```

```cpp
// myclass.cpp
#include "myclass.h"

MyClass::MyClass(QObject *parent)
    : QObject(parent), m_name("") {}

QString MyClass::name() const {
    return m_name;
}

void MyClass::setName(const QString &newName) {
    if(m_name != newName) {
        m_name = newName;
        emit nameChanged();
    }
}

void MyClass::doSomething() {
    emit customSignal("方法已调用");
}
```

```cpp
// main.cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>
#include <QQmlContext>
#include "myclass.h"

int main(int argc, char *argv[]) {
    QGuiApplication app(argc, argv);
    
    QQmlApplicationEngine engine;
    
    MyClass myObject;
    engine.rootContext()->setContextProperty("MyObject", &myObject);
    
    const QUrl url(QStringLiteral("qrc:/main.qml"));
    engine.load(url);
    
    return app.exec();
}
```

```qml
// main.qml
import QtQuick

Rectangle {
    width: 400; height: 300
    
    Text {
        text: "名字: " + MyObject.name
        anchors.centerIn: parent
    }
    
    MouseArea {
        anchors.fill: parent
        onClicked: {
            MyObject.name = "新名字"
            MyObject.doSomething()
        }
    }
}
```

---

## 最佳实践

### 1. 内存管理

```cpp
// ✅ 好的做法：使用父子关系自动管理
MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent) {
    QPushButton *button = new QPushButton("按钮", this);  // this 是父对象
    // 无需手动 delete，父对象销毁时自动释放
}

// ❌ 避免的做法：手动 new/delete
QPushButton *button = new QPushButton();
// ... 代码
delete button;  // 容易遗漏导致内存泄漏
```

### 2. 信号与槽的最佳实践

```cpp
// ✅ 使用 const 引用避免不必要的复制
signals:
    void dataReceived(const QString &data);

// ❌ 避免传递大对象的拷贝
signals:
    void dataReceived(QString data);

// ✅ 使用 Lambda 表达式处理复杂逻辑
connect(button, &QPushButton::clicked, [this](){
    // 处理逻辑
});

// ✅ 及时断开不需要的信号连接
disconnect(button, &QPushButton::clicked, this, &MainWindow::onClicked);
```

### 3. 使用 const 和引用

```cpp
// ✅ 好的做法
QString getText() const { return m_text; }

void setText(const QString &text) {
    m_text = text;
}

// ❌ 避免的做法
QString getText() { return m_text; }

void setText(QString text) {
    m_text = text;
}
```

### 4. 异常处理

```cpp
#include <QException>

try {
    // 可能抛出异常的代码
    if(someError) {
        throw std::runtime_error("错误信息");
    }
} catch(const std::exception &e) {
    qDebug() << "捕获异常:" << e.what();
}
```

### 5. 调试技巧

```cpp
// 使用 qDebug 输出调试信息
#include <QDebug>

qDebug() << "变量值:" << value;
qDebug().nospace() << "无空格输出";
qWarning() << "警告信息";
qCritical() << "严重错误";

// 使用 Q_ASSERT 进行断言检查
Q_ASSERT(pointer != nullptr);
```

### 6. 多线程编程

```cpp
#include <QThread>
#include <QObject>

class Worker : public QObject {
    Q_OBJECT
    
public slots:
    void doWork() {
        for(int i = 0; i < 1000000; ++i) {
            // 处理任务
        }
        emit resultReady();
    }
    
signals:
    void resultReady();
};

int main(int argc, char *argv[]) {
    QCoreApplication app(argc, argv);
    
    QThread thread;
    Worker worker;
    worker.moveToThread(&thread);
    
    QObject::connect(&thread, &QThread::started, &worker, &Worker::doWork);
    QObject::connect(&worker, &Worker::resultReady, &thread, &QThread::quit);
    QObject::connect(&thread, &QThread::finished, &app, &QCoreApplication::quit);
    
    thread.start();
    return app.exec();
}
```

---

## 常见问题解答

### Q: 如何编译 Qt 项目？
A: 使用 CMake 或 qmake：
```bash
# 使用 CMake
cmake -B build
cmake --build build

# 使用 qmake
qmake
make
```

### Q: 如何打包发布？
A: 
- Windows: 使用 `windeployqt` 工具
- Linux: 打包为 AppImage 或 deb 文件
- macOS: 创建 .dmg 或 .app 包

### Q: QML 和 Widgets 应该怎么选择？
A: 
- **QML**：现代 UI、移动应用、需要复杂动画
- **Widgets**：传统桌面应用、需要完整控件库

### Q: 如何处理国际化？
A: 使用 `QTranslator` 和 `.ts` 文件：
```cpp
QTranslator translator;
translator.load(":/translations/app_zh_CN.ts");
qApp->installTranslator(&translator);
```

---

## 资源链接

- **官方文档**: https://doc.qt.io/
- **Qt 论坛**: https://forum.qt.io/
- **GitHub Qt 示例**: https://github.com/qt/qtbase
- **在线教程**: https://www.qt.io/training

---

**祝你学习愉快！🎉**
