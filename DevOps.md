http://blog.flow.ci/devops-guide/

http://dockone.io/article/2550

Chengan: terraform, ansible et surtoyt docker


Devops 的好处与价值
在2016 DevOps 新趋势调查报告显示，74% 的公司在尝试接受 DevOps，那么 Devops 有哪些好处与价值呢？

代码的提交直接触发：消除等待时间，快速反馈

每个变化对应一个交付管道：使问题定位和调试变得简单

全开发流程高效自动化：稳定，快速，交付结果可预测

持续进行自动化回归测试：提升交付质量

设施共享并按需提供：资源利用最大化

以上可以看出，DevOps 的好处更多基于在于持续部署与交付，这是对于业务与产品而言。而 DevOps 始于接受 DevOps 文化与技术方法论，它是部门间沟通协作的一组流程和方法，有助于改善公司组织文化、提高员工的参与感。

Devops与持续集成
DevOps 是一个完整的面向IT运维的工作流，以 IT 自动化以及持续集成（CI）、持续部署（CD）为基础，来优化程式开发、测试、系统运维等所有环节。

纵观各个 DevOps 实践公司的技术资料，最全面最经典的是 flickr 的10+ deploys per day最佳实践提到的 DevOps Tools 的技术关键点:

1.Automated infrastructure（自动化，系统之间的集成）  
2.shared version control（SVN共享源码）  
3.one step build and deploy（持续构建和部署）  
4.feature flags（主干开发）  
5.Shared metrics  
6.IRC and IM robots（信息整合）  
以上的技术要点由持续集成/部署一线贯穿，主干开发是进行持续集成的前提，自动化以及代码周边集中管理是实施持续集成的必要条件。毫无疑问，DevOps 是持续集成思想的延伸，持续集成/部署是 DevOps 的技术核心，在没有自动化测试、持续集成/部署之下，DevOps就是空中楼阁。

我们做了一款 Hosted 持续集成产品—— flow.ci ，它融入了 workflow 机制的持续集成（CI）服务，也可以理解为自动化流程平台，除了集成代码、编译、测试之外，还可以集成常用的工具、灵活自定义流程，帮助你们塑造一个更优秀智能的 DevOps 环境。

flow.ci

DevOps 的技术栈与工具链
Everything is Code，DevOps 也同样要通过技术工具链完成持续集成、持续交付、用户反馈和系统优化的整合。Elasticbox 整理了 60+ 开源工具与分类，其中包括版本控制&协作开发工具、自动化构建和测试工具、持续集成&交付工具、部署工具、维护工具、监控，警告&分析工具等等， 
补充了一些国内的服务，可以让你更好的执行实施 DevOps 工作流。

版本控制&协作开发：GitHub、GitLab、BitBucket、SubVersion、Coding、Bazaar

自动化构建和测试:Apache Ant、Maven 、Selenium、PyUnit、QUnit、JMeter、Gradle、PHPUnit

持续集成&交付:Jenkins、Capistrano、BuildBot、Fabric、Tinderbox、Travis CI、flow.ci、Continuum、LuntBuild、CruiseControl、Integrity、Gump、Go

容器平台: Docker、Rocket、Ubuntu（LXC）、第三方厂商如（AWS/阿里云）

配置管理：Chef、Puppet、CFengine、Bash、Rudder、Powershell、RunDeck、Saltstack、Ansible

微服务平台：OpenShift、Cloud Foundry、Kubernetes、Mesosphere

服务开通：Puppet、Docker Swarm、Vagrant、Powershell、OpenStack Heat

日志管理：Logstash、CollectD、StatsD

监控，警告&分析：Nagios、Ganglia、Sensu、zabbix、ICINGA、Graphite、Kibana

flow.ci

顺便再分享一个 DevOps BookMarks，涉及了DevOps方方面面的工具和内容，有兴趣的同学可以去学习下。

DevOps 最佳实践
自 2009 年提出 DevOps 的概念起，很多公司都开始实施 DevOps，国外比较著名的有Amazon 、Google、Facebook 等，国内著名的有百度、华为、阿里等。Amazon 是 DevOps 最佳实践的最有说服力的代表之一。这是 Amazon 在 Why We Need DevOps 一个月的 DevOps 快照：

    11.6 seconds: 平均部署时长 (工作日)
    1,079: 一小时的最大部署量
    10,000: 主机平均并发接收部署量
    30,000: 主机最高并发接收部署量
从早期的大型 SOA (Service Oriented Architecture)到 DevOps 文化的形成，Amazon 的每个工程师都可以完全独立地编写代码，测试代码，版本管理，部署上线，服务监测等任务。这套内部强大的 DevOps 文化最终形成核聚变， Amazon 一跃成为世界级别的云服务领导者 —— Amazon Web Services (AWS)。

