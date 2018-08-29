* 下载&安装Git LFS

1. 官方网址[在这里](https://git-lfs.github.com/) 

2. 安装

* 操作

1. 在将要push的仓库里重新打开一个bash命令行：git lfs install

2. 跟踪一下你要push的大文件的文件或指定文件类型：git lfs track "*.tgz" 

（当然还可以直接编辑.gitattributes文件）

3. 其余的工作就是按照正常的 add , commit , push 流程就可以了