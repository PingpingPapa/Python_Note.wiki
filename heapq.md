# Heap
파이썬의 힙은 Min Heap으로 구성되어 단순히 원소를 힙에 전부 넣었다가 빼는 것만으로도 시간 복잡도 *O(NlonN)*에 오름차순 정렬이 완료된다.

```python
# 삽입
heapq.heappush()

# 추출
heapq.heappop()

```

## Code
1. 오름차순 정렬
```python 
import heapq

def heapsort(iterable):
    h = []
    result = []
    
    for iters in iterable:
        heap.heappush(h, iters)

    for _ in range(len(h)):
        result.append(heapq.heappop(h))

    return result
```

2. 내림차순 정렬
원소의 부호를 가지고 장난
```python 
import heapq

def heapsort(iterable):
    h = []
    result = []
    
    for iters in iterable:
        heap.heappush(h, -iters)

    for _ in range(len(h)):
        result.append(-heapq.heappop(h))

    return result

# Priority Queue
데이터를 (가치, 물건)과 같이 우선 순위를 설정하여 Queue에 넣어 관리하는 것이다.
Min Heap: 값이 낮은 데이터를 먼저 삭제
Max Heap: 값이 높은 데이터를 먼저 삭제
