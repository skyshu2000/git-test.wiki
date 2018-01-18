# test page 1

test page

# 第一部分总结

截止《07_01-大型程序的结构》这篇笔记结束，《Flask Web开发 - 基于Python的Web应用开发实战（Flask Web Development: Developing Web Applications with Python）》教程的第一部分内容已经介绍完毕。

以下是本人学习此部分的小结。

## 1. 一次访问的过程

站在一个用户角度，一次访问的过程就是在浏览器中输入访问的地址，回车后，看到浏览器的页面变化

```
sequenceDiagram
浏览器->>服务器: http://127.0.0.1:5000
服务器->>浏览器: index.html
```

## 2. Flask网站程序的处理过程
作为服务器处理这个的Flask网站程序在做什么，首先要在接收到网址以后知道给谁来处理，这就涉及到路由和视图函数。
- 路由将输入的网址进行分拣，决定分发给那个视图函数来处理
- 视图函数在接到分发过来的处理请求后，经过渲染，返回回去，就是浏览器收到的网页文件。

```
sequenceDiagram
浏览器->>服务器: http://127.0.0.1:5000
服务器->>Flask App: http://127.0.0.1:5000
Flask App->>Flask路由: 发送给路由，由路由确定向哪个视图函数发送处理请求
Flask路由->>index()视图函数: 分拣请求，决定发送给index()视图函数
index()视图函数->>Flask App: 处理请求，渲染文件，返回渲染后的index.html文件
Flask App->>服务器: 返回index.html文件
服务器->>浏览器: index.html

```
在上面的流程中，可以看到Flask App最主要依赖的两个外部库： Jinja2 模板引擎和 Werkzeug WSGI 套件。
- Werkzeug WSGI 套件：就是用来进行路由处理。
- Jinja2 模板引擎：渲染返回给浏览器的网页文件。

## 3. 那些扩展
为了实现管理的高效，相应产生了很多的Flask扩展，在某一个细节的处理上更好的完成处理任务：
- Flask-Script: 方便实现命令行的调用
- Flask-Bootstrap: 方便实现渲染效果的主题风格
- Flask-Moment：方便处理日期时间的国际化和本地化
- Flask-WTF：方便实现表单的生成、提交和处理
- Flask-SQLAlchemy：方便实现数据库的集成和网站数据模型的处理
- Flask-Migrate：方便实现数据库的备份和迁移
- Flask-Mail：方便实现邮件发送的处理
- Flask-Celery：方便实现分布式任务的处理

这些扩展都是为了方便Flask App在某一方面的处理、管理和维护的需要进行的程序扩展功能。

对于这些扩展程序的安装，都可以使用pip工具。

## 4. 大型程序的结构
对于简单的网站，当然都可以写到一个程序文件中，但是为了开发和维护的效率，对于大型程序，要有一个结构的规范：

```
|-flask项目根节点  
    |-app/  # 该文件夹，用于存放所有本项目的资源
        |-templates/  # 该文件夹，用于存放所有模板文件
        |-static/  # 该文件夹，用于存放所有静态资源文件
        |-main/  # 该文件夹，用于存放所有视图函数、错误处理和表单处理
            |-__init__.py  # 该文件，用于存放蓝本
            |-errors.py  # 该文件，用于存放错误处理
            |-forms.py  # 该文件，用于存放表单处理
            |-views.py  # 该文件，用于存放视图函数
        |-__init__.py  # 该文件，用于存放App程序包的构造函数，使用工厂函数返回创建的程序示例
        |-email.py  # 该文件，用于存放邮件处理
        |-models.py  # 该文件，用于存放数据模型处理
    |-migrations/  # 该文件夹，用于存放数据库迁移备份
    |-tests/  # 该文件夹，用于存放测试程序
        |-__init__.py
        |-test*.py
    |-venv/  # 该文件夹，用于存放虚拟环境
    |-requirements.txt  # 该文件，用于存放所有程序依赖设置信息
    |-config.py  # 该文件，用于存放所有配置环境信息
    |-manage.py  # 该文件，用于存放app访问入口
```



