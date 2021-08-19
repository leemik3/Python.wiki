1. @tf.function [annotation](https://github.com/leemik3/python/wiki/annotation)을 붙이면 tf1.x 스타일로 해당 함수내의 로직이 동작한다.
2. 따라서 상황에 따라 속도가 약간 빨라질 수 있다.
3. 다만 해당 annotation을 붙이면 값을 바로 계산해볼수 없어서 모든 로직에 대한 프로그래밍이 끝난 뒤에 붙이는 것이 좋다.

### Reference
1. [link](https://www.inflearn.com/questions/174459)
2. [tensorflow documentation](https://www.tensorflow.org/guide/function?hl=ko)
