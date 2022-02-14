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