# 설명
배열 내부의 데이터가 정렬되어 있어야만 사용할 수 있는 알고리즘.
탐색 범위를 절반씩 좁혀가며 데이터를 탐색
* 시간복잡도: O(logN)

#코드
```python
def binary_search(array, start, end, target):
    mid = (start+end)//2
    if start >= end:
        if array[mid] == target:
            return mid
        else:
            return "No Target"


    if array[mid]>=target:
        return binary_search(array, start, mid, target)
    else:
        return binary_search(array, mid+1, end, target)

array = [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

print(binary_search(array, 0, len(array)-1, 7))
```

# 트리 자료구조
![image](https://user-images.githubusercontent.com/96870521/153885264-6d95427a-3d86-4881-aa38-3977515c7a2a.png)

