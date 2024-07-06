# mtcars.csv 분석하기

## csv 파일을 데이터프레임으로 선언하기
```python
df = pd.read_csv('./mtcars.csv')
``` 
## 데이터프레임 기본 메서드
* 데이터프레임을 선언했을 때 메모리에 올리지 않고, 데이터프레임을 메모리에 로드
```python
# 첫 행부터 파라미터만큼 행을 보여줌
df.head({보고싶은 행 개수 (기본값 5})

# 거꾸로 뒤에서부터 보여줌
df.tail({보고싶은 행 개수 (기본값 5})

# (행 개수, 열 개수)
df.shape()

# 컬럼명 변경
df.rename(columns = {{old_name} : {new_name}}, inplace = True)

# 숫자 데이터들의 대략적인 정보 (count, mean, std, 25%, 50%, ..)
df.describe()
```
<img width="627" alt="스크린샷 2024-07-06 오후 3 13 06" src="https://github.com/jungmin86/Wiki/assets/109678620/bc8f58cd-31e4-4100-b072-32a083b9bab6">

## SQL GROUP BY문을 pandas 데이터프레임에 활용하기 (엑셀 피봇테이블과 유사)
```python
# 기어, 트랜스미션 조합에 따른 자동차 수 - pandas.crosstab
count_df_1 = pd.crosstab(df['gear'], df['am'])

# 기어, 트랜스미션 조합에 따른 자동차 수 - groupby
count_df = df.groupby(['gear', 'am']).size().reset_index(name='count')
count_df
```
<img width="627" alt="스크린샷 2024-07-06 오후 3 15 45" src="https://github.com/jungmin86/Wiki/assets/109678620/0b709782-bf7c-47b2-8ec1-d176bb9420e7">

## 바 그래프 출력하기
```python
# 바 그래프
ax = count_df.plot.bar(x={컬럼명}, y={컬럼명}, rot=0)
plt.xlabel('(Gear, Auto Transmission)')
plt.ylabel('# of Cars')
plt.title('# of Cars by Gear x Transmission')
plt.grid(True, axis='y') # y축에만 격자선 그리기
plt.show()
```
<img width="627" alt="스크린샷 2024-07-06 오후 3 14 02" src="https://github.com/jungmin86/Wiki/assets/109678620/57f808c8-215b-40b6-82d9-51dbb9d24221">


## 여러 그래프를 서브로 두어서 구조화해서 출력하기 (subplots())
```python
# 히스토그램
num_cols = 3
num_features = len(df.columns[1:])
num_rows = (num_features // num_cols) + 1

fig, axes = plt.subplots(num_rows, num_cols, figsize=(10, 7))
fig.suptitle('Histograms of Variables') 

axes = axes.flatten()

for i, column in enumerate(df.columns[1:]):
    ax = axes[i]
    ax.hist(df[column].dropna())
    ax.set_title(column)
    ax.grid(True)

for j in range(i + 1, len(axes)):
    fig.delaxes(axes[j])

fig.tight_layout(rect=[0, 0, 1, 1]) # 레이아웃 조정

plt.show()

```
<img width="904" alt="스크린샷 2024-07-06 오후 3 16 40" src="https://github.com/jungmin86/Wiki/assets/109678620/a6c00086-c62d-403a-836f-ede452e6d7b8">

## 변수들 간의 상관관계 표 출력하기
```python
# 변수들 간의 상관관계 표
df_corr = df.loc[:, df.columns != 'car']
df_corr.corr().style.background_gradient(cmap='YlOrRd') # cmap으로 테마 설정 가능
```
<img width="904" alt="스크린샷 2024-07-06 오후 3 17 35" src="https://github.com/jungmin86/Wiki/assets/109678620/4beda565-b1eb-4343-9d27-526acf076707">


## df.loc(), df.iloc() 차이
- df.loc[조건, [조회할 컬럼명]] 
  - 열과 행의 인덱스 값(컬럼명)으로 행 슬라이싱
```python
# GDP_IN_BILLION_USD 컬럼의 값이 100 이상인 모든 행 & 열 조회
df.loc[df['GDP_IN_BILLION_USD'] >= 100]
```
- df.loc[행 인덱스 값, 컬럼명]
```python
# 모든 행 조회 & car 컬럼 제외
df_corr = df.loc[:, df.columns != 'car']
```
- df.iloc[행 인덱스, 열 인덱스]
  - 인덱스 값(숫자)로 데이터 슬라이싱
