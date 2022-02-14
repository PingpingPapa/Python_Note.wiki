# 1. 선택 정렬(Selection Sort)
데이터 중에서 가장 작은 수를 첫 번째에 위치,   
그 다음으로 작은 데이터를 두 번째에 위치,   
... 반복
   
```python
array =  [7, 5, 9, 0, 3, 1, 6, 2, 4, 8]

for i in range(len(array)):
    min_index = i
    for j in range(i+1, len(array)):
        if array[min_index]>array[j]:
            min_index = j
        array[min_index], array[j] = array[j], array[min_index]

print(array)
```
# 2. 삽입 정렬(Insertion Sort) 
데이터를 하나씩 확인하며, 적절한 위치에 넣는다.   
시간복잡도: O(N^2)
정렬이 거의 되어있을 경우에는 빠르다.

```python
array =  [7, 5, 9, 0, 3, 1, 6, 2, 4, 8]

for i in range(1, len(array)):
    for j in range(i, 0, -1):
        if array[j] > array[j-1]:
            array[j], array[j-1] = array[j-1], array[j]
        else:
            break

```
# 3. 퀵정렬
피벗을 설정하고 피벗보다 큰 데이터와 작은 데이터로 나누어 정렬을 실시한다.

```python
array =  [7, 5, 9, 0, 3, 1, 6, 2, 4, 8]
def quick_sort2(array):
    if len(array) <= 1:
        return array

    pivot = array[0]
    tail = array[1:]

    left = [x for x in tail if x <= pivot]
    right = [x for x in tail if x > pivot]

    return quick_sort2(left) + [pivot] + quick_sort2(right)

print(quick_sort2(array))
```

# 3. 계수 정렬
특정한 조건이 부합할 때만 사용할 수 있는 매우 빠른 알고리즘
* 시간복잡도: O(N+K)
  * N: 데이터의 개수
  * K: 최댓값
* 데이터의 크기 범위가 제한되어 정수 형태로 표현할 수 있을 때만 사용
  * 일반적으로 가장 큰 데이터와 가장 작은 데이터의 차이가 1,000,000을 넘지 않을 때 효과적으로 사용

## 알고리즘
1. 가장 큰 데이터와 가장 작은 데이터의 범위가 모두 담길 수 있도록 하나의 리스트를 생성
2. 각 데이터의 개수를 리스트의 인덱스에 기록
3. 최종 결과 출력

## 코드
```python
array = [7, 5, 9, 0, 3, 1, 6, 2, 9, 1, 4, 8, 0, 5]

count = [0] * (max(array) + 1)
for i in array:
    count[i] += 1

for i in range(max(array)+1):
    for _ in range(count[i]):
        print(i, end=' ')
```

# 4. 정렬 알고리즘
* sorted(), sort()를 사용할 수 있다.
* 최악의 경우에도 시간복잡도 O(NlogN)을 보장.
* key를 설정하여 튜플로 구성된 데이터를 사용할 수 있다.
```python
array = [7, 5, 9, 0, 3, 1, 6, 2, 4, 8]

result = sorted(array)
```