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

###### 考试须知：
**2026/12/09 (WED) 10:00-13:00 E810 課室  **

###### Chapter 1 <font style="color:#DF2A3F;">Distinction</font><font style="color:rgb(0,0,0);"> between enterprise software and consumer software【背诵】</font>
1. **<font style="color:rgb(0,0,0);">Non-Functional Requirements </font>**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796097278233-e9d9871a-5c4a-40d8-9353-36e1163ddc40.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796097291088-18247405-1336-4a97-a7a6-3fadcc3af7ec.png)

**Consumer**

1. **Scalability - Horiztontal**
    - **横向扩展（加更多服务器**）
    - 流量不可预测（例如突然爆红）
2. **Availability：**
    - 偶尔宕机几分钟用户能接受
3. ** Consistency：**最终一致即可（如，用户看到的点赞数可能暂时不准确）；不影响业务

**Enterprise**

1. **Scalability - Vertical & Predictable **
    - **垂直扩展（提升单机性能）**
    - 用户量可预测（合同里写了多少员工、交易）
2. ** Availability：99.99%+. **Downtime means halted business operations  
3. ** Consistency：**
    - 必须严格 ACID

**【拓展】**

| 字母 | 含义 |
| :---: | :---: |
| Atomicity 原子性 | 一笔事务里的操作要么全部完成，要么全部不做 |
| Consistency 一致性 | 事务结束后，数据仍符合所有业务规则（账户余额不能变成负数，订单总额必须等于各明细之和） |
| Isolation 隔离性 | 同时进行的事务互不干扰 |
| Durability 持久性 | 事务一旦提交，结果就永久保存，不受宕机影响 |


2. **<font style="color:rgb(0,0,0);">Security & Compliance </font>**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796097300571-bf8772f1-93a3-4270-bb4f-96c8f2355106.png)

3. **<font style="color:rgb(0,0,0);">Integration & Interoperability（互操作性）</font>**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796097310642-b38ab3c6-417c-41db-a55f-a9d907323849.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796097327128-289a0e56-92ad-458e-9a1f-a1f56543f9d9.png)

参考 sample_exam：考察为简答题。全部内容背诵，分值约为 15 分

###### <font style="color:rgb(0,0,0);">Chapter 2 Enterprise Architectures </font>
1. **<font style="color:rgb(0,0,0);">Definitions 【背】</font>**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796105867500-ff20f48f-e80d-4d34-8056-45174153609e.png)

2. **<font style="color:rgb(0,0,0);">Different layers of EA </font>**

sample_exam : 

① Explain what the enterprise architecture style is and list three different styles.

-> Explain what the enterprise architecture is?(1), and list four different layers.(2)

②Describe one of the styles that you list in the previous question. -> describe(2)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796105884947-e5549fb4-9903-4871-8ade-11218fd2a6a6.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796105894538-130c1427-df6a-4b39-baf4-b93458bd2bf8.png)

3. **<font style="color:rgb(0,0,0);">Layering, multi-tiers </font>**

<font style="color:rgb(31,35,40);">Layering is one of the most common techniques that software designers use to break apart a complicated software system.</font>

    1. <font style="color:rgb(0,0,0);">Number of tiers (</font>**<font style="color:rgb(0,0,0);">possible number</font>**<font style="color:rgb(0,0,0);">)</font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796106063287-be39416d-c98f-4bcb-84ef-0c54ba207da6.png)

1.  **<u>两层架构</u>**：客户端直接找服务器  |  Client → Server  
2.  **<u>三层架构</u>**：中间增加业务服务器  |  表示层 → 业务逻辑层 → 数据层   
    - **客户端**：显示界面、接收用户操作
    - **应用服务器**：执行订单计算、权限验证等业务逻辑
    - **数据库服务器**：保存和查询数据

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796106097017-181fce42-e0cd-4699-9b90-9bef9afaf1a2.png)

    2. **Functions, roles of tiers**
+ **2-tier（1 个 client + 1 个 server，常见于简单局域网）**
    - Client：用户端，发起请求。例如 Mail Client、BI 桌面端。
    - Server：提供服务或存放数据。例如 Mail Server、Database Server。
+ **3-tier（1 个 client + 2 个 server）**
    - Client：Web browser 或 ERP Client，负责人机界面和发出请求。
    - 中间的 server：Web Server 或 Application Server (ERP)，接收请求并处理业务。
    - 后面的 server：Mail Server 或 Database Server，提供具体服务或保存数据。