除了 Amazon 外还有一些国内外的 DevOps 实践公司，一起来看看。

flickr
最全面最经典的是 flickr 的10+ deploys per day，简直是 DevOps 教科书般的存在。

百度
百度技术团队是如何利用 DevOps，来看看解密百度持续交付方法与实践。

Netflix
解密Netflix 技术团队在整个 DevOps 过程中使用的部署工具和服务.

How We Build Code at Netflix.

Etsy
2009年，Etsy建立自己的工具来更好更快地部署发布，「Etsy 如何应用 DevOps」值得一读。

LinkedIn
2009年，LinkedIn 团队就开始使用自动化部署工具，用于管理在1000+节点环境下发布上千个应用/服务的复杂性。这是 LinkedIn 自己造的轮子 >>Deployment and Monitoring Automation with glu.

Airbnb
Airbnb 作为第三方平台公司，需要迅速发布多个小型部署。关于 Airbnb 的数据和基础设施，可以参考这个slides。

Starbucks
星巴克的 DevOps 计划>> Starbucks Announces #DevOpsTogether.

Ancestry.com
Ancestry.com 是 DevOps 运动的早期采用者，是 Continuous Delivery 和 DevOps 运动的先锋。想了解更多关于他们的过程、迁移和 DevOps 文化，不妨查看一下他们的系列文章http://blogs.ancestry.com/techroots/category/devops/。

DevOps = Culture + Tools
如果想整个业务部署 DevOps，不但需要软性要求即从上而下的培养 DevOps 文化自上而下地进行探索，也有硬性工具链要求，才能获得更高质量的软件交付。

最后，不论你是技术Leader，还是一名Dev、QA 或 Ops，实现全面的 DevOps 非常理想化也十分有挑战，希望这份 DevOps 初学者指南是一个好的开始:)




从0到1，打造DevOps易用工具链（精挑细选27种）
数人云：DevOps是一种文化，但创立或改变文化技术和工具必不可少，今天小数就和大家分享下覆盖整个生命周期的易用工具链。

DevOps操作上越来越成熟不是一蹴而就的，而是使用了一些新的工具，在团队内不仅改变了文化，同时也打破了沟通上的壁垒，进而开发出更好的应用，虽然仅靠工具还不够，但通过应用自动化，在提高了交付效率和质量的同时也促进了成员之间的协作。

对于如何构建DevOps工具链，没有标准的答案，而是要取决于团队规模和具体需求，这里从Netflix、Etsy，Dropbox等公司汲取了相关经验，分享一些在应用交付生命周期的每个阶段，一些受欢迎的工具。

Markdown

构建工具

〓 项目管理

瀑布式开发要规划出所有的工作和每个版本的依赖关系，这与DevOps理念背道而驰，而敏捷开发，可以通过构建、测试应用收集用户反馈来降低风险提高可见性，这也是许多团队在Sprint（敏捷开发的四种会议）提出构建到发布用2—4周的时间。

当团队在每个Sprint时分享想法和计划时，要考虑之前Sprint的回顾反馈，不断优化方案。此后将这些构思上传到一些工具当中，可以跟踪项目的整体和每日进度。推荐的工具有：
Active Collab：基于Web、开源的协作开发与项目管理工具，可以利用它轻松地搭建一个包括团队和项目客户能够 在同一个项目上实现相互协作的环境
VersionOne：支持SaaS模式和本地安装模式，web客户端，支持Scrum, Extreme Programming, DSDM and Agile UP等多种敏捷开发方法。
Jira：被广泛应用于缺陷跟踪、客户服务、需求收集、流程审批、任务跟踪、项目跟踪和敏捷管理等工作领域。
Trello：由著名的软件工程师 Joel Spolsky 开发工作围绕“木板(board)”进行，同一小组的用户可以在这里创建待办事项列表(to do list)、创建任务，并分配给同事。

〓 代码&SCM系统

所有的构建都可以用代码来表示，在上线之前，需要测试和复查，并将其合并到一个版本控制库中的主分支当中，并在可以进行任何本地测试，推荐工具有：
GitHub：GitHub是一个基于web的Git或版本控制库。
Gitlab：提供了Git仓库管理、代码审查、问题跟踪、活动反馈和wiki。
Bitbucket：源代码托管网站，采用Mercurial和Git作为分布式版本控制系统。

〓 CI平台

