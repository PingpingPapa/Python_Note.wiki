# 설명
이진 탐색을 쉽게 구현하게 해준다
bisect 라이브러리는 정렬된 배열에서 특정한 원소를 찾아야 할 대 매우  효과적으로 사용된다.

* bisect_left(lst, x): 정렬된 순서를 유지하면서 리스트 lst에 x를 삽입할 가장 왼쪽 인덱스를 찾는다.
  - 시간 복잡도: O(logN)
*  bisect_right(lst, x): 정렬된 순서를 유지하면서 리스트 lst에 x를 삽입할 가장 오른쪽 인덱스를 찾는다.
  - 시간 복잡도: O(logN)

```python
from bisect import bisect_left, bisect_right

lst = [1, 2, 4, 4, 8]
x = 4

print(bisect_left(lst, x))
# 2

print(bisect_right(lst, x))
# 4
```

# 응용(개수 세기)
```python
from bisect import bisect_left, bisect_right

def count_by_range(lst, left_value, right_value):
    right_index = bisect_right(lst, right_value)
    left_index = bisect_left(lst, left_value)

    return right_index - left_index

lst = [1, 2, 3, 3, 3, 3, 4, 4, 8, 9]

#값이 4인 개수 출력
print(count_by_range(lst, 4,4)
# 2

# 값이 [-1, 3] 범위에 있는 데이터 개수 출력
print(count_by_range(lst, -1, 3))
# 6