+ **n-tier（多于 3 个部分，应用逻辑分布在 2 个或更多 server 上）**
    - Web browser：客户端。
    - Web Server：接收网页请求。
    - Application Server (ERP)：运行业务逻辑。
    - Database Server：保存数据。

###### <font style="color:rgb(0,0,0);">Chapter 3 JEE</font>
1. **<font style="color:rgb(0,0,0);">What is JEE【背，默写概念】?</font>**
+  Java EE platform is to provide developers with a powerful set of APIs while shortening development time, reducing application complexity, and improving application performance.” [4 marks] 
+ Java EE is a specifications that describe how an enterprise application should be created, what components should contain, etc. [4 marks] 
+ are the implementations (Application Servers), GlassFish, Payara .... [3 marks]  
2. **<font style="color:rgb(0,0,0);">Different parts: Applications, containers, application servers, etc.</font>**
    1. Meanings.
+ Java EE** applications **are made up of <u>components</u>
    - <font style="color:rgb(31,35,40);">A Java EE component is a </font><font style="color:rgb(0,0,255);">self-contained functional software unit</font><font style="color:rgb(31,35,40);"> that is assembled into an application at a </font><font style="color:rgb(255,0,0);">specific tier </font><font style="color:rgb(31,35,40);">and </font><font style="color:rgb(0,128,0);">communicates with other components</font><font style="color:rgb(31,35,40);">.</font>
+ **Containers** are the interface between components and the low-level platform-specific functionality that supports the component.
+ An** Application server **is a server that hosts applications, which runs behind a web server and (almost always) in front of a database
    2. 组成
+ In a class web-based Java EE** application architecture**, there are 4 tiers：
    - **Client Tier**: Web pages, application clients, 
    - **Web Tier:** Java servlet, Java Server Pages (JSP), Java Server Faces (JSF)
    - **Business Logic Tier:** Enterprise Java Beans (EJB)
    - **Enterprise Information System (EIS) Tier:** Java Database Connectivity (JDBC), The Java Persistent API (JPA), Web Services
+ **Containers.**
    - **<font style="color:rgb(31,35,40);">Web/servlet Containers</font>**<font style="color:rgb(31,35,40);"> manage the execution of web pages, Java servlets, JSP, JSF etc. Implemented in most application servers, such as Tomcat. </font>
    - **<font style="color:rgb(31,35,40);">Java EE/EJB containers</font>**<font style="color:rgb(31,35,40);"> manages the execution of EJB, JMS, etc. and are implemented in the "heavy" Java EE servers, such as </font>**<font style="color:rgb(31,35,40);">Glassfish</font>**<font style="color:rgb(31,35,40);">.</font>
+ **Application servers** consist of
    - Web server connectors, 
    - Computer programming Languages, 
    - Runtime libraries, 
    - Database Connectors, 
    - Administration code needed to deploy, configure, manage and connect these components on a web host

###### <font style="color:rgb(0,0,0);">Chapter 4 Java Servlet</font>
1. **<font style="color:rgb(0,0,0);">Definiton【背】</font>**
+ <font style="color:rgb(31,35,40);">A </font>**<font style="color:rgb(31,35,40);">servlet</font>**<font style="color:rgb(31,35,40);"> is a component that offers a service over the network using a </font>**<font style="color:rgb(31,35,40);">request- response</font>**<font style="color:rgb(31,35,40);"> programming model.</font>
+ <font style="color:rgb(31,35,40);">Java servlets are server side modules, typically used to process a request and send back response in the web applications</font>
+ <font style="color:rgb(31,35,40);">At specification level, a servlet can respond to any type of request. However, for Web applications Java Servlet technology defines </font><font style="color:rgb(255,0,0);">HTTP-specific</font><font style="color:rgb(31,35,40);"> classes</font>

                           <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796107599217-bf546f01-89d2-46f9-a687-a77d0054f406.png)

2. **<font style="color:rgb(0,0,0);">Lifecycle 【背】</font>**

Servlet 生命周期是 Servlet 从创建到销毁的整个过程： 加载 → 创建 → 初始化 → 服务 → 销毁  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1793501180008-3b7516cf-dc0b-4519-b381-d35c6f8d6994.png)

