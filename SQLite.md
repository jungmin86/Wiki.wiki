# Pandas 사용하지 않고 데이터프레임 형식으로 출력하기
`from IPython.display import display, Markdown

def execute_and_show(cur, query):
    data = cur.execute(query)
    md_str_list = []

    if data.description is None:
        return
    
    column_names = list(map(lambda column: column[0], data.description))
    md_str_list.append('|' + '|'.join(column_names) + '|')
    md_str_list.append('|' + '-|' * len(column_names))
    for row in data:
        row = list(map(lambda cell: '' if cell is None else str(cell), row))
        md_str_list.append('|' + '|'.join(row) + '|')

    md_str = '\n'.join(md_str_list)
    md = Markdown(md_str)
    display(md)`