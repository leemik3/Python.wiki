# Module (모듈), 모듈화하기

[mod1.py]
```
def add(a,b):
    return a+b

def sub(a,b):
    return a-b

if __name__ == '__main__':
    print(add(1,4))
```

[main.py]
```
import mod1
```