1. **加载 Servlet**： 类加载器（class loader）负责加载 Servlet 类， 当 Web 容器第一次收到该 Servlet 的请求时，Servlet 类会被加载到 Web 容器中（如 Glassfish）
2. **创建 Servlet 实例**： 加载 Servlet 类之后，Web 容器创建 Servlet 实例， 在一次 Servlet 生命周期中，Servlet 实例只创建一次  
3. **调用 **`**init()**`** 初始化**：Servlet 实例创建成功后，Web 容器调用 `init()` 方法对其进行初始化，`init()` 代表 Servlet 从“已经创建”进入“已经初始化”的状态。这一阶段结束后，Servlet 才能开始处理请求。
4. ** 调用 **`**service()**`** 处理请求**：Servlet 通过 `service()` 方法处理客户端请求， 在生命周期的大部分时间里，Servlet 都处于接收和处理请求的阶段。

```plain
initialized
     ↺ service()
```

```plain
第一个请求 → service()
第二个请求 → service()
第三个请求 → service()
```

5. 调用 `destroy()` 销毁：Servlet 通过调用 `destroy()` 方法结束生命周期，调用 `destroy()` 后，Servlet 结束运行，不再处于已初始化状态。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1793501207458-cd3e6fa2-e351-4482-a55b-68de57d4227e.png)

3. **<font style="color:rgb(0,0,0);">Coding servlet</font>**<font style="color:rgb(0,0,0);">（How to put parameter and produce output?）</font>

【Example】<font style="color:rgb(0,0,0);">A servlet received an HTTP request from a client and sent a response. Please write the code of this servlet thattakes this input and produces the output.</font>

                         <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796108138220-01cd1ebe-b675-40e5-953a-38f61cf3cad7.png)

 Servlet 只做两件事：设置 `Content-Type`，再把那段 HTML 写出去。  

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

###### <font style="color:rgb(0,0,0);">Chapter 5 Advanced Enterprise Software Development </font>
1. **<font style="color:rgb(0,0,0);">Software framework vs. Library（Concept）</font>**
+ **Software framework：**Transform the pattern into a higher level for reuse.
    - is an abstraction of software to provide generic functions that can be selectively changed by users. 
    - It is a universal, reusable software module used to develop applications, products, and solutions. 
    - Tries to make generalizations about the common tasks and workflow.

         <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796108576198-e2f8a3f7-50d1-418c-97e6-62efebc70107.png)

|  | **Library** | **Framework** |
| :---: | :---: | :---: |
| 是什么 | 一组可复用的函数，供你的程序使用 | 一段规定项目架构的代码 |
| 作用 | 参与程序的链接和绑定 | 给出搭建和部署程序的标准做法 |
| 调用关系 | 你的代码调用 library | Framework 调用你的代码 |
| 例子 | `javax.awt`：Java 的二维图形库 | JSF：负责视图（view）的框架 |


2. **<font style="color:rgb(0,0,0);">MVC, JSF, JavaBeans, Managed Beans</font>**<font style="color:rgb(0,0,0);"> </font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796108913807-b54ba34d-0f89-47fa-8540-72348afeaf28.png)

 它把界面、业务和数据拆开，让程序可以复用、方便扩展，也方便维护。

| Model | 管理应用的数据和行为 | JavaBean |
| --- | --- | --- |
| View | 把数据展示给用户 | JSP、HTML |
| Controller | 处理页面事件，决定下一页；调用业务服务拿到 Model，再转到下一个 View | Java Servlet |


 <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109158542-172e9523-ea89-4106-9439-fe0042c7e036.png)

JSF（JavaServer Faces）是 Java EE 的标准 Web 框架，在服务器端用组件建网站。它本身就是 MVC：把行为和页面分开。它直接建在 Servlet API 上面，跑在 servlet container 里。  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109089285-a27be489-4c9d-440a-b42b-fb9a9643d0f4.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109224823-dec6f414-646e-4744-b340-5728bb313870.png)

3. **<font style="color:rgb(0,0,0);">Service Oriented Architecture </font>**

<font style="color:rgb(0,0,0);">Service-oriented architecture (SOA) is a style of software design where services are provided to the other components by application components, through a communication protocol over a network.</font>

    1. <font style="color:rgb(0,0,0);">Different architectures </font>
    2. <font style="color:rgb(0,0,0);">Pros and cons of</font>**<font style="color:rgb(0,0,0);"> monolithic</font>**<font style="color:rgb(0,0,0);"> and</font>**<font style="color:rgb(0,0,0);"> microservices</font>**
+ **<font style="color:rgb(0,0,0);">Monolithic</font>**

**<font style="color:rgb(0,0,0);">Pros</font>**

