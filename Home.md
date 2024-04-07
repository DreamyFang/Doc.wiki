# Power BI
1.	Desktop 是一个完整的数据分析和报表创建工具，用于连接、转换、可视化和分析数据。 它包括查询编辑器，可以在其中连接到许多不同的数据源，并将其（通常称为建模）合并到数据模型中。 然后根据该数据模型设计报表。 可以直接与其他人共享报表，也可以将报表发布到 Power BI 服务。  

2.	Power BI 服务是基于云的服务， 它可创建工作区，支持团队和组织的报表编辑和协作。 也可以连接到 Power BI 服务中的数据源，还可共享数据集本身，让其他人能够根据这些数据集自行创建报表。 但建模不可以。  

3.	致力于商业智能项目的大多数 Power BI 报表设计器都使用“Power BI Desktop”创建 Power BI 报表，然后使用“Power BI 服务”开展协作并分发报表。

4.	标准流程是连接到数据源，转换，构建数据，对数据建模，创建报表，最后协作共享；

5.	我们这边是MySQL, 这里既可以一次性选取多个表，后续在转换，建模的时候构建，整理表之间关系，最终将数据整理成可视化结果。 也可以自行写query拉取整合后的数据，用于分析，减少冗余后转换步骤。

6.	工作流程：

a)	数据连接：
i.	 Power bi支持的数据源很多，文件类型csv, xml，关系型数据库，SQL server， MySQL，power系列本身拥有的数据集，数据流，还有很多其他类型，例如web网站。 结合之前Alan说的我们也知道，这么多类型中， 他不支持直接连接阿里云max compute的数据。 后续的示例demo我们用MySQL 
b)	数据转换：
i.	数据转换支持的操作类型有很多，常见的操作例如增减列，重命名，更改数据类型，按照给定的条件替换数据等等，还有一些行转列，分组聚合数据。 其中重点想提一下的就是合并查询，现有的表是针对数据应用查询后的结果，因此这些表通常称为“查询”， 可以通过以下两种主要方式来组合查询：”合并”和“追加”。
ii.	当你有一列或多列要添加到另一个查询时，你可合并这些查询。当你有其他列要添加到现有查询时，你可追加查询。 当然合并和追加要求你有关联列。
c)	数据建模：
i.	度量值
1.	使用 Power BI Desktop，可以创建自己的具有数据分析表达式 (DAX) 公式语言的度量值。DAX 公式使用许多与 Excel 公式相同的函数、运算符和语法，从总和平均值的简单聚合到更复杂的统计和筛选函数。 
2.	在创建你自己的度量值时，它会被称为 model 度量值，并被添加到所选表的“字段”列表。 模型度量的一些优点包括：可以对其任意命名，使它们更容易识别；可以将它们用作其他 DAX 表达式中的参数；并且可以让它们快速地执行复杂的计算。
3.	快速度量多常见计算都可用作快速度量，它们根据窗口中的输入内容编写 DAX 公式。 这些功能强大的快速计算对于学习 DAX 或发布你自己自定义的度量值也很有帮助。
ii.	计算列：
1.	计算列使用数据分析表达式 (DAX) 公式来定义列值，包括从组合几个不同列中的文本值到通过其他值计算数值的任何操作。 例如，假设你的数据中含有“城市”和“州”两个字段，但你想要使同时含有这两个列的单一“位置”字段，如“迈阿密，佛罗里达州”。 这正是计算列的作用。
2.	计算列类似于度量值，因为二者都基于 DAX 公式，但它们的区别在于如何使用。 通常会在可视化效果的“值”区域中使用度量值，以基于其他字段计算结果。 可以将计算列用作可视化效果的行、轴、图例和组区域中的新字段。
iii.	建模视图
1.	通过建模视图，我们可以定义和查看多个查询之间的关系，

iv.	数据流
1.	数据流是在 Power BI 服务的工作区中创建和管理的表的集合。 表是一组用于存储数据的列，与数据库中的表非常类似。 可以添加和编辑数据流中的表，还可以直接从创建数据流的工作区管理数据刷新计划。

