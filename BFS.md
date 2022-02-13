# 설명
Breadth First Search: 너비 우선 탐색
1. 탐색 시작 노드를 큐에 삽입하고 방문 처리를 한다.
2. 큐에서 노드를 꺼내 해당 노드의 인접 노드 중에서 방문하지 않은 노드를 모두 큐에 삽입하고 방문 처리를 한다.
3. 2번의 과정을 더 이상 수행할 수 없을 때까지 반복한다.

![image](https://user-images.githubusercontent.com/96870521/153741267-2a524715-ae38-41c9-b806-4ce14d497c28.png)
```python
from collections import deque

def BFS(graph, start, visited):
    queue = deque([start])

    visited[start] = True
    print(start, end=' ')

    while queue:
        pop = queue.popleft()
        for i in graph[pop]:
            if not visited[i]:
                print(i, end=' ')
                queue.append(i)
                visited[i] = True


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
start = 1
BFS(graph, start, visited)
```
```
1 2 3 8 7 4 5 6 
```
