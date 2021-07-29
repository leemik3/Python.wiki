# 코딩 컨벤션 (Coding Convention)

   
- 프로그램 코드를 작성할 때 사용되는 규칙, 기준
- 파이썬 - PEP (Python Enhance Proposal)   
    ┌ Standard Track : 새로운 기능이나 구현을 제안   
    ├ Informational : (구현을 포함하지 않는) 디자인 이슈, 일반적인 지침, 혹은 커뮤니티에의 정보 제안   
    └ Process : 개발 과정의 개선 제안
---
# Code lay-out
- 들여쓰기는 공백 4칸 권장
- 한 줄은 최대 79자까지
- 최상위(top-level) 함수와 클래스 정의는 2줄씩 띄어 쓰기
- 클래스 내의 메소드 정의는 1줄 씩 띄어 쓰기   

# Whitespace in Expressions and Statements
- 다음과 같은 곳의 불필요한 공백은 피한다.
    - 대괄호, 소괄호 안
    - 쉼표, :, ; 앞
- 키워드 인자와 인자의 기본값의 = 는 붙여 쓴다.

# Comments
[PEP 257](https://www.python.org/dev/peps/pep-0257/) 참고

# 네이밍 컨벤션 (Naming Convention)
: 명명 규칙, 명명 규약   

## 0. 밑줄(_) 사용


## 1. Camel case
### - Upper camel case (Pascal case)
- 첫 단어부터 각 단어의 시작 알파벳을 대문자로 작성하는 방법, 단어와 단어 사이는 모두 연결한다.
- 클래스명에 많이 사용됨
```
원문 : infinte programming language
적용 : InfiniteProgrammingLanguage
```

### - Lower camel case (Dromedary case)
- 두번째 단어부터 대문자로 사용
- 변수명, 함수명에 많이 사용됨
```
원문 : infinte programming language
적용 : infiniteProgrammingLanguage
```   


## 2. Hungarian notation
- 데이터 타입 + 변수나 함수의 이름   

## 3. Snake case
- 단어와 단어 사이를 언더 바(_)를 사용하여 표기
- 파일명에 많이 쓰임
```
원문 : infinte programming language
적용 : infinite_programming_language
```   

## 4. Kebab case
- 단어와 단어 사이를 -로 연결
```
원문 : infinte programming language
적용 : infinite-programming-language
```

---
### Reference
[Coding Convention](https://spoqa.github.io/2012/08/03/about-python-coding-convention.html)   
[Naming Convention](https://hoonesden.tech/posts/namingconvetion/)
