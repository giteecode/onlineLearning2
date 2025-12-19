## 本项目完整源码是收费的  接毕业设计和论文

### 作者微信：grapro666 QQ：3642795578 (支持部署调试、支持代做毕设)

### 接javaweb、python、小程序、H5、APP、各种管理系统、单片机、嵌入式等开发

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt

**博客地址：
[https://blog.csdn.net/2303_76227485/article/details/156015675](https://blog.csdn.net/2303_76227485/article/details/156015675)**

**视频演示：
[https://www.bilibili.com/video/BV1sJqVBqEzM/](https://www.bilibili.com/video/BV1sJqVBqEzM/)**

**毕业设计所有选题地址：
[https://github.com/giteecode/allProject](https://github.com/giteecode/allProject)**

## 基于Java+Springboot+vue的在线学习系统(源代码+数据库+万字论文)
**项目编号：258**
## 一、系统介绍
本项目前后端分离，分为用户、教师、管理员3种角色(角色菜单可以自定义分配)。
### 1、用户：
- 登陆注册、学习课程、收藏课程、学习进度查看、记笔记、笔记收藏、在线考试、课程作业、下载课件、错题集、公告查询、留言、个人中心、密码修改
### 2、教师：
- 登陆注册、课程管理、章节管理、学生管理、学习进度查看、作业发布、课程答疑、讨论管理、考试管理、阅卷、笔记管理、个人中心、密码修改
### 3、管理员：
- 首页图表统计：用户、学生、教师总量，课程报名人数折线图和柱状图，学生性别饼状图
- 学校管理、专业管理、留言管理、课程管理、分类管理、笔记管理、考试中心、用户管理、通知公告、个人中心、角色管理、菜单管理、日志管理
### 7、亮点：
- 使用redis缓存token，既简化业务开发，又能支撑高并发、高可用的系统需求
- 使用echarts图表统计更直观地看出系统运行各项指标
## 二、所用技术
后端技术栈：
- Springboot3
- mybatisPlus
- mybatis
- redis
- Jwt
- shiro
- Mysql
- Maven

前端技术栈：
- Vue2
- Vue-router
- axios
- elementui
- echarts

## 三、环境介绍
基础环境 :IDEA/eclipse, JDK1.8, Mysql5.7及以上, Maven3.6, node14, navicat, redis5.0

所有项目以及源代码本人均调试运行无问题 可支持远程调试运行

## 四、页面截图
### 文档截图：
![contents](./picture/picture000.png)        
![contents](./picture/picture00.png)
### 1、用户：
![contents](./picture/picture1.png)
![contents](./picture/picture2.png)
![contents](./picture/picture3.png)
![contents](./picture/picture4.png)
![contents](./picture/picture5.png)
![contents](./picture/picture6.png)
![contents](./picture/picture7.png)
![contents](./picture/picture8.png)
![contents](./picture/picture9.png)
![contents](./picture/picture10.png)
![contents](./picture/picture11.png)
![contents](./picture/picture12.png)
![contents](./picture/picture13.png)
![contents](./picture/picture14.png)
![contents](./picture/picture15.png)
![contents](./picture/picture16.png)
![contents](./picture/picture17.png)
![contents](./picture/picture18.png)
![contents](./picture/picture19.png)
![contents](./picture/picture20.png)
![contents](./picture/picture21.png)
![contents](./picture/picture22.png)
![contents](./picture/picture23.png)
![contents](./picture/picture24.png)
![contents](./picture/picture25.png)
![contents](./picture/picture26.png)
![contents](./picture/picture27.png)
![contents](./picture/picture28.png)
![contents](./picture/picture29.png)
![contents](./picture/picture30.png)
![contents](./picture/picture31.png)
![contents](./picture/picture32.png)
### 2、教师：
![contents](./picture/picture33.png)
![contents](./picture/picture34.png)
![contents](./picture/picture35.png)
![contents](./picture/picture36.png)
![contents](./picture/picture37.png)
![contents](./picture/picture38.png)
![contents](./picture/picture39.png)
![contents](./picture/picture40.png)
![contents](./picture/picture41.png)
![contents](./picture/picture42.png)
![contents](./picture/picture43.png)
![contents](./picture/picture44.png)
![contents](./picture/picture45.png)
![contents](./picture/picture46.png)
![contents](./picture/picture47.png)
![contents](./picture/picture48.png)
![contents](./picture/picture49.png)
![contents](./picture/picture50.png)
![contents](./picture/picture51.png)
![contents](./picture/picture52.png)
![contents](./picture/picture53.png)
### 3、管理员：
![contents](./picture/picture68.png)
![contents](./picture/picture54.png)
![contents](./picture/picture55.png)
![contents](./picture/picture56.png)
![contents](./picture/picture57.png)
![contents](./picture/picture58.png)
![contents](./picture/picture59.png)
![contents](./picture/picture60.png)
![contents](./picture/picture61.png)
![contents](./picture/picture62.png)
![contents](./picture/picture63.png)
![contents](./picture/picture64.png)
![contents](./picture/picture65.png)
![contents](./picture/picture66.png)
![contents](./picture/picture67.png)
## 五、浏览地址
前台地址：http://localhost:3001

- 用户账号密码：wenxi/123456

- 用户账号密码：guxue/123456

后台地址：http://localhost:3000

- 教师账号密码：baiyi/123456

- 管理员账号密码：admin/123456

## 六、部署教程
1. 使用Navicat或者其它工具，在mysql中创建对应名称的数据库，并执行项目的sql文件

2. 使用IDEA/Eclipse导入learn_server项目，若为maven项目请选择maven，等待依赖下载完成

3. 修改application.yml里面的数据库配置,启动redis后src/main/java/com/ape/apeadmin/ApeAdminApplication.java启动后端项目

4. vscode或idea打开learn_front项目

5. 在编译器中打开terminal，执行npm install 依赖下载完成后执行 npm run serve,执行成功后会显示访问前台地址

6. vscode或idea打开learn_front_mange项目

7. 在编译器中打开terminal，执行npm install 依赖下载完成后执行 npm run serve,执行成功后会显示访问后台地址
