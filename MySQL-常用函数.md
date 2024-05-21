# 排名分类

## 区别RANK，DENSE_RANK和ROW_NUMBER

* RANK并列跳跃排名，并列即相同的值，相同的值保留重复名次，遇到下一个不同值时，跳跃到总共的排名。

* DENSE_RANK并列连续排序，并列即相同的值，相同的值保留重复名次，遇到下一个不同值时，依然按照连续数字排名。

* ROW_NUMBER连续排名，即使相同的值，依旧按照连续数字进行排名

DENSE_RANK() OVER (
    PARTITION BY <expression>[{,<expression>...}]
    ORDER BY <expression> [ASC|DESC], [{,<expression>...}]
) 
SELECT 
    id,
    name,
    ROW_NUMBER() OVER (PARTITION BY name ORDER BY name) AS row_num
FROM rank; 
# ifnull（） 函数
# mod(x, 2) = 1 ，如果余数是 1 就是奇数
# DATE_FORMAT() 函数用于以不同的格式显示日期/时间数据。
 <html>
<body>
<!--StartFragment-->
%a | 缩写星期名
-- | --
%b | 缩写月名
%c | 月，数值
%D | 带有英文前缀的月中的天
%d | 月的天，数值(00-31)
%e | 月的天，数值(0-31)
%f | 微秒
%H | 小时 (00-23)
%h | 小时 (01-12)
%I | 小时 (01-12)
%i | 分钟，数值(00-59)
%j | 年的天 (001-366)
%k | 小时 (0-23)
%l | 小时 (1-12)
%M | 月名
%m | 月，数值(00-12)
%p | AM 或 PM
%r | 时间，12-小时（hh:mm:ss AM 或 PM）
%S | 秒(00-59)
%s | 秒(00-59)
%T | 时间, 24-小时 (hh:mm:ss)
%U | 周 (00-53) 星期日是一周的第一天
%u | 周 (00-53) 星期一是一周的第一天
%V | 周 (01-53) 星期日是一周的第一天，与 %X 使用
%v | 周 (01-53) 星期一是一周的第一天，与 %x 使用
%W | 星期名
%w | 周的天 （0=星期日, 6=星期六）
%X | 年，其中的星期日是周的第一天，4 位，与 %V 使用
%x | 年，其中的星期一是周的第一天，4 位，与 %v 使用
%Y | 年，4 位
%y | 年，2 位

<!--EndFragment-->
</body>
</html>
# UNION与UNION ALL
* 当使用 UNION 时，MySQL 会把结果集中重复的记录删掉，而使用 UNION ALL ，MySQL 会把所有的记录返回，且效率高于 UNION。
# lag()和lead()
* lag()和lead()这两个函数可以查询我们得到的结果集上下偏移相应行数的相应的结果
* lag()函数：
查询当前行向上偏移n行后的结果（直观上是总体下移n行）
该函数有三个参数：第一个为待查询的列，第二个为向上偏移的行数，第三个为超出最上边界的默认值
--查询向上偏移1位的年龄
SELECT user_id,
       user_age,
       lag(user_age, 1, 0) over(ORDER BY user_id) RESULT
FROM user_info;

* lead()函数：

查询当前行向下偏移n行后的结果

该函数有三个参数：第一个为待查询的列，第二个为向下偏移的位数，第三个参数为超出最下边界时的默认值。
--查询向下偏移2位的年龄
SELECT user_id,
       user_age,
       lead(user_age, 2, 0) over(ORDER BY user_id)
  FROM user_info;
# GROUP_CONCAT
* 将group by产生的同一个分组中的值连接起来，返回一个字符串结果。group_concat函数首先根据group by指定的列进行分组，将同一组的列显示出来，并且用分隔符分隔。由函数参数（字段名）决定要返回的列
group_concat([distinct] 字段名 [order by 排序字段 asc/desc] [separator '分隔符'])
 GROUP_CONCAT(DISTINCT product ORDER BY product SEPARATOR ',') AS products
# MySQL中CONCAT函数
将多个字符串连接成一个字符串 CONCAT(str1,str2,…) 
CONCAT_WS(separator,str1,str2,...) 
SELECT CONCAT_WS(',','张三','李四','王五');
result> 张三,李四,王五