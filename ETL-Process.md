# 개요
- 데이터 엔지니어링은 크게 세 가지 과정을 거친다. (ETL)
  - 데이터를 긁어온다. (Extract)
  - 데이터를 가공한다. (Transform)
  - 데이터를 파일 혹은 DB에 저장한다. (Load)

- E, T, L 각각 모두 자기가 맡은 바에만 충실한다. (분업 -> 회사에 가서도 마찬가지)

- 국가별 GDP 정보 (주어진 정보)
https://en.wikipedia.org/wiki/List_of_countries_by_GDP_%28nominal%29
<img width="875" alt="스크린샷 2024-07-06 오후 4 04 24" src="https://github.com/jungmin86/Wiki/assets/109678620/c667590d-faf6-4792-89a7-6ddde71a60b7">
- Region 정보 (내가 찾은 정보)
https://en.wikipedia.org/wiki/List_of_countries_and_territories_by_the_United_Nations_geoscheme
<img width="1053" alt="스크린샷 2024-07-06 오후 4 05 37" src="https://github.com/jungmin86/Wiki/assets/109678620/00e60408-ce5e-4be4-be18-5846f4451db6">

# Extract
- GDP 정보를 긁어온다. (웹 스크래핑 - BeautifulSoup 활용) -> df_gdp

```python
def extract():
    logging.info("GDP 데이터 수집 시작")
    url = 'https://en.wikipedia.org/wiki/List_of_countries_by_GDP_%28nominal%29'
    res = requests.get(url)
    html = res.text
    soup = BeautifulSoup(html, 'html.parser')

    table = soup.find('table', {'class': 'wikitable'})
    rows = table.find_all('tr')[2:]
    fields = []
    for row in rows:
        data = row.find_all('td')
        data = [d.text.strip().replace(',', '') for d in data]
        if data[0] == 'World':
            continue
        country = data[0]
        gdp = data[1]
        if gdp != '—':
            year = data[2]
        else:
            year = '-'
            continue

        fields.append([country, gdp, year])

    df_gdp = pd.DataFrame(
        fields, columns=["Country", "GDP_IN_BILLION_USD", "Year"])

    logging.info("GDP 데이터 수집 완료")

    return df_gdp
```

# Transform
<img width="501" alt="스크린샷 2024-07-06 오후 4 22 25" src="https://github.com/jungmin86/Wiki/assets/109678620/0d5b1010-a6db-4a12-9926-c70af50afab7">
1. GDP 컬럼 단위 가공(GDP USD/million -> USD/billion)
  - 이때 나는 "19,324,255"의 str 타입에서 replace를 활용해서 "," -> ""으로 바꾸고, int(data)식으로 변경했다.
  - 그런데 pd.to_numeric() 메서드를 활용하면 편하다는 것을 스쿼드 세션에서 알게 되었다. (이구님 감사합니다!)
2. Region 정보 스크래핑 -> df_region
  - 데이터프레임으로 변환
3. df_gdp와 df_region을 "Country" 컬럼을 기준으로 left join하기 위해 컬럼명을 일치시키는 작업
  - 수작업으로 json 파일 생성

```python
def change_country_name(df_gdp):
    logging.info("국가명 가공 시작")
    with open('./missions/W1/mission3/countries.json', 'r', encoding='utf-8') as file:
        name_dict = json.load(file)

    for old_name, new_name in name_dict.items():
        if df_gdp['Country'].str.contains(old_name).any():
            df_gdp.loc[df_gdp['Country'] == old_name, 'Country'] = new_name

    logging.info("국가명 가공 완료")
    return df_gdp
```
4. gdp순으로 정렬
5. df_gdp와 df_region을 left join

```python
df_merged = df_sort.merge(df_region, on='Country', how='left')
```

# Load
<img width="260" alt="스크린샷 2024-07-06 오후 4 29 12" src="https://github.com/jungmin86/Wiki/assets/109678620/cdd31e8d-731f-4c42-a546-0781785d6b1c">

