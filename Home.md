# JPA
## GenerationType 

1. GenerationType.AUTO
* Default generation type
*  delegate responsibility to persistence provider to decide best strategy. 
* Normally persistence provider choose SEQUENCE
2. GenerationType.IDENTITY
* PerProvider must assign primary key by using DB identity column
* For DB point of view it is very good/easy but If used then persistence provider may face Performance hit because it disable batch updates.
3. GenerationType.SEQUENCE
* PerProvider must assign primary key by using DB sequence
* No performance impact
* Client can define custom schema of their choice
* Client can define sequence like -
`CREATE SEQUENCE emp_sequence`
      `INCREMENT BY 1`
      `START WITH 1`
4. GenerationType.TABLE
* Slow and rarely used nowdays.
* * PerProvider must assign primary key by using DB table

|   DB name        |AUTO       |        IDENTITY           |              SEQUENCE       |     Table       |
-------------------|-----------|---------------------------|-----------------------------|------------------
|   Oracle         | ---       |        No                 |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   PostgreSQL     | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   MySQL          | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|  SQL Server      | ---       |        Yes                |             --              |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   H2             | ---       |        Yes                |             ---             |                 |

## Mapping
1. One to One mapping

2. One to many mapping

3. Many to many mapping