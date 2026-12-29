# 校园二手物品交易系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/45909) · [GitHub](https://github.com/ouyangxiaobai/campus-secondhand-jsp) · [Gitee](https://gitee.com/asdfasdasdfe/campus-secondhand-jsp)

校园用户可以按分类浏览闲置物品，查看详情并留言。分类、物品和收藏分别存放在 wpfl、secondhand、scj 表中。后台提供商品及站点内容维护入口。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 校园交易首页

![校园交易首页](docs/1.png)

### 闲置物品列表

![闲置物品列表](docs/2.png)

### 物品详情与留言

![物品详情与留言](docs/3.png)

### 管理端列表

![管理端列表](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE second_hand123 CHARACTER SET utf8mb4;
USE second_hand123;
SOURCE schema.sql;
~~~

## 部署应用

按动态 Web 工程导入，设置 src 为源码目录、WebContent 为站点根目录。在 [连接池配置](src/dbconnection.properties) 填写本机数据库账号，并为 Tomcat 进程设置同一账号的 DB_USERNAME 和 DB_PASSWORD。[CommDAO](src/dao/CommDAO.java) 也会直接建立连接，两处库名须一致。后台入口为 /secondhand/admin/login.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/secondhand`，访问 `http://localhost:8080/secondhand/`。请勿将本机数据库口令提交到仓库。

## 功能检查

创建测试分类和两个虚构账号，分别执行发布、浏览、收藏及留言操作，核对前台展示和后台记录。用户上传目录未随源码提供，请在本机配置可写目录。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
commons-collections-2.1.1.jar
commons-dbcp.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-pool.jar
jtds-1.2.5.jar
jxl.jar
mysql-connector-java-8.0.11.jar
sqljdbc4.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
