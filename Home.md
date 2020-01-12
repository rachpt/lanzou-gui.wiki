# 使用说明
1. 无需账号，即可使用链接提取与下载功能；
2. 首次登录后，下次打开软件会自动登录(可能会因为网络原因，登录耗时较长二迟迟没有显示软件界面，后续会加入异步登录)；
3. 如果提示登录成功，但是没有显示文件，可能需要手动重新登录以下；
4. 单个文件下载是单线程的，对于批量下载，同时下载文件数为3，后续会开放设置；
5. 目前文件上传功能是阻塞型的，也就是上传文件时啥都不能干，除非上传完成，目前下载已经是异步的了；
6. 如果需要上传大于100MB文件：对于 windows 用户，直接从源码运行，需要自己下载 [rar.exe](https://www.lanzous.com/i8m39mj
) 放置软件根目录，非windows用户需要确保 `rar` 的安装路径是 `/usr/bin/rar`，后续会开放设置；
7. 回收站目前还没有完成，敬请期待。

# 常见问题
- [上传文件 错误7071](https://github.com/rachpt/lanzou-gui/issues/1)

- [无法登录，有滑动验证](https://github.com/zaxtyson/LanZouCloud-API/pull/2#issuecomment-569181530)

# Pyinstaller 打包

使用 [Pyinstaller](https://github.com/pyinstaller/pyinstaller) 打包应用命令：
```sh
python.exe "D:\pyinstaller\pyinstaller.py" -F -w -i ".\lanzou-gui\application_icon.ico" --version-file ".\lanzou-gui\pyinstaller_version_info.txt" .\lanzou-gui\main.py
```
_注意使用最新的`develop`分支的 pyinstaller，别用 pip 里面的版本。_

生成的 exe 文件在 `dist` 文件夹，注意复制源文件夹的 `icon`、`background.png`、[rar.exe](https://www.lanzous.com/i8m39mj
) 到同级文件夹。

- 如果加入参数 `-w`，也就是抑制控制台，因为 上传大文件会使用 rar.exe 而弹出黑窗。
