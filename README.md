# algorithm_dashboard

Notion 데이터베이스에 기록한 알고리즘 문제 풀이 이력을 Streamlit으로 시각화하는 대시보드.

## 데이터

Notion API(`databases/{id}/query`)로 가져오는 속성: 알고리즘(select), 제목(title), 난이도(select), 정답률(number), Github(url), 문제 URL(url), 생성일(date)

## 구성

| 파일 | 내용 |
| --- | --- |
| `app.py` | Notion 조회(`st.cache_data`) → 일자별 풀이 수 막대 + 누적 꺾은선, 알고리즘 유형별 파이 차트, 난이도별 countplot, 원본 테이블 |
| `requirements.txt` | requests, pandas, streamlit, matplotlib, seaborn |

## 실행 방법

```bash
pip install -r requirements.txt
export NOTION_API_KEY=...   # Notion integration token
export DATABASE_ID=...      # 대상 데이터베이스 ID
streamlit run app.py
```
