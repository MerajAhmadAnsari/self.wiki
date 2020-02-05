# JPA
## GenerationType 

1. GenerationType.AUTO
* Default generation type
*  delegate responsibility to persistence provider to decide best strategy. 
* Normally persistence provider choose SEQUENCE
2. GenerationType.IDENTITY
* Auto increment based based on the DB
* For DB point of view it is very good/easy but If used then persistence provider may face Performance hit because it disable batch updates.
3. GenerationType.SEQUENCE
* Used select statement to fetch last saved primary key and then generate new one.
* No performance impact
* Client can define custom schema of their choice
4. GenerationType.TABLE
* Slow and rarely used nowdays.
* it simulates sequence.

|   DB name        |AUTO       |        IDENTITY           |              SEQUENCE       |     Table       |
-------------------|-----------|---------------------------|-----------------------------|------------------
|   Oracle         | ---       |        No                 |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   PostgreSQL     | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   MySQL          | ---       |        Yes                |             Yes             |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|  SQL Server      | ---       |        Yes                |             --              |                 | -------------------|-----------|---------------------------|-----------------------------|------------------
|   H2             | ---       |        Yes                |             ---             |                 |