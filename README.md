# 基于springboot的高校电动车租赁系统hb0fi

> 🎓 **计算机毕业设计 · 基于springboot的高校电动车租赁系统hb0fi**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/11.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>基于springboot的高校电动车租赁系统_hb0fi</h1>
<h2>项目概述</h2>
<p>本项目为基于 Spring Boot 的高校电动车租赁系统，旨在解决高校校园内电动车资源分散、租赁流程繁琐及维护管理困难的问题。系统采用前后端分离架构，核心功能涵盖电动车信息管理、在线租赁申请、订单处理、报修管理及租赁公告发布等。适用人群主要为高校师生（用户端）及后勤管理人员（管理端）。通过数字化手段优化资源配置，提升车辆周转率与管理效率，构建透明、高效的校园出行服务体系。技术架构上选用 Spring Boot 作为后端框架，结合 MyBatis-Plus 进行数据持久化，利用 Shiro 实现权限控制，前端采用 Vue 集成方案，确保系统的高可用性与易维护性。</p>
<h2>技术架构</h2>
<h3>1. 总体架构设计</h3>
<p>系统采用经典的 B/S 架构，分为表现层、业务逻辑层和数据访问层。后端基于 Spring Boot 框架构建 RESTful API，前端通过 Vue.js 与后端交互，实现动态页面渲染与数据绑定。</p>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h3>2. 核心技术选型理由</h3>
<ul>
<li><strong>Spring Boot</strong>: 提供自动配置和起步依赖，简化了企业级应用的搭建过程，内置 Tomcat 容器便于部署。</li>
<li><strong>MyBatis-Plus</strong>: 在 MyBatis 基础上增强，提供了 CRUD 接口、分页插件等功能，显著减少 SQL 编写工作量，提高开发效率。</li>
<li><strong>Apache Shiro</strong>: 轻量级安全框架，用于处理身份认证、授权、会话管理和加密，保障系统数据安全性。</li>
<li><strong>MySQL</strong>: 关系型数据库，支持事务处理，适合存储结构化的用户信息、车辆状态及订单数据。</li>
<li><strong>Vue.js (Integrated)</strong>: 响应式前端框架，组件化开发模式提升了代码复用率和界面交互体验。</li>
</ul>
<h3>3. 数据库设计要点</h3>
<p>数据库主要围绕“人”、“车”、“单”三大实体进行建模：</p>
<ul>
<li><strong>用户表 (<code>yonghu</code>)</strong>: 存储注册用户的账号、密码、联系方式等信息。</li>
<li><strong>电动车信息表 (<code>diandongchexinxi</code>)</strong>: 记录车辆编号、型号、状态（空闲/已租/维修中）、图片等基础数据。</li>
<li><strong>租赁订单表 (<code>dingdanxinxi</code>)</strong>: 关联用户与车辆，记录租赁时间、归还时间、费用及订单状态。</li>
<li><strong>报修记录表 (<code>diandongchebaoxiu</code>)</strong>: 记录故障描述、报修时间及处理结果。</li>
<li><strong>新闻公告表 (<code>news</code>)</strong>: 存储租赁政策、活动通知等内容。</li>
</ul>
<h2>功能模块</h2>
<h3>前台用户端</h3>
<p>前台界面简洁直观，主要面向普通用户提供自助服务入口。</p>
<ol>
<li><strong>首页展示</strong></li>
</ol>
<ul>
<li>展示轮播图广告位，呈现最新租赁优惠或重要通知。</li>
<li>快速导航至电动车列表或公告中心。</li>
</ul>
<ol start="2">
<li><strong>电动车信息查询</strong></li>
</ol>
<ul>
<li>浏览所有可租赁的电动车列表。</li>
<li>查看车辆详情，包括车型、价格、当前状态及图片预览。</li>
</ul>
<ol start="3">
<li><strong>租赁公告</strong></li>
</ol>
<ul>
<li>阅读平台发布的最新租赁规则、优惠活动或系统维护通知。</li>
</ul>
<p><em>(注：根据提供的路由信息，前台暂未包含复杂的个人中心菜单，主要侧重于信息浏览与公告获取)</em></p>
<h3>后台管理端</h3>
<p>后台系统功能完备，覆盖全业务流程的管理与维护。</p>
<ol>
<li><strong>系统登录与安全</strong></li>
</ol>
<ul>
<li>管理员账号登录验证。</li>
<li>基于 Shiro 的权限拦截，确保未授权用户无法访问敏感接口。</li>
</ul>
<ol start="2">
<li><strong>电动车信息管理 (<code>/diandongchexinxi</code>)</strong></li>
</ol>
<ul>
<li>新增、编辑、删除电动车档案。</li>
<li>上传车辆图片，设置车辆状态（如上架、下架、维修）。</li>
<li>查询车辆库存情况。</li>
</ul>
<ol start="3">
<li><strong>电动车租赁管理 (<code>/diandongchezulin</code>)</strong></li>
</ol>
<ul>
<li>审核用户的租赁申请。</li>
<li>管理租赁流程中的关键节点。</li>
</ul>
<ol start="4">
<li><strong>订单信息管理 (<code>/dingdanxinxi</code>)</strong></li>
</ol>
<ul>
<li>查看所有历史及当前订单。</li>
<li>修改订单状态（如已完成、已取消）。</li>
<li>统计订单数据以辅助决策。</li>
</ul>
<ol start="5">
<li><strong>电动车报修管理 (<code>/diandongchebaoxiu</code>)</strong></li>
</ol>
<ul>
<li>接收并处理用户提交的车辆故障报告。</li>
<li>记录维修进度与结果，更新车辆状态。</li>
</ul>
<ol start="6">
<li><strong>租赁公告管理 (<code>/news</code>)</strong></li>
</ol>
<ul>
<li>发布、编辑或删除租赁相关的新闻公告。</li>
<li>管理公告的分类与排序。</li>
</ul>
<ol start="7">
<li><strong>用户管理 (<code>/yonghu</code>)</strong></li>
</ol>
<ul>
<li>查看注册用户列表。</li>
<li>重置用户密码或禁用违规账号。</li>
</ul>
<ol start="8">
<li><strong>系统简介与配置 (<code>/systemintro</code>, <code>/config</code>)</strong></li>
</ol>
<ul>
<li>编辑网站底部的系统介绍文案。</li>
<li>管理系统全局配置参数，如轮播图链接、站点名称等。</li>
</ul>
<ol start="9">
<li><strong>文件管理</strong></li>
</ol>
<ul>
<li>通过 <code>FileController</code> 处理图片及附件的上传与存储。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统主要划分为两类角色，不同角色拥有不同的操作权限：</p>
<table>
<thead>
<tr>
<th align="left">角色</th>
<th align="left">权限描述</th>
<th align="left">可访问功能模块</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>管理员</strong></td>
<td align="left">拥有最高权限，负责系统的全面运维、数据管理及业务审核。</td>
<td align="left"><strong>全部后台模块</strong>：1. 电动车信息增删改查2. 租赁申请审核3. 订单状态管理4. 报修工单处理5. 公告发布与管理6. 用户账号管理7. 系统配置与简介编辑8. 轮播图管理</td>
</tr>
<tr>
<td align="left"><strong>普通用户</strong></td>
<td align="left">仅具备浏览信息和发起业务请求的基础权限，无后台管理入口。</td>
<td align="left"><strong>前台模块</strong>：1. 浏览首页与轮播图2. 查看电动车详细信息3. 阅读租赁公告*(注：具体下单或报修的前台交互细节未在路由中明确列出，但通常隐含在信息浏览后的操作中)*</td>
</tr>
</tbody></table>
<h2>项目特色与创新点</h2>
<ol>
<li><p><strong>闭环业务流程管理</strong>
   系统实现了从“车辆录入 -&gt; 用户浏览 -&gt; 租赁申请 -&gt; 订单生成 -&gt; 使用反馈(报修) -&gt; 车辆维护”的全生命周期管理。特别是将<strong>报修模块</strong>独立出来并与车辆状态联动，确保了故障车辆能及时被标记为不可用，避免了无效租赁，提升了用户体验。</p>
