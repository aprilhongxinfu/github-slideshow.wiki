作为一个新手，在初次下载eclipse时发现网上的教程太乱太杂，有的根本就不对，故下载完成后自己来整理了一篇。
1. 官网（**https://www.oracle.com/index.html**）下载jdk，**注意版本不要下错了！**
2. 安装jdk
公共JRE-此功能及所有子功能将安装在本地硬盘上
3. 右键此电脑-属性-高级系统设置-高级-环境变量
4. **增加系统变量**（此步骤非常非常重要！是系统变量，下面的框！）
新建-变量名：JAVA_HOME 变量值：第2步的安装位置
新建-变量名：CLASSPATH 变量值：**.;%JAVA_HOME%\lib;%JAVA_HOME%lib\tools.jar**（全部原封不动！）
双击path 新建 **%JAVA_HOME%\bin和%JAVA_HOME%\jre\bin**
5. 点击确定关闭两个窗口
6. 检验（成败在此一举！）
打开cmd 输入java -version 如果出现版本信息，恭喜你成功啦！
否则，sorry，第4步重来一次
7.官网下载eclipse https://www.eclipse.org/ 安装自己想要的就好啦