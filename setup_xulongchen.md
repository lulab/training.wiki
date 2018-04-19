#17' Ph.D Longchen Xu

## Setup

---

### Homebrew

---

在Linux中，我们通常使用apt-get命令进行下载，而在Mac OS中，并无apt-get命令，我们可以使用Homebrew代替。Homebrew是一款Mac OS平台下的软件包管理工具，拥有安装、卸载、更新、查看、搜索等很多实用的功能。简单的一条指令，就可以实现包管理，而不用你关心各种依赖和文件路径的情况，十分方便快捷。

#### 安装

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

#### 使用

```
$ brew install wget
$ brew uninstall wget
```

这样，就可以方便地使用Homebrew来管理软件包了。

##

### Jupyter Notebook

---

服务器上Jupyter Notebook的具体使用方法，在Team 2的分享中已经提及，我现在介绍一下本地使用的方法，以及分享一个关于找回误删Notebook的小技巧。

#### 本地使用

通过pip或Anoconda安装好Jupyter Notebook之后，在终端输入

```
$ jupyter notebook
```

即可在Chrome中打开Jupyter页面（推荐将默认浏览器设置为Chrome），然后可以在页面上方便的运行检查及修改代码。

#### 更改Jupyter起始目录

直接运行jupyter之后，工作目录是输入命令时所在的目录，如果想修改起始目录，使得每次启动都在特定目录的话，可以如下操作：

* 在终端输入命令

```
$ jupyter notebook --generate-config
```

* 在`~/.jupyter` 中的文件找到文件 `jupyter_notebook_config.py`

* 用编辑器打开找到`c.NotebookApp.notebook_dir = ‘ ’`，将目标路径填入`‘ ’`中即可。

#### 找回误删Notebook

找回误删的Notebook，需要用到Chrome的缓存功能，我们需要进入Chrome的缓存目录

```
$ cd ~/Library/Caches/Google/Chrome/Default/Cache
```

然后，搜索关键词`keyword`

```
$ fgrep -rl keyword *
```

这样，可以找到缓存文件中所有包含`keyword`的文件，将这些文件拷出来到jupyter工作目录，重命名为`filename.ipynb`，用编辑器打开，删除掉`{ "cells":`之前以及 `"nbformat": 4, "nbformat_minor": 2}`之后的内容，再打开jupyter notebook，加载找回的文件即可。


