# Example 1
![image](https://user-images.githubusercontent.com/96870521/155823717-e48b7c19-c83d-457c-9617-7253aa944e72.png)

tpmon.csv 파일에 새로운 줄을 추가로 쓰고 싶을 때
1. 파일을 r 모드로 연다.
2. 각 줄을 리스트에 담는다.
3. 파일을 w 모드로 연다.
4. 리스트의 내용을 파일에 담는다.
5. 새로운 줄을 적는다.

```python
monthly = ["5.4", "4.7", "8.3", "9.0", "11.4", "13.5", "15.8", "15.1", "13.8", "10.1", "7.3", "5.7"]
r = open('./tpmon.csv', 'r')
years = r.readlines()
r.close()

w = open('/tpmon.csv', 'w')
for line in years:
    w.write(line)
w.write("\n%d, %s" % (1971, ', '.join(monthly)))
w.close()

```