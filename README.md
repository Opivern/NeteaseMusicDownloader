# NeteaseMusicDownloader · 网易云音乐单曲下载器

基于 PyQt5 的桌面应用，输入网易云音乐歌曲 ID 并提供 `MUSIC_U` Cookie，即可按所选音质下载单曲到本地 `download` 文件夹。原 OpenPrepTools 0008 号工具，现独立维护。

> 本项目参考并改编自 [Suxiaoqinx/Netease_url](https://github.com/Suxiaoqinx/Netease_url/tree/main)，感谢原作者的分享。项目仅供学习与交流，请勿用于商业用途，并遵守目标平台的服务条款。

## 功能特点

- 输入歌曲 ID，选择音质（需先选择音质），下载单曲。
- 显示歌曲封面、歌名、歌手与歌词信息。
- 使用 `MUSIC_U` Cookie 访问需要登录的曲目/音质。
- 仅支持单曲下载，不提供批量或歌单下载。
- 发布工作流使用 Python 3.8 打包，兼容 Windows 7 及以上系统。

## 环境要求

- Python 3.8 及以上
- 依赖见 `requirements.txt`（PyQt5、requests、cryptography）

## 运行

```bash
pip install -r requirements.txt
python unetease_music_ui.py
```

## 使用说明

1. 登录网易云音乐网页版，从浏览器开发者工具中复制 `MUSIC_U` Cookie。
2. 启动程序后填入 Cookie，选择音质。
3. 输入歌曲 ID，点击下载，文件保存在 `download` 文件夹。

## 项目结构

| 路径 | 说明 |
|---|---|
| `unetease_music_ui.py` | PyQt5 图形界面入口 |
| `netease_music_core.py` | 网易云音乐接口与加密核心 |
| `163_music_download_docker/` | Docker 部署版本（独立 FastAPI 服务） |
| `.github/workflows/build.yml` | Windows 可执行文件构建与发布 |

## 自行编译

```bash
pip install requests PyQt5 cryptography pyinstaller
pyinstaller --name NeteaseMusicDownloader --onefile --windowed --icon=163.ico unetease_music_ui.py
```

## Docker

```bash
docker pull ghcr.io/hellohistory/163_music_download:v1.0.2
```

（旧版镜像保留在原作者镜像仓库；本组织暂未发布新镜像地址。）

## 许可证

[GPL-3.0](LICENSE)

## 相关链接

- 本仓库：<https://github.com/Opivern/NeteaseMusicDownloader>
- [Opivern 项目索引](https://github.com/Opivern/Index)