2.	数据流旨在支持以下方案：
3.	创建可重用的转换逻辑，该逻辑可由 Power BI 中的许多数据集和报表共享。 数据流可提升基础数据元素的可重用性，从而无需与云或本地数据源建立单独的连接。
4.	通过强制分析人员连接到数据流而不是基础系统，来创建单个事实源，从而使你可以控制访问哪些数据以及如何向报表创建者公开数据。 你还可以将数据映射到行业标准定义，以便创建整洁的精选视图，这些视图可用于 Power Platform 中的其他服务和产品。

5.	防止分析人员直接访问基础数据源。 由于报表创建者可以在数据流的基础上进行构建，因此你最好只允许个别用户访问基础数据源，然后为分析人员提供访问数据流的权限，使其可以在数据流的基础上进行构建。 这种方法可以减少基础系统的负载，使管理员能够更好地控制何时通过刷新来加载系统。
6.	创建数据流后，可以使用 Power BI Desktop 和 Power BI 服务创建数据集、报表、仪表板和应用，利用 Common Data Model 深入了解业务活动。 数据流刷新计划直接从创建数据流的工作区进行管理，就像数据集一样。
7.	可以通过多种方式新建数据流或在其基础上进行生成：
a)	使用“定义新表”创建数据流
b)	使用链接表创建数据流
通过使用链接表创建数据流，你能够以只读方式引用在另一个数据流中定义的现有表。 以下列表描述了可能选择此方法的一些原因：

如果要在多个数据流中重复使用某个表，例如日期表或静态查找表，则应创建该表一次，然后在其他数据流中引用该表。

如果要避免对某个数据源创建多次刷新，最好使用链接表来存储数据并充当缓存。 这样一来，每个后续使用者都可以利用该表，从而减少了基础数据源的负载。

如果需要在两个表之间执行合并
d)	创建报表
i.	在 Power BI Desktop 和 Power BI 服务中，报表编辑器用于设计最终用户所看到的报表，其中包含图表、表格、地图和其他视觉对象 。 这在两个环境中是类似的。 通常情况下，首先在 Power BI Desktop 中创建报表。 然后将报表发布到 Power BI 服务，可在其中继续修改报表。 还可以在 Power BI 服务中根据报表创建仪表板。
ii.	创建仪表板和报表后，将它们分发给报表使用者。 根据具体共享方式，最终用户可以在 Power BI 服务的“阅读”视图中与仪表板和报表进行交互，但不能对其进行编辑。 详细了解报表使用者可在 Power BI 服务中执行哪些操作。
iii.	Power BI 报表编辑器由几个主要部分组成：
1.	功能区
2.	报表画布
3.	“筛选器”窗格
4.	“可视化效果”窗格
5.	字段窗格
e)	分页报表
i.	一个分页报表可能包含许多不同的数据源。 与 Power BI 报表不同的是，它没有基础数据模型。 对于 Power BI 服务中分页报表的初始发布，可以在报表本身创建嵌入数据源和数据集。 尚无法使用共享数据源或共享数据集。 可以在本地计算机上的报表生成器中创建报表。 如果报表连接到本地数据，则在将报表上传到 Power BI 服务后，需要创建网关并重定向数据连接。 以下是目前可以连接到的数据源：
# AWS & Ali Cloud
1.	Azure SQL 数据库和数据仓库（通过 Basic 和 oAuth）
2.	Azure Analysis Services（通过 SSO）
3.	通过网关连接的 SQL Server
4.	通过网关连接的 SQL Server Analysis Services
5.	Power BI 数据集
6.	Oracle
7.	Teradata
#AWS
Here are some similarities between Aws and Alibaba Cloud:
• Providing cloud computing services: Aws (Amazon Web Services) and Alibaba Cloud are both well-known cloud computing service providers, offering a wide range of cloud services including computing, storage, databases, and networks.

• Data centers and global coverage: They both have multiple data centers and provide services globally to meet users' needs for regional coverage and low latency.

• Security and reliability: As large cloud service providers, Aws and Alibaba Cloud both attach importance to security and reliability, and have taken a series of measures to protect users' data and applications.

• Technical support and service quality: 
They both provide technical support and customer service to help users solve problems and ensure service stability.
However, Aws and Alibaba Cloud also have differences in some aspects, such as product features, pricing strategies, and market positioning.

Elasticity and scalability: Both offer elastic resource allocation and scalability, allowing users to increase or decrease computing resources as needed at any time.


