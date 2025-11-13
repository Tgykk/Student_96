StudentManager_96
"A student management system for educational purposes"

StudentManager_96 🎓
一个基于 Python 的学生信息管理系统，专为教育机构设计。

功能特性
学生信息管理 成绩宿舍管理 专业班级信息管理 公告信息管理 文件信息管理 权限分配管理

配置要求
jdk1.8
node 16
mysql数据库 Redis

依赖配置要求
额外配置要求：Redis的安装和部署 安装文档：https://blog.csdn.net/weixin_44893902/article/details/123087435 只要按照步骤到这一步（安装后先别运行） 在Redis的安装目录下打开cmd窗口，然后执行命令来启动服务：（命令行窗口） .\redis-server.exe redis.windows.conf

安装步骤
使用idea进行运行，注意要分别打开，以new-student-enrollment-behind-master和new-student-enrollment-front-master为根目录打开。

先处理后端new-student-enrollment-behind-master 将文件pom.xml 通过maven进行重构 然后运行测试

然后处理前端数据 先在以项目为根目录的命令行中执行 nvm use 16切换node到指定类型（node 和 npm都要有）
然后执行npm install -g @vue/cli@4.4.4 执行npm install sass sass-loader --save-dev 再执行npm install 最后执行：npm run dev 进行运行测试

先运行后端 再在Redis的安装目录下打开cmd窗口，然后执行命令来启动服务： .\redis-server.exe redis.windows.conf 再运行前端

最后在前端中点击跳出的网址就可以访问了

克隆仓库
bash git clone https://github.com/你的用户名/StudentManager_96.git cd Student_96

项目结构
StudentManager_96/ ├── student_manager.py # 主程序入口 ├── models.py # 数据模型定义 ├── database.py # 数据库操作 ├── grade_manager.py # 成绩管理模块 ├── utils/ # 工具函数 │ ├── init.py │ └── validators.py ├── tests/ # 测试文件 │ ├── test_models.py │ └── test_database.py ├── README.md # 项目说明 └── LICENSE # 许可证文件
