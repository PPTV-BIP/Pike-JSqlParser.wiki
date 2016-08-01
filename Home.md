pike-jsqlparser是基于官方jsqlparser-0.9 fork出来的，添加了对pike sql语法的支持。

#Pike SQL语法
   SET PikeOption
   WITHPERIOD PeriodExpression
   SELECT [TOP number] 
   [DISTINCT] select_expr, select_expr, ...
   FROM table_reference
   [WHERE where_condition]
   [GROUP BY col_list]
   [ORDER BY col_list]