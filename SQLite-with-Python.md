# 개요
- SQLite : 기본적으로 MySQL, PostgreSQL 등과 같은 문법을 지원한다.
- 그래서 미션을 진행하면서 SQLite에서는 지원하지 않는 내용들에 대해서 정리했다.
- 또한, 데이터 엔지니어링을 공부하고 있는 만큼 Python 코드 내에서 SQLite를 활용하는 법을 익혔다.
# sqlite3 라이브러리로 DB 연결해서 사용하기
```python
# sqlite3 모듈 호출
import sqlite3
conn = None

# 연결
try: 
    conn = sqlite3.connect('northwind.db') # 같은 디렉토리에 있는 northwind.db 불러옴
    cur = conn.cursor() # 커서로 가리켜서 해당 db 조작 가능
except sqlite3.Error as e:
        print(e)

# 연결 해제
conn.close()
```
# 쿼리 실행법
### 단일 쿼리 요청 보내기
```python
query = """
    INSERT INTO Customers (CustomerID, CompanyName, ContactName, Address, City, PostalCode, Country)
    VALUES ('CARDI', 'Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
"""
cur.execute(query)
```

### 다중 쿼리 요청 보내기
```python
logging.info("데이터 삽입/업데이트 시작")
insert_query = f"INSERT OR REPLACE INTO {table_name} (Country, GDP_USD_billion, Region) VALUES (?, ?, ?);"
values = df[['country', 'gdp', 'region']].values.tolist() #list로 넘겨줘야 함
cur.executemany(insert_query, values)
```

# Any, All 
* SQLite에서 지원 X
* Min(), Max()를 활용해서 구현해야 한다.
### = Any 
```python
query = """
    SELECT ProductName
    FROM Products
    WHERE ProductID = ANY
      (SELECT ProductID
      FROM OrderDetails
      WHERE Quantity = 10);
"""

query = """
    SELECT ProductName
    FROM Products
    WHERE ProductID IN 
        (SELECT ProductID
        FROM [Order Details]
        WHERE Quantity = 10);
"""
```

### = All
```python
query = """
    SELECT ProductName
    FROM Products
    WHERE ProductID = ALL
      (SELECT ProductID
      FROM OrderDetails
      WHERE Quantity = 10);
"""
query = """
    SELECT ProductName
    FROM Products
    WHERE (ProductID =
      (SELECT MIN(ProductID)
      FROM [Order Details]
      WHERE Quantity = 10))
      AND (ProductID = 
      (SELECT MAX(ProductID)
      FROM [Order Details]
      WHERE Quantity = 10));
"""
```
# SELECT INTO
- 다른 테이블의 내용을 새로운 테이블에 집어넣는다.
- SQLite에서는 지원하지 않아서, 새로운 테이블을 생성하면서 AS 키워드를 통해 내용을 '복붙'한다.
### 테이블을 동일 DB의 다른 테이블로 복사
```python
query = """
    SELECT * INTO CustomersBackup2017
    FROM Customers;
"""

query = """
    CREATE TABLE CustomersBackup2017 AS SELECT * FROM Customers;
"""
```
### 테이블을 외부 DB의 다른 테이블로 복사
```python
query = """
    SELECT * INTO CustomersBackup2018 IN 'Backup.mdb'
    FROM Customers;
"""
query = """
    ATTACH DATABASE 'northwind_original.db' AS external_db;
    CREATE TABLE CustomersBackup2018 AS SELECT * FROM external_db.Customers;
    DETACH DATABASE external_db;
"""
```
# Stored Procedures
* 사용자 정의 함수
```python
# 지원하지 않는 문법
query = """
    CREATE PROCEDURE SelectAllCustomers
    AS
    SELECT * FROM Customers
    GO;
    EXEC SelectAllCustomers @City = 'London';
"""
# 지원하는 문법으로 변환
- 파이썬 함수로 파라미터를 받아서 쿼리를 생성한 후에,
  - 해당 쿼리를 execute()
def SelectAllCustomers(City):
    query = f"""
        SELECT * FROM Customers WHERE City = '{City}'
    """
    return query

query = SelectAllCustomers("London")

cur.execute(query)
rows = cur.fetchall()
for row in rows:
    print(row)
```
```python
query = """
    CREATE PROCEDURE SelectAllCustomers @City nvarchar(30), @PostalCode nvarchar(10)
    AS
    SELECT * FROM Customers WHERE City = @City AND PostalCode = @PostalCode
    GO;
    EXEC SelectAllCustomers @City = 'London', @PostalCode = 'WA1 1DP';
"""
def SelectAllCustomers(City, PostalCode):
    query = f"""
        SELECT * FROM Customers WHERE City = '{City}' and PostalCode = '{PostalCode}'
    """
    return query

query = SelectAllCustomers("London", "WA1 1DP")

cur.execute(query)
rows = cur.fetchall()
for row in rows:
    print(row)
```