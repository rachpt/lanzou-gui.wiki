# 使用说明
1. 无需账号，即可使用链接提取与下载功能；
2. 首次登录后，下次打开软件会自动登录(已经实现异步登录 :zap:)，对了登录信息直接使用二进制存储在 `config.pkl` 文件中(v0.0.8与以前的版本不兼容！)；
3. 如果提示登录成功，但是没有显示文件，可能需要手动重新登录以下；
4. 单个文件下载是单线程的，对于批量下载，默认同时下载文件数为3，文件夹与文件一样在一个线程里面下载；
5. 文件上传功能除了通过窗口对话框选择文件，还可以直接拖拽文件到软件界面。和下载一样只有一个较简单的状态栏提示状态，后期会做一个独立的任务管理界面；
6. 如果需要上传大于100MB文件：对于 windows 用户，直接从源码运行，需要自己下载 [rar.exe](https://www.lanzous.com/i8m39mj
) 放置软件根目录，非windows用户需要确保 `rar` 的安装路径是 `/usr/bin/rar`，或者自己设置rar的路径(v0.0.9 及以后不需要)；
7. 回收站已经完成(v0.1.0)，支持批量删除与还原；
8. 软件关闭到系统托盘需要自行设置开启，默认未开启；
9. 用户文件界面、回收站可以使用 `F5` 键快速刷新，其他快捷键见软件界面；
10. 软件启动后，会后台检查是否有新版本，有则会提示，也可以在关于界面手动点击版本号，检测更新；
11. 界面预览 https://gitee.com/rachpt/lanzou-gui/wikis/Linux-KDE-Interface-Preview
12. 开发功能与进度：https://github.com/rachpt/lanzou-gui/projects/1
# 常见问题
- [上传文件 错误7071](https://github.com/rachpt/lanzou-gui/issues/1)，分卷后缀被lanzou拉黑，自己修改成其他标识符

- [无法登录，有滑动验证](https://github.com/zaxtyson/LanZouCloud-API/pull/2#issuecomment-569181530)，请使用Cookie登录

- ~~如果在使用过程中网络发生中断等错误会导致程序闪退，因为 API 近期会升级有较大改动，这里就先这样~~，现在应该不会了。

# Pyinstaller 打包

使用 [Pyinstaller](https://github.com/pyinstaller/pyinstaller) 打包应用命令：
```sh
python.exe "D:\pyinstaller\pyinstaller.py" -Fw --hidden-import=PyQt5.sip -i ".\lanzou-gui\application_icon.ico" --version-file ".\lanzou-gui\pyinstaller_version_info.txt" .\lanzou-gui\main.py

```
_注意使用最新的`develop`分支的 pyinstaller，别用 pip 里面的版本。_

生成的 exe 文件在 `dist` 文件夹，注意复制源文件夹的 `icon`、`background.png`、[rar.exe](https://www.lanzous.com/i8m39mj
) 到同级文件夹。

- `-F` 表示生成单文件版，`去掉 F`表示打包文件夹版本，推荐文件夹版本，启动速度更快。
