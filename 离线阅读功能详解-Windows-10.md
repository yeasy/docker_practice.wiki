# 离线阅读功能详解 Windows 10

# 克隆仓库

## Docker v17.x

```bash
$ git clone -b pages --depth=1 https://github.com/yeasy/docker_practice.git
```

## 如果你想学习的 Docker 低于 1.13

```bash
$ git clone -b legacy-pages --depth=1 https://github.com/yeasy/docker_practice.git
```

# 启动容器

```bash
$ cd docker_practice

$ docker-compose up windows
```

之后打开浏览器，在地址栏输入 `127.0.0.1:4000` 即可开始阅读。

# 停止

在终端按 `Ctrl + c`

# 更新

由于本书内容一直在更新，请每次阅读时更新 git 仓库内容。

```bash
$ git fetch --depth=1 origin

$ git reset --hard origin/pages

# 如果你想学习的 Docker 低于 1.13 请替换为以下命令

$ git reset --hard origin/legacy-pages
```

更新之后启动容器

```bash
$ docker-compose up windows
```

之后打开浏览器，在地址栏输入 `127.0.0.1:4000` 即可开始阅读。
