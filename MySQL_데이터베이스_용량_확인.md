1.1 쿼리
```sql
mysql> 
SELECT 
  table_schema, 
  SUM((data_length+index_length)/1024/1024) MB 
FROM 
  information_schema.tables 
GROUP BY 1;
+--------------------+---------------+
| table_schema       | MB            |
+--------------------+---------------+
| hello              | 1086.69668960 | 
| information_schema |    0.00390624 | 
| jmnote             |  217.30721378 | 
| mysql              |    0.52754019 | 
+--------------------+---------------+
4 rows in set (0.31 sec)
```

1.2 du[편집]
```
[root@zetawiki ~]# du -h /var/lib/mysql
1.1G	/var/lib/mysql/hello
779M	/var/lib/mysql/ibdata1
5.1M	/var/lib/mysql/ib_logfile0
5.1M	/var/lib/mysql/ib_logfile1
36M	/var/lib/mysql/jmnote
812K	/var/lib/mysql/mysql
0	/var/lib/mysql/mysql.sock
2.2G	/var/lib/mysql
```

2 전체 용량 확인[편집]
2.1 쿼리[편집]

```sql
mysql> SELECT 
SUM(data_length+index_length)/1024/1024 used_MB, 
SUM(data_free)/1024/1024 free_MB 
FROM information_schema.tables;
+---------------+---------------+
| used_MB       | free_MB       |
+---------------+---------------+
| 2775.87963295 | 5230.69857121 | 
+---------------+---------------+
1 row in set (1.04 sec)
```

2.2 du[편집]
```sql
[root@zetawiki ~]# du -sh /var/lib/mysql
2.2G	/var/lib/mysql
```

참고

http://www.mkyong.com/mysql/how-to-calculate-the-mysql-database-size/

http://www.mysqlkorea.co.kr/gnuboard4/bbs/board.php?bo_table=community_03&wr_id=2159

http://forums.mysql.com/read.php?108,201578,201578

- 출처 
https://zetawiki.com/wiki/MySQL_%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4_%EC%9A%A9%EB%9F%89_%ED%99%95%EC%9D%B8