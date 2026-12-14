---
title: Final
titleEn: Final
description: 每年期末的 scope 都不一样，这篇只按今年的范围整理。和期中、平时笔记重合的地方，按今年的章节归到一起。Chapter 7 今年不考。
descriptionEn: The final scope changes every year. This note follows this year's scope only. Overlaps with the midterm and earlier notes are regrouped under this year's chapters. Chapter 7 is not included.
type: note
attachments:
  - label: PDF
    file: /uploads/enterprise-final.pdf
grade: year-4
semester: fall
course: enterprise-system-application-development
date: 2026-12-09
order: 5
published: true
---

考试时间：2026/12/09（周三）10:00–13:00，E810 课室。

今年范围是 Chapter 1 到 Chapter 6。Chapter 7 不考。sample exam 只参考题型，不作为答案。

## Chapter 1. Enterprise software 和 consumer software

简答题，整段要背。sample exam 里这一块大约 15 分。

### Non-Functional Requirements

| | Consumer | Enterprise |
| --- | --- | --- |
| Scalability | Horizontal。加服务器，扛突然爆红、并发很高的流量。 | Vertical，而且可预测。按合同里的用户数、交易量提升单机。 |
| Availability | 通常也很高（99.9%），但宕几分钟用户能接受，比如 Instagram 停 5 分钟。 | 99.99% 以上，业务不能停：发不出工资、出不了货。要 24/7/365，还要 HA/DR。 |
| Consistency | 最终一致就行。点赞数暂时不准，不影响业务。 | 财务和订单必须严格 ACID。不能“最终”才从账户里扣钱。 |

**ACID**

| 字母 | 含义 |
| --- | --- |
| Atomicity 原子性 | 一笔事务里的操作要么全部完成，要么全部不做。 |
| Consistency 一致性 | 事务结束后，数据仍符合业务规则。余额不能变成负数，订单总额必须等于各明细之和。 |
| Isolation 隔离性 | 同时进行的事务互不干扰。 |
| Durability 持久性 | 事务一旦提交，结果就永久保存，不受宕机影响。 |

### Security & Compliance

- **Consumer**：重点是数据隐私（GDPR/CCPA）、密码，以及防止账号被接管。登录常常是社交账号的 OAuth2，比如 Google、Facebook。
- **Enterprise**：重点是 zero-trust、边界安全和审计。
  - 要有 RBAC（按角色）和 ABAC（按属性）。
  - 必须留审计：谁、何时、做了什么、为什么。医疗看 HIPAA，财务看 SOX，支付看 PCI-DSS。
  - 登录接公司的 LDAP / Active Directory，做 SSO，不用社交登录。

### Integration & Interoperability

- **Consumer**：多半是独立应用。对外主要接标准 API，比如 Stripe 收款、Google Maps 定位。生态比较小。
- **Enterprise**：没有一个企业应用是孤岛。要接：
  - 遗留系统（大型机、COBOL），走 SOAP/XML 或文件传输（SFTP）。
  - 其他企业模块：ERP、CRM、SCM。
  - ESB，或 JMS/Kafka 这类消息队列，跨部门异步同步数据。
- 结果：它是 system of record，不只是 system of engagement。

## Chapter 2. Enterprise Architectures

### Definitions

- Enterprise Architecture（EA）是设计和治理一个组织的 IT 版图和业务流程的结构化方法。目标是让基础设施、应用和信息对齐业务目标。
- EA 给出组织的整体视图，方便判断现在和以后该怎么走。
- EA 是一个持续的过程，不是一次活动，也不是一个项目。
- EA 是企业系统的模型，写出设计企业系统时要用的原则、指引和规则。

### Different layers of EA

sample exam 原来问 “style 是什么，列出三种”。今年改成：enterprise architecture 是什么（1 分），列出四层（2 分）。再描述其中一层（2 分）。

四层：

- **Business Architecture**：业务流程、信息流、治理结构。看清企业怎么运转，哪里该改。
- **Data Architecture**：数据资产、数据关系和数据流。把数据当成战略资产来管。
- **Application Architecture**：应用组合、接口和集成点。给应用的开发、维护和退役一条路线。
- **Technology Architecture**：硬件、网络和安全基础设施。给技术环境一张蓝图。

### Layering, multi-tiers

分层是把复杂系统拆开最常用的办法。

**2-tier**：客户端直接找服务器。Client → Server。常见于简单局域网。

- Client：用户端，发起请求。例如 Mail Client、BI 桌面端。
- Server：提供服务或存放数据。例如 Mail Server、Database Server。

**3-tier**：中间加一层业务。表示层 → 业务逻辑层 → 数据层。

- Client：Web browser 或 ERP Client，负责人机界面和发请求。
- 中间的 server：Web Server 或 Application Server，接收请求并处理业务，比如算订单、验权限。
- 后面的 server：Mail Server 或 Database Server，提供具体服务或保存数据。