+ <font style="color:rgb(0,0,0);">Simple to develop; </font>
+ <font style="color:rgb(0,0,0);">Easy to make radical changes to the application; </font>
+ <font style="color:rgb(0,0,0);">Straightforward to test; </font>
+ <font style="color:rgb(0,0,0);">Straightforward to deploy; </font>
+ <font style="color:rgb(0,0,0);">Easy to scale.</font>

**<font style="color:rgb(0,0,0);">Cons</font>**

+ <font style="color:rgb(0,0,0);">As FTGO grows, the application becomes very complicated. </font>
+ <font style="color:rgb(0,0,0);">It's too large for any developer to fully understand. </font>
+ <font style="color:rgb(0,0,0);">The whole deployment process is long and arduous.</font>

<font style="color:rgb(0,0,0);">We can use the microservice architecture to simplify building a large, complex enterprise level applications. </font>

<font style="color:rgb(0,0,0);">Applications must be decomposed into software modules (decentralization).</font>

<font style="color:rgb(0,0,0);">The microservice architecture uses services as the unit of modularity. </font>

<font style="color:rgb(0,0,0);">A service has an API to do small task independently. </font>

<font style="color:rgb(0,0,0);">Those services can be deploy and scale separately over time.</font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109804638-b5c2a09f-bf4d-42ba-b860-ac578ff71dbe.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109814207-a428a46f-bcdd-4df9-90e9-ad5bbfadbacb.png)

###### Chapter 6 <font style="color:rgb(0,0,0);">Databases/Data Management</font>
1. **<font style="color:rgb(0,0,0);">What is JDBC? </font>**
+ <font style="color:rgb(0,0,0);">Allows Java applications to connect to a relational database</font>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796109877568-2dda563f-6ec6-4da3-be05-ea312a63d298.png)

+ **<font style="color:rgb(36,41,46);">Java Database Connectivity or JDBC API </font>**<font style="color:rgb(36,41,46);">provides industry- standard and database-independent connectivity between the Java applications and relational database servers(relational databases, spreadsheets, and flat files). </font>
+ <font style="color:rgb(0,0,0);">JDBC API consists of two parts – the first part is the JDBC API to be used by the application programmers. The second part is the low- level API to connect to a database server(JDBC Driver)</font>
2. **<font style="color:rgb(0,0,0);">Types of JDBC drivers</font>**<font style="color:rgb(0,0,0);"> </font>

    <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796543142341-78388ec3-746e-43ed-a7d5-7f5aa17a3f39.png)

| <font style="color:rgb(0,0,0);">Type</font> | <font style="color:rgb(0,0,0);">幻灯片原文</font> | <font style="color:rgb(0,0,0);">中文释义</font> |
| --- | --- | --- |
| <font style="color:rgb(0,0,0);">Type 1 Bridge</font> | <font style="color:rgb(0,0,0);">JDBC-ODBC Bridge. Using JDBC bridge to access ODBC drivers installed on a local computer. The bridge provides JDBC access via ODBC driver. ODBC binary code must be loaded on each client machine. ODBC requires to setup a Data Source Name (DSN) that represents the target database.</font> | <font style="color:rgb(0,0,0);">最老的接法。Java 先交给本机的 ODBC 驱动，再由 ODBC 连数据库。每台客户机都要装 ODBC 的二进制代码，并设置一个 DSN 指向目标库。路径是 JDBC → Bridge → DSN → ODBC → 数据库。</font> |
| <font style="color:rgb(0,0,0);">Type 2 Native API</font> | <font style="color:rgb(0,0,0);">A native API partly Java technology-enabled driver. Converts JDBC calls into the libraries of the client-side database software to access the database servers. Like the bridge driver, it requires the binary code to be loaded on each client machine.</font> | <font style="color:rgb(0,0,0);">部分用 Java 写成。把 JDBC 调用转成数据库客户端软件自己的接口（C、C++ 等），例如 Oracle、MySQL、DB2 的客户端库。每台客户机仍要装这些二进制代码。路径是 JDBC → Native Driver → Native API → 数据库。</font> |
| <font style="color:rgb(0,0,0);">Type 3 Middleware</font> | <font style="color:rgb(0,0,0);">Pure Java Driver for Database Middleware. JDBC clients use the standard network protocol (socket, RMI, web services, etc.) to communicate with a middleware (application server) and forward the requests to the desired databases. It is a 3-tier approach.</font> | <font style="color:rgb(0,0,0);">纯 Java。客户端用网络协议把请求交给中间件，中间件再翻译并转到目标数据库。这是三层访问。路径是 JDBC → Type 3 Driver → Middleware → 一个或多个数据库。</font> |
| <font style="color:rgb(0,0,0);">Type 4 Thin Driver</font> | <font style="color:rgb(0,0,0);">Direct-to-Database Pure Java Driver. Type 4 driver is a pure Java-based driver that communicates directly with vendor's database. Uses Java networking libraries to communicate directly with the database server.</font> | <font style="color:rgb(0,0,0);">纯 Java 瘦驱动。用 Java 的网络库直接和厂商的数据库服务器通信，中间不再经过 ODBC、本机原生库或中间件。路径是 JDBC → Thin Driver → 数据库。</font> |


