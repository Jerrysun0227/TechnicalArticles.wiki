1.添加开机启动项
* Dash 输入"start"，打开Startup Applications
* Terminal中输入gnome-session-properties，打开Startup Applications

2.安装/卸载DEB文件
* 安装：sudo dpkg -i xxxx.deb
* 卸载：sudo dpkg -r xxxx
* 查找：sudo dpkg -l *chrome*

3.添加用户且分配group
* 添加用户：adduser example_user
* 添加用户到sudo group：adduser example_user sudo

