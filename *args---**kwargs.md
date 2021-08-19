### *args
- *arguments 의 줄임말, *a, *asgg 등등으로 써도 무방함
- **여러 개의 인자**를 받기 위해서 씀
- 튜플 형태로 입력 받은 것으로 인식함
```
def func_name(*args):
   어쩌구저쩌구
```
```
>> func_name("a", "b", "c")
```


### **kwargs
- **(키워드 = 특정값)** 형태로 입력
```
def func_name(**kwargs):
    어쩌구저쩌구
```
```
>> func_name(params=value)
```