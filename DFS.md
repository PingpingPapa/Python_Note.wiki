# 1. 설명
DFS는 Depth-First Search, 깊이를 우선적으로 탐색하는 알고리즘이다.

# 2. 그래프의 구조
![image](https://user-images.githubusercontent.com/96870521/153737264-e49d8ab5-1fa4-4456-9101-eb26e4fd417e.png)


## 2.1 표현 방식
### 2.1.1   
인접 행렬(Adjacency Matrix): 2차원 배열로 그래프의 연결 관계를 표현
![image](https://user-images.githubusercontent.com/96870521/153737402-8cfb15cf-04f1-44f1-a39f-795c6d9e5964.png)

Adjacency Matrix는 각 노드 사이의 비용(거리)를 표현한다.
###코드
```python
INF = 999999999

# use 2-dimension list to express adjacency matrix
graph = [
    [INF, 8, INF, 6],
    [8, INF, 9, INF],
    [INF, 9, INF, INF],
    [6, INF, INF, INF]
]

print(graph)
```
```
[[INF, 8, INF, 6], [8, INF, 9, INF], [INF, 9, INF, INF], [6, INF, INF, INF]]
```
### 2.1.2   
인접 리스트(Adjacency List): 리스트로 그래프의 연결 관계 표현   
![image](https://user-images.githubusercontent.com/96870521/153737896-f9a78e0c-e468-462c-aa5b-6f31411f9254.png)

'''python
graph = [[] for _ in range(5+1)]

#각 노드에 정보  추가
graph[1].append(
''' 