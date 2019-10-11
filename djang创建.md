# ubuntu 安装 django创建项目

## django安装
### pip安装
    pip install Django
### 源码安装方法
[下载源码包：](https://www.djangoproject.com/download/)
> 输入以下命令并安装：

    1. tar xzvf Django-X.Y.tar.gz    # 解压下载包
    2. cd Django-X.Y                 # 进入 Django 目录
    2. python setup.py install       # 执行安装命令

## django项目创建
>进入我们的站点目录，创建 Django 项目:
    django-admin.py startproject testdj   #创建项目
    cd testdj   #进入项目
    python manage.py startapp myapp  #创建app
    python manage.py runserver   #运行项目



