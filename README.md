# 페이지랭크로 텍스트 파일 중요도 비교하기

폴더 안의 텍스트 파일(`.txt`)을 노드로 하는 그래프를 만들고, networkx의 PageRank로 파일별 점수와 순위를 출력하는 코드입니다. 만든 그래프는 matplotlib로 그려 보여 줍니다.

- 기간: 2023.11
- 기술: Python, networkx, matplotlib

## 구성

| 경로 | 내용 |
| --- | --- |
| `txt_page_rank.py` | 폴더의 `.txt` 파일 목록으로 방향 그래프를 만들고 `nx.pagerank`로 점수 계산, 중요도 순위 출력, 그래프 시각화 |

## 실행 방법

```
pip install networkx matplotlib
python txt_page_rank.py
```

파일 맨 아래 `folder_path = '/path/to/your/folder'`를 텍스트 파일이 있는 폴더로 바꿔서 실행합니다.
