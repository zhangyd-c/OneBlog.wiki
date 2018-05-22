### 1. 准备工作
- 安装 JDK（1.7+）
- 安装 Maven (3.3.0+)
- 安装Redis服务 (3.0+)
- 安装 MySQL (5.6+)
- 安装 IDE (Idea、Eclipse等)

以上工具，可通过【[推荐软件、开发工具](https://www.zhyd.me/tool)】下载

### 2. 配置项目
1. 使用IDE导入本项目
2. 新建数据库`CREATE DATABASE dblog`;
3. 导入数据库`docs/db/dblog.sql`
4. 修改(`resources/application.yml`)配置文件
    - 数据库链接属性(可搜索`datasource`或定位到 **L.19** )
    - redis配置(可搜索`redis`或定位到 **L.69** )
    - mail配置(可搜索`mail`或定位到 **L.89** )
    - 【[七牛云](http://qiniu.com)】配置(见sys_config表中`qiniu_`开头的字段)    
        注：因为系统存在redis缓存，如果是第一次使用，可以直接修改sys_config表内容，如果不是第一次用，建议使用admin项目中的`系统配置`页面修改相关配置内容

### 3. 运行项目
 **三种运行该项目的方式** 

1. 项目根目录下执行`mvn -X clean package -Dmaven.test.skip=true`编译打包，然后执行`java -jar target/blog-web.jar`
2. 项目根目录下执行`mvn springboot:run`
3. 直接运行`BlogWebApplication.java`

（前台）浏览器访问`http://127.0.0.1:8443`    
（后台）浏览器访问`http://127.0.0.1:8085`

 **后台账户** 

_超级管理员_： 账号：root
密码：123456

_普通管理员_： 账号：admin
密码：123456

### 3. 常见的问题
[DBlog-常见问题](https://gitee.com/yadong.zhang/DBlog/wikis/DBlog-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)