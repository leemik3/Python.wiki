# 클래스(class)

클래스의 [네이밍컨벤션](https://github.com/leemik3/python/wiki/%EB%84%A4%EC%9D%B4%EB%B0%8D-%EC%BB%A8%EB%B2%A4%EC%85%98-(Naming-Convention))은 Camel case


## 상속 (Inheritance)
: 클래스를 부모와 자식으로 나눈 후 부모클래스의 내용을 자식이 가져다 쓸 수 있는 것

```
class 부모 클래스:
   ...내용...

class 자식클래스(부모클래스):
    ...내용...
```

### super()
: 부모 클래스 호출하기
```
def 자식(부모):
    super().__init()  # super(자식, self).__init__()
```
└ 부모 클래스의 생성자 호출

## 메소드 오버라이딩 (Method overriding)
- 부모 클래스의 메소드를 자식 클래스에서 재정의 하는 것 (말 그대로 메소드 덮어쓰기)

## 매직 메소드 / 특별 메소드 (special method)
1. ```__init__``` : 생성자 (어떤 클래스의 인스턴스/객체가 **생성**될 때 **자동으로 호출**되는 메소드)
2. ```__call__``` : 클래스의 객체에 ()를 붙여주면 __call__이 호출됨

---
## Reference
[상속](https://wikidocs.net/16073)  
[매직 메소드](https://wikidocs.net/70862)
[super() 과 super(class, self) 의 차이](https://leemoney93.tistory.com/37)