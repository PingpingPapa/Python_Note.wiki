# 1. open()
def open(file, mode='r', buffering=None, encoding=None, errors=None, newline=None, closefd=True): 

## mode 인자
- 파일이 열리는 옵션, 모드 입니다. 이 모드에 따라 읽기 용인지 파일을 생성하고 쓸것인지 등이 정해집니다.
- 'r' : 기본값으로 정해져 있으며 파일을 읽기 위한 옵션 입니다.
- 'w' : 쓰기모드이며 파일에 내용을 쓸 때 사용하는 옵션 입니다. 만약 이미 파일이 존재하면 커서를 맨 앞으로 돌리면서 뒤에 내용을 다 잘라내기 때문에 내용이 사라질 수 있습니다. 파일이 존재하지 않는다면 새롭게 파일을 생성합니다.
- 'a' : 쓰기모드이며 파일에 내용을 쓸 때 사용하는 옵션입니다. w 옵션과는 달리 이미 파일이 존재하면 그 파일의 끝에 커서가 존재하고, 그 뒤에 이어쓰기가 가능합니다.
즉, 파일 내용을 잘라내지 않고 이어서 쓸 수 있습니다.
- 'x' : 파일이 없으면 파일을 생성하고 쓰기모드로 열립니다. 만약 파일이 있으면 에러를 발생시킵니다.

- 'b' : 바이너리 모드 입니다.
- 't' : 텍스트 모드 입니다. (기본값)

# 2. 파이썬 파일 쓰기 write, writelines 함수()
## 2-1. write()
문자열을 받아 파일에 넣는다
```python
f = open('C:/Test/t2.txt', 'w')
f.write('write write write\n')
f.close()
```

## 2-2. writelines()
문자열 리스트를 입력 받아 사용한다.
![image](https://user-images.githubusercontent.com/96870521/155824203-b8edde82-37a4-41f9-8f0d-687c314c7b18.png)

# 3. 파일 읽기 read, readline, readlines, seek, tell
## 3-1. read, readline, readlines
1. IO.read(n)

read(n) 함수는 파일 스트림으로 부터 해당 위치의 문자 n개를 읽어오는 함수 입니다. n바이트를 읽어오는 것 입니다. read() 이렇게 아무것도 넣지 않으면 모든 문자를 읽어오게 됩니다.
반환 : 문자N개를 반환합니다.


2. IO.readline()

readline() 함수는 함수 이름에서 알 수 있듯이 파일 스트림으로 부터 해당 위치에서부터 한 줄, 한 라인의 문자열을 읽어옵니다. 즉 '\n' 개행이 있을때 까지 문자열을 읽어옵니다.
반환 : 문자열을 반환합니다.


3. IO.readlines()

readlines() 함수는 해당 위치에서부터 파일의 모든 문자열을 읽어옵니다. (개행 포함)
반환 : List[문자열]을 반환합니다. 리스트로 반환됩니다.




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