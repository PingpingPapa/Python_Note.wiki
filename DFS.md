# 1. 설명
DFS는 Depth-First Search, 깊이를 우선적으로 탐색하는 알고리즘이다.

1. 탐색 시작 노드를 스택에 삽입하고 방문처리를 한다.
2. 스택의 최상단 노드에 방문하지 않은 인접 노드가 있으면 그 인접 노드를 스택에 넣고 방문 처리를 한다.   
   방문하지 않은 인접 노드가 없으면 스택에서 최상단 노드를 꺼낸다.   
3. 2번의 과정을 더 이상 수행할 수 없을 때까지 반복한다.
![image](https://user-images.githubusercontent.com/96870521/153741281-766480c9-6faa-4bc2-af34-afda8f7775e2.png)


```python
def dfs(graph, v, visited):
    visited[v] = True
    print(v, end=' ')

    for node in graph[v]:
        if not visited[node]:
            dfs(graph, node, visited)

graph = [
    [],
    [2, 3, 8],
    [1, 7],
    [1, 4, 5],
    [3, 5],
    [3, 4],
    [7],
    [2, 6, 8],
    [1, 7],
]

visited = [False] * 9

dfs(graph, 1, visited)
```
# 2. 그래프의 구조
![image](https://user-images.githubusercontent.com/96870521/153737264-e49d8ab5-1fa4-4456-9101-eb26e4fd417e.png)


## 2.1 표현 방식
### 2.1.1 인접 행렬(Adjacency Matrix)
2차원 배열로 그래프의 연결 관계를 표현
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
### 2.1.2 인접 리스트(Adjacency List)
리스트로 그래프의 연결 관계 표현   
![image](https://user-images.githubusercontent.com/96870521/153737402-8cfb15cf-04f1-44f1-a39f-795c6d9e5964.png)
```python
graph = [[] for _ in range(4)]

#각 노드에 정보  추가
graph[0].append((1, 8))
graph[0].append((3, 6))

graph[1].append((0, 8))
graph[1].append((2, 9))

graph[2].append((1, 9))

graph[3].append((0, 6))

print(graph)
``` 
```
[[(1,8), (3,6)], [(0,8), (2,9)], [(1,9)], [(0,6)]]
```
##2.2 두 방식 비교
|   |Adjacency Matrix|Adjacency List|
|---|---|---|
|메모리|노드 간의 모든 정보를 담기에 메모리 낭비|효율적|
|속도||두 노드의 연결 정보를 얻는 속도가 느리다.|