</li>
<li><p><strong>灵活的内容运营机制</strong>
   通过<strong>轮播图管理</strong>和<strong>租赁公告</strong>模块，管理员可以实时调整前台展示内容。这种非代码级的配置能力使得运营人员可以快速响应校园活动或政策变化，无需开发人员介入即可更新前端界面信息。</p>
</li>
<li><p><strong>高效的数据持久化方案</strong>
   引入 <strong>MyBatis-Plus</strong> 替代传统 MyBatis，利用其强大的条件构造器和通用 CRUD 方法，大幅降低了后端代码冗余度。在处理电动车筛选、订单多条件查询时，能够以更少的代码实现更复杂的逻辑，提升了系统的开发迭代速度。</p>
</li>
<li><p><strong>安全可靠的技术栈组合</strong>
   采用 <strong>Shiro</strong> 进行细粒度的权限控制，相比简单的 Session 检查，能更好地防止越权访问。同时，Spring Boot 的内嵌服务器特性保证了系统在高校局域网环境下的轻量化部署需求。</p>
</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软硬件环境：</p>
<h3>1. 软件环境</h3>
<ul>
<li><strong>操作系统</strong>: Windows 10/11, Linux (CentOS 7+), 或 macOS。</li>
<li><strong>JDK</strong>: Java Development Kit 1.8 或更高版本（推荐 JDK 8 LTS）。</li>
<li><strong>数据库</strong>: MySQL 5.7 或 MySQL 8.0。</li>
<li><strong>构建工具</strong>: Maven 3.6+。</li>
<li><strong>Node.js</strong>: v14.x 或 v16.x（用于前端 Vue 项目的编译与依赖安装）。</li>
<li><strong>Web 服务器</strong>: Nginx (可选，用于生产环境反向代理) 或直接使用 Spring Boot 内置 Tomcat。</li>
</ul>
<h3>2. 硬件建议</h3>
<ul>
<li><strong>CPU</strong>: 双核及以上处理器。</li>
<li><strong>内存</strong>: 至少 4GB RAM（建议 8GB 以流畅运行 IDE 和数据库）。</li>
<li><strong>硬盘</strong>: 预留至少 10GB 空间用于存放源码、依赖包及数据库文件。</li>
</ul>
<h3>3. 启动步骤简述</h3>
<ol>
<li><strong>数据库初始化</strong>: 导入项目提供的 SQL 脚本，创建数据库表结构及初始数据。</li>
<li><strong>配置修改</strong>: 修改 <code>application.yml</code> 中的数据库连接地址、用户名和密码。</li>
<li><strong>后端启动</strong>: 运行 Spring Boot 主程序类，确认端口（默认 8080）监听正常。</li>
<li><strong>前端启动</strong>: 进入前端目录，执行 <code>npm install</code> 安装依赖，随后执行 <code>npm run serve</code> 或 <code>npm run build</code> 启动或打包前端应用。</li>
</ol>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h3>后台管理端</h3>
<h4>后台-系统配置</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-系统配置"></a></p>
<h4>后台-电动车报修</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台-电动车报修"></a></p>
<h4>后台-电动车信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="后台-电动车信息"></a></p>
<h4>后台-电动车租赁</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-电动车租赁"></a></p>
<h4>后台-订单信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-订单信息"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台首页"></a></p>
<h4>后台-登录</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-登录"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="后台-公告信息"></a></p>
<h4>后台-关于我们</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="后台-关于我们"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 基于springboot的高校电动车租赁系统hb0fi |
| 运行截图 | 本文 10 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8Espringboot%E7%9A%84%E9%AB%98%E6%A0%A1%E7%94%B5%E5%8A%A8%E8%BD%A6%E7%A7%9F%E8%B5%81%E7%B3%BB%E7%BB%9Fhb0fi?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
