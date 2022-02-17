# 설명
그래프에서 여러 개의 노드가 있을 때, 특정한 노드에서 출발하여 다른 노드로 가는 각각의 최단 경로를 구해주는 알고리즘이다.
이때, 음의 간선이 없어야 한다.

1. 출발 노드 설정
2. 최댄 거리 테이블 초기화
3. 방문하지 않은 노드 중에서  최단 거리가 가장 짧은 노드를 선택한다.
4. 해당 노드를 거쳐 다른 노드로 가는 비용을 계산하여 최단 거리 테이블을 갱신한다.
5. 위 과정에서 3과 4번을 반복.

# 코드
V: Vertex 개수
E: Edge 개수
## O(V^2)
```python
import sys
input = sys.stdin.readline
INF = int(1e9)

n, m = map(int, input().split())
start = int(input())

graph = [[] for i in range(n+1)]

visited = [False] * (n+1)
visited[0] = True
visited[start] = True

distance = [INF] * (n+1)
distance[start] = 0

for _ in range(m):
    # a노드에서 b노드로 가는 cost c
    a, b, c = map(int, input().split())
    graph[a].append((b,c))

# 방문하지 않은 노드 중에서 최단 거리가 가장 짧은 노드
def not_visited_nearest_node(visited, distance):
    min_val = INF
    index = 0
    for i in range(1, 1+n):
        if not visited[i] and distance[i] < min_val:
            index = i
            min_val = distance[i]

    return index

def dijkstra(graph, visited, distance, start):
    distance[start] = 0
    visited[start] = True

    for info in graph[start]:
        distance[info[0]] = info[1]

    for i in range(n-1):
        now = not_visited_nearest_node(visited, distance)
        visited[now] = True
        for info in graph[now]:
            if distance[info[0]] >= INF:
                distance[info[0]] = info[1] + distance[now]

            cost = distance[info[0]] + info[1]

            if cost < distance[info[0]]:
                distance[info[0]] = cost
    return distance


distance = dijkstra(graph, visited, distance, start)

for i in range(1, n+1):
    if distance[i] == INF:
        print("INF")
    else:
        print(distance[i])

'''
6 11
1 
1 2 2
1 3 5
1 4 1
2 3 3
2 4 2
3 2 3
3 6 5
4 3 3
4 5 1
5 3 1
5 6 2
'''
```


## O(ElogV)
priority queue를 사용해서 우선 순위에 있는 노드를 빨리 찾아낸다.
```python
import sys
import heapq
input = sys.stdin.readline
INF = int(1e9)

n, m = map(int, input().split())
start = int(input())

graph = [[] for i in range(n+1)]

visited = [False] * (n+1)

distance = [INF] * (n+1)
distance[start] = 0

q = []

for _ in range(m):
    # a노드에서 b노드로 가는 cost c
    a, b, c = map(int, input().split())
    graph[a].append((b,c))


def dijkstra(graph, visited, distance, start):
    distance[start] = 0
    heapq.heappush(q, (0, start))

    while q:
        info = heapq.heappop(q)
        if not visited[info[1]]:
            for node in graph[info[1]]:
                if not visited[node[0]]:
                    if distance[node[0]] >= INF:
                        distance[node[0]] = distance[info[1]] + node[1]
                    cost = distance[info[1]] + node[1]
                    if cost < distance[node[0]]:
                        distance[node[0]] = cost

                    heapq.heappush(q, (distance[node[0]], node[0]))
        visited[info[1]] = True
    return distance


distance = dijkstra(graph, visited, distance, start)

for i in range(1, n+1):
    if distance[i] == INF:
        print("INF")
    else:
        print(distance[i])

'''
6 11
1 
1 2 2
1 3 5
1 4 1
2 3 3
2 4 2
3 2 3
3 6 5
4 3 3
4 5 1
5 3 1
5 6 2
'''

```

# Floyd Warshall Algoritm
모든 노드에서 모든 노드로 가는 최소 경로의 계산 알고리즘
```python
import itertools
INF = int(1e9)


n = int(input()) # node
m = int(input()) # edge

graph = [[INF] * (n+1) for _ in range(n+1)]

for i in range(n+1):
    graph[i][i] = 0

for _ in range(m):
    a, b, c = map(int, input().split())
    graph[a][b] = c

for i in range(1, n+1):
    lst = [j for j in range(1, i)] + [j for j in range(i+1,n+1)]
    for sets in itertools.permutations(lst, r=2):
        graph[sets[0]][sets[1]] = min(graph[sets[0]][sets[1]], graph[sets[0]][i] + graph[i][sets[1]])

for i in range(1, len(graph)):
    for j in range(1,n+1):
        if graph[i][j] == INF:
            print("INF", end=' ')
        else:
            print(graph[i][j], end=' ')
    print()
'''
4
7
1 2 4
1 4 6
2 1 3
2 3 7
3 1 5
3 4 4
4 3 2
'''

```