| <font style="color:rgb(0,0,0);">Type</font> | <font style="color:rgb(0,0,0);">Advantages</font> | <font style="color:rgb(0,0,0);">Disadvantages</font> |
| --- | --- | --- |
| <font style="color:rgb(0,0,0);">Type 1</font> | <font style="color:rgb(0,0,0);">Allows access to most of the database engines. 能访问大多数数据库引擎。典型例子有 SQL Server、Access、Excel、AS/400。</font> | <font style="color:rgb(0,0,0);">It is not written purely in Java, so it is not portable. It only works on Windows and Solaris platforms. A JDBC call must go through the ODBC layer, so it is the slowest approach. Clients must install an ODBC driver, which is not suitable for standalone applications. 不是纯 Java，不能跨平台，只适合 Windows 和 Solaris。调用要绕进 ODBC 再绕出来，四种里最慢。客户端必须安装 ODBC，不适合独立应用。Sun 提供的这种驱动只适合试验，或没有其他驱动时使用。</font> |
| <font style="color:rgb(0,0,0);">Type 2</font> | <font style="color:rgb(0,0,0);">Since there is no implementation of ODBC, it is faster than type 1. Provide some native advanced functions of database engines. 不经过 ODBC，所以比 Type 1 快，还能用数据库引擎自带的一些高级功能。</font> | <font style="color:rgb(0,0,0);">Require to install client-side database software. Not all database software has the client-side library and interface. The driver is platform dependent. 必须安装数据库的客户端软件。不是每个数据库都提供客户端库和接口。驱动跟操作系统绑定。</font> |
| <font style="color:rgb(0,0,0);">Type 3</font> | <font style="color:rgb(0,0,0);">It is the most flexible and extensible among all JDBC types. The database library is inside the middleware, so client machines do not need to install any database software and driver. This driver is written purely in Java and hence suitable for web applications. It allows multiple databases access efficiently. Provides support for caching, load balancing, and advanced system administration such as filtering, blocking, logging, and auditing.四种里最灵活、最好扩展。数据库库放在中间件里，客户机不用装数据库软件和驱动。纯 Java，适合 Web 应用，能同时高效访问多个库。还支持缓存、负载均衡，以及过滤、阻断、日志、审计这类管理功能。</font> | <font style="color:rgb(0,0,0);">It requires another backend server to install and maintain. It requires more programming efforts to implement the middleware. 要另外安装并维护一台后端中间件服务器，实现中间件的编程工作也更多。</font> |
| <font style="color:rgb(0,0,0);">Type 4</font> | <font style="color:rgb(0,0,0);">It is fully written in Java and is the most suitable for developing web applications. The fewest translation layers, performance is good. No need to install special software on the client or server. 完全用 Java 写成，最适合开发 Web 应用。转换层最少，性能好。客户端和服务器都不用另装专门软件。需要的是 Java 数据库库和 JDBC 库，用于支持 Java 的数据库。</font> | <font style="color:rgb(0,0,0);">Each database will require different libraries (DLL, JAR, etc.) for different programming languages. Not all database engines have provided these libraries for Java (db2.jar, mysql.jar, oracle.jar, postgres.jar, etc.). 每种数据库、每种语言都要自己的库。不是所有数据库都为 Java 提供了这些 jar。</font> |


3. **<font style="color:rgb(0,0,0);">Coding JDBC</font>**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796543562366-25243277-d0e1-48d7-ab05-ab02f8dd79fb.png)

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

###### Open Question
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796544182926-1ab0ebe1-6737-4555-a146-5bedda3f9613.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796544192778-1c0a0d83-c235-4ec9-9106-3583e0849aad.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796544214443-8d025166-4a97-4d35-90c7-c5c53158a4c5.png)