```python
current_dir = os.path.dirname(os.path.abspath(__file__)) + '/'
def load_to_json(df):
    logging.info("JSON 파일로 저장 시작")
    output_file = os.path.dirname(os.path.abspath(
        __file__)) + '/Countries_by_GDP.json'

    df.to_json(output_file, orient='records')
    logging.info(f"JSON 파일로 저장 완료")


def load_to_db(df):
    logging.info("데이터베이스 연결 시작")
    table_name = 'Countries_by_GDP'
    db_path = current_dir
    db_name = 'World_Economies.db'

    conn = sqlite3.connect(db_path + db_name)
    cur = conn.cursor()
    logging.info("데이터베이스 연결 완료")

    logging.info("테이블 없으면 생성 시작")
    create_table_query = f"""
        CREATE TABLE IF NOT EXISTS {table_name} 
        (Country TEXT PRIMARY KEY,
        GDP_IN_BILLION_USD REAL,
        Year TEXT,
        Region TEXT);
    """
    cur.execute(create_table_query)
    conn.commit()
    logging.info("테이블 생성 완료")

    logging.info("데이터 삽입/업데이트 시작")
    insert_query = f"INSERT OR REPLACE INTO {table_name} (Country, GDP_IN_BILLION_USD, Year, Region) VALUES (?, ?, ?, ?);"
    values = df[['Country', 'GDP_IN_BILLION_USD',
                 'Year', 'Region']].values.tolist()
    cur.executemany(insert_query, values)
    conn.commit()
    logging.info("데이터 삽입/업데이트 완료")
    conn.close()
```

# 출력하기 (Pandas, SQLite, Pandasql)
### 1. GDP가 100B USD 이상인 모든 행 및 컬럼 조회

```python
def print_over_100B_USD(df):
    print("-----GDP가 100B USD이상이 되는 국가만-----")
    print(df.loc[df['GDP_IN_BILLION_USD'] >= 100])
    logging.info("-----GDP가 100B USD이상이 되는 국가만-----")
    logging.info(df.loc[df['GDP_IN_BILLION_USD'] >= 100])

def print_over_100B_USD_by_sql():
    print("-----GDP가 100B USD 이상이 되는 국가만(SQL)-----")
    table_name = 'Countries_by_GDP'
    db_path = current_dir
    db_name = 'World_Economies.db'

    conn = sqlite3.connect(db_path + db_name)
    cur = conn.cursor()
    query = f"""
    SELECT * FROM {table_name} WHERE GDP_IN_BILLION_USD >= 100
    """
    cur.execute(query)
    rows = cur.fetchall()
    fields = []
    for row in rows:
        fields.append(row)
    df = pd.DataFrame(
        fields, columns=['Country', 'GDP_IN_BILLION_USD', 'Year', 'Region'])
    print(df)
    conn.close()

def print_over_100B_USD_by_pandasql(df):
    print("-----GDP가 100B USD 이상이 되는 국가만(Pandasql)-----")

    query = "SELECT * FROM df WHERE GDP_IN_BILLION_USD >= 100"

    # pandasql을 사용하여 쿼리 실행
    result = ps.sqldf(query)
    print(result)
```

### 2. 각 Region별로 top 5 국가들의 GDP 평균

```python
def print_top5_groupby_region(df):
    print("-----각 Region별로 top5 국가의 GDP 평균-----")
    grouped_df = df.groupby('Region')
    fields = []
    for region, group in grouped_df:
        top5_avg_gdp = group.nlargest(5, 'GDP_IN_BILLION_USD')[
            'GDP_IN_BILLION_USD'].mean()
        fields.append((region, top5_avg_gdp))
    df = pd.DataFrame(fields, columns=['Region', 'Average of GDP'])
    print(df)

    logging.info("-----각 Region별로 top5 국가의 GDP 평균-----")
    logging.info(df)

def print_top5_groupby_region_by_sql():
    print("-----각 Region별로 top5 국가의 GDP 평균(SQL)-----")
    db_path = current_dir
    db_name = 'World_Economies.db'
    table_name = 'Countries_by_GDP'

    conn = sqlite3.connect(db_path + db_name)
    cur = conn.cursor()
    query = f"""
    SELECT Region, AVG(GDP_IN_BILLION_USD) FROM (
        SELECT *, ROW_NUMBER() OVER(PARTITION BY Region ORDER BY GDP_IN_BILLION_USD DESC) AS row_num
        FROM {table_name}
    ) WHERE row_num <= 5
    GROUP BY Region
    """

    cur.execute(query)
    rows = cur.fetchall()
    fields = []
    for row in rows:
        fields.append(row)

    df = pd.DataFrame(fields, columns=['Region', 'Average of GDP'])
    print(df)
    conn.close()

def print_top5_groupby_region_by_pandasql(df):
    print("-----각 Region별로 top5 국가의 GDP 평균(Pandasql)-----")

    query = """
    SELECT Region, AVG(GDP_IN_BILLION_USD) as [Average of GDP] FROM (
        SELECT *, ROW_NUMBER() OVER(PARTITION BY Region ORDER BY GDP_IN_BILLION_USD DESC) AS row_num
        FROM df
    ) WHERE row_num <= 5
    GROUP BY Region
    """

    result = ps.sqldf(query)
    print(result)
```
### Pandasql을 활용하면 데이터프레임을 테이블처럼 활용해서 SQL문으로 조회할 수 있다. (앞으로 많이 쓸 듯!!)
- 코드도 짧고, 가독성도 좋다!!