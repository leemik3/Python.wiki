###  range
range(시작 숫자, 종료 숫자, step) : 시작 숫자 ~ 종료 숫자-1  
ex) ```for i in range(0,3,1)``` -> 0,1,2

---

### enumerate
인덱스 번호와 원소를 tuple 형태로 반환
ex) ```for i in enumerate(t):``` (t는 리스트)

활용 예시 1)
```
datalist = ['this', 'is', 'example']
b = list(enumerate(datalist))
c = dict(enumerate(datalist))
```
b : [  (0:'this')  ,   (1:'is')  ,   (2:'example')   ]  
c : {   0:'this'   ,    1:'is'   ,    2:'example'    }