**n-tier**：多于三部分，应用逻辑分布在两个或更多 server 上。

- Web browser：客户端。
- Web Server：接收网页请求。
- Application Server（ERP）：跑业务逻辑。
- Database Server：保存数据。

## Chapter 3. JEE

### What is JEE

三句要能默写：

- Java EE platform 给开发者一套强的 API，同时缩短开发时间、降低应用复杂度、提高性能。
- Java EE 是一组规范：企业应用该怎么建、该包含哪些组件。
- 实现是 Application Server，例如 GlassFish、Payara。

### Applications, containers, application servers

- Java EE 应用由组件组成。组件是自包含的功能单元，装进某一层，再和其他组件通信。
- Container 是组件和底层平台功能之间的接口。
- Application server 托管应用，跑在 Web server 后面，几乎总是在数据库前面。

一个典型的 Web Java EE 应用有四层：

| 层 | 里面有什么 |
| --- | --- |
| Client Tier | 网页、application client |
| Web Tier | Servlet、JSP、JSF |
| Business Logic Tier | EJB |
| EIS Tier | JDBC、JPA、Web Services |

容器：

- Web / servlet container 管网页、Servlet、JSP、JSF 的执行。大多数应用服务器都有，比如 Tomcat。
- Java EE / EJB container 管 EJB、JMS 等，装在比较“重”的服务器里，比如 GlassFish。

Application server 里通常还有：Web server 连接器、编程语言运行时、运行库、数据库连接器，以及部署、配置、管理和把这些组件接到主机上的管理代码。

## Chapter 4. Java Servlet

### Definition

- Servlet 用请求–响应模型，在网络上提供一项服务。
- 它是服务器端模块，一般用来处理请求并返回响应。
- 规范上 Servlet 可以响应任何请求。Web 应用里，Servlet 技术定义的是 HTTP 专用类。

### Lifecycle

从创建到销毁：加载 → 创建 → 初始化 → 服务 → 销毁。

1. **加载**：类加载器加载 Servlet 类。Web 容器第一次收到这个 Servlet 的请求时，把它载入容器（如 GlassFish）。
2. **创建实例**：加载之后创建实例。一次生命周期里只创建一次。
3. **`init()`**：实例创建后调用 `init()`，从“已创建”进入“已初始化”。这一步结束才能处理请求。
4. **`service()`**：处理客户端请求。生命周期的大部分时间都在这里。第一个、第二个、第三个请求都再进 `service()`，所以图上是一个循环。
5. **`destroy()`**：结束生命周期。调用之后不再处于已初始化状态。

### Coding servlet

考试会给一个 HTTP 请求和期望的输出，让你写 Servlet：把参数读进来，再写出响应。稿子里的例子只做两件事：设置 `Content-Type`，再把 HTML 写出去。

```java
package demo;

import javax.servlet.http.*;
import java.io.*;

public class ExampleServlet extends HttpServlet {
    @Override
    public void doGet(HttpServletRequest request, HttpServletResponse response)
    throws IOException {
        response.setContentType("text/html");
        PrintWriter out = new PrintWriter(response.getWriter());
        out.println("<html>");
        out.println("<head><title>Example</title></head>");
        out.println("<body>Hello, World!</body>");
        out.println("</html>");
        out.close();
    }
}
```

## Chapter 5. Advanced Enterprise Software Development

### Software framework vs. Library

Framework 把常见模式抬到更高一层，方便复用。它是软件的一层抽象，提供可以按需要改的通用功能；也是一块可复用的模块，用来做应用、产品和方案。它概括的是共同的任务和工作流。

| | Library | Framework |
| --- | --- | --- |
| 是什么 | 一组可复用的函数，供你的程序使用 | 一段规定项目架构的代码 |
| 作用 | 参与程序的链接和绑定 | 给出搭建和部署程序的标准做法 |
| 调用关系 | 你的代码调用 library | Framework 调用你的代码 |
| 例子 | `javax.awt`：Java 的二维图形库 | JSF：负责视图的框架 |

### MVC, JSF, JavaBeans, Managed Beans

MVC 把界面、业务和数据拆开，方便复用、扩展和维护。

| | 做什么 | 常见对应 |
| --- | --- | --- |
| Model | 管应用的数据和行为 | JavaBean |
| View | 把数据展示给用户 | JSP、HTML |
| Controller | 处理页面事件，决定下一页；调用业务服务拿到 Model，再转到下一个 View | Java Servlet |

**JSF**（JavaServer Faces）是 Java EE 的标准 Web 框架，在服务器端用组件建网站。它本身就是 MVC：把行为和页面分开。它直接建在 Servlet API 上面，跑在 servlet container 里。

**JavaBean**

- 暂时保存事务数据。
- 把表或一笔事务映射成数据结构。
- 用 setter 限制数据的范围和格式。
- 任何情况下都不该把页面内容和业务逻辑写进去。

**Managed Bean**

- 就是一个普通的 JavaBean 类。
- 常用来装表单数据，也可以放业务逻辑。
- 由 JSF 创建和管理。

### Service Oriented Architecture

SOA 是一种设计风格：应用组件通过网络上的通信协议，把服务提供给其他组件。

**Monolithic**

| Pros | Cons |
| --- | --- |
| 开发简单 | 应用变大以后非常复杂（稿子里的例子是 FTGO） |
| 做大改动比较容易 | 大到没有一个开发者能完全看懂 |
| 测试直接 | 整次部署又长又吃力 |
| 部署直接 | |
| 扩展容易 | |

**Microservices** 用来简化大型、复杂的企业应用。应用必须拆成软件模块（去中心）。微服务把 service 当作模块单位。一个 service 有自己的 API，独立做一小件事，可以分开部署、分开扩展。

好处：

- 大型复杂应用可以持续交付、持续部署。
- 服务小，好维护。
- 可以独立部署、独立扩展。
- 每个服务可以放到最合适的硬件上（CPU、内存等）。
- 团队可以自己做决定。
- 方便试新技术。

坏处：

- 服务边界不好划。
- 分布式系统让开发、测试、部署都变复杂。
- 跨多个服务的功能要小心协调。
- 什么时候改成微服务，这个决定本身就难。
- 数据可能重复。

## Chapter 6. Databases / Data Management

### What is JDBC

JDBC 让 Java 应用连上关系型数据库。Java Database Connectivity API 提供行业标准、不绑某一种数据库的连接，对象包括关系数据库、电子表格和平面文件。

API 分两截：给应用程序员用的 JDBC API，以及连到数据库服务器的底层 API（JDBC Driver）。

### Types of JDBC drivers

| Type | 路径 | 优点 | 缺点 |
| --- | --- | --- | --- |
| Type 1 Bridge | JDBC → Bridge → DSN → ODBC → 数据库。Java 先交给本机 ODBC，再由 ODBC 连库。每台客户机都要装 ODBC，并设一个指向目标库的 DSN。 | 能访问大多数数据库引擎，例如 SQL Server、Access、Excel、AS/400。 | 不是纯 Java，不能跨平台，只适合 Windows 和 Solaris。调用要绕进 ODBC，四种里最慢。客户端必须装 ODBC，不适合独立应用。Sun 的这种驱动只适合试验，或没有别的驱动时用。 |
| Type 2 Native API | JDBC → Native Driver → Native API → 数据库。部分用 Java 写成，把 JDBC 调用转成数据库客户端自己的接口（C、C++），例如 Oracle、MySQL、DB2 的客户端库。 | 不经过 ODBC，比 Type 1 快，还能用数据库引擎自带的一些高级功能。 | 必须装数据库客户端软件。不是每个数据库都提供客户端库。驱动跟操作系统绑定。 |
| Type 3 Middleware | JDBC → Type 3 Driver → Middleware → 一个或多个数据库。纯 Java。客户端用 socket、RMI、web services 把请求交给中间件，中间件再转到目标库。这是三层访问。 | 最灵活、最好扩展。库放在中间件里，客户机不用装数据库软件和驱动。纯 Java，适合 Web，能同时访问多个库。还支持缓存、负载均衡，以及过滤、阻断、日志、审计。 | 要另外安装并维护一台中间件服务器，实现中间件的编程也更多。 |
| Type 4 Thin Driver | JDBC → Thin Driver → 数据库。纯 Java，用 Java 的网络库直接和厂商的数据库服务器通信。 | 完全用 Java 写成，最适合 Web。转换层最少，性能好。客户端和服务器都不用另装专门软件。需要的是支持 Java 的数据库库和 JDBC 库。 | 每种数据库、每种语言都要自己的库（DLL、JAR）。不是所有数据库都为 Java 提供了这些 jar，例如 db2.jar、mysql.jar、oracle.jar、postgres.jar。 |

### Coding JDBC

写程序访问数据库：先连接，再 statement，再跑查询，再取结果。顺序是 connection → statement → result。

```java
import java.sql.*;

public class JDBCExample {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/shopping";
        String user = "liamli";
        String pass = "123456";
        try {
            Class.forName("com.mysql.jdbc.Driver");
            Connection conn = DriverManager.getConnection(url, user, pass);
            Statement stmt = conn.createStatement();
            ResultSet rs = stmt.executeQuery("SELECT * FROM shopping.students");
            while (rs.next()) {
                System.out.println(rs.getString(1));
            }
            stmt.close();
            conn.close();
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException ex) {
            System.out.println("Fail to connect the database");
        }
    }
}
```