持续集成（CI）是现代软件开发的最佳实践，通过建立有效的持续集成环境可以减少集成问题、提高代码质量、改善团队成员之间的沟通和协作、快速迭代等，推荐的工具和平台有：
Jenkins：基于Java开发的一种持续集成工具，用于监控持续重复的工作，旨在提供一个开放易用的软件平台，使软件的持续集成变成可能。
CodeShip：部署快，易损耗、成本低。易用性比肩Travis，而更胜一筹的是集成了相当数量的选项，可以根据自身的工作流程和开发工具定制化CI/CD工作流。
Bamboo：具有开箱即用的特性，可在硬件上运营。Bamboo是一个聚焦企业级的解决方案，并且包含具有极强竞争力的特性、定价和技术支持等。可以部署在大规模生产环境中。
CodeFresh：虽然CodeFresh不是典型的CI/CD平台，但它提供了一种有趣的应用场景，在容器上使用CI/CD从而促进Docker，Kubernetes和云原生的发展前景。

〓 测试

为了实现DevOps所需的业务目标，为确保将代码推向生产是安全的，需要进行大量测试：单元测试、集成测试、验收测试等，测试完成后，还有大量开源和付费工具可以做一些其他事情，推荐的工具有：
JUnit：一个用于编写可重复测试的简单框架。
Mocha：简单、灵活有趣的JavaScript测试框架。
CircleCi：Web应用程序开发测试平台。

发布工具

〓 自动化部署

发布自动化工具应具备例如自动回滚等功能，在开始部署之前将模块复制到主机，如果企业规模较大，可以轻松地安装代理并将防火墙配置到服务器实例中。

许多团队还使用基于聊天的部署工作流，让机器人部署简单的命令。推荐的工具有：
Bamboo：采用自动化管理的构建代理模式，运行在各种专用服务器或云服务器上的代理实现了构建能力的即时动态扩展。通过与Jira集成可以实现完整的发布流程
Puppet：一个开源的软件自动化配置和部署工具，基于C/S架构的。服务器端保存着所有对客户端服务器的配置代码，在Puppet里面叫Manifest，客户端下载Manifest之后，可以根据Manifest对服务器进行配置，例如软件包管理，用户管理和文件管理等等。
Superviso：一个客户/服务器系统，允许用户监控和控制类似Unix的操作系统上的许多进程。
Forever：简单的CLI工具，用于确保给定的脚本连续运行。

监控工具

〓 部署监控

部署监控让高级别的发布进入和需求状态可视化，是理解服务健康与否的关键，确保CI服务器上发生的关键事件并及时告警。推荐的工具有：
Datadog：专门针对 DevOps 团队，从APP或者其他各种工具获取数据并提供数据可视化功能。将从基础设备和应用采集的数据统一处理并存储。
ElasticStack：一系列开源产品的合集，包括 Elasticsearch、Kibana、Logstash以及 Beats 等等，提供了很多数据分析领域的功能，如 Pipeline Aggregation。

〓 服务器监控

服务器监控提供了一个基础结构级别的视图，许多团队还使用日志聚合来深入研究特定问题，可以聚合及度量如：内存、CPU、负载均衡等，使工程师能在问题发生时迅速做出响应。推荐的工具有：
PagerDuty：能够在服务器出问题时发送提醒的软件。在发生问题时，提醒的方式包括屏幕显示、电话呼叫、短信通知、电邮通知等，而且在无人应答时还会自动将提醒级别提高。
Nagios：是一款开源的免费网络监视工具，能有效监控Windows、Linux和Unix的主机状态，交换机路由器等网络设备，打印机等。在系统或服务状态异常时发出邮件或短信报警第一时间通知网站运维人员
Solarwinds：主要提供企业的网络管理和监控，可以帮助网管进行配置，监控和管理日趋复杂的系统和构建网络基础构架的流程。

〓 应用性能监控

应用性能监控为应用和业务服务的性能及可用性提供了代码级的可见性，让快速理解性能指标和满足服务SLA更加轻松。推荐的工具有：
DynaTrace：在整个生命周期过程中会对Web和非Web业务关键应用程序的监控、管理和优化方式进行转换。可快速解析性能问题并将问题范围隔离定位到确切的代码行。
AppDynamics：能提供端到端的、可视化驱动管理的的平台。核心理念是SEE可视化、ACT快速解决还有KNOW实时分析。

终极工具

〓 云

云计算目前的主要厂商是亚马逊的AWS、微软的Azure、Google的（GCP）。在PaaS层，可以访问和创建如数据库和分析之类的应用服务且不用考虑如操作系统、防火墙配置或存储之类的基础设施。

〓 Docker

Docker是一个开放的平台，将开发、传输和运行在容器这种隔离的环境中。容器封装了专用的文件系统、存储、CPU、RAM和其他需求的应用，保证这些应用在不虚拟化硬件的情况下持续运行且保持一致。Docker是可移植的、轻量级的，很容易进行安装。

〓 Swan

数人云Swan是基于Mesos实现的开源应用调度框架，帮助用户轻松发布应用，实现应用的滚动更新，并根据用户指定的策略做应用的健康检测和故障转移。

Swan Github地址 欢迎Star&Fork