### Reference
* [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)
* [라온피플 머신러닝 아카데미](https://m.blog.naver.com/PostView.nhn?blogId=laonple&logNo=220764986252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)

### 간단 설명
Layer 갯수가 많아져도 효과적으로 학습할 수 있는 방법을 제시한다. Layer 갯수가 많아지면 다양한 특징을 추출할 수 있어 학습 결과가 좋아지나, 깊이가 너무 깊어지면 gradient가 포화/소멸되어 학습 효과가 떨어지고 parameter 갯수가 늘어나 overfitting의 가능성이 커지므로 오히려 정확도가 떨어진다.<br /><br />
CNN은 input x -> output h(x)를 계산하는 layer로 특징을 추출하는 것을 목표로 학습한다. ResNet은 x -> h(x) 일때, 출력과 입력의 차이 h(x) - x 를 0에 가까워지도록 줄이는 것을 목표로 한다. h(x) - x 를 f(x)라 하면, 새로운 output인 `h(x) = f(x) + x` 가 된다.
h(x) = 입력과의 차 + 입력값 이므로 차이가 0에 가까워져 layer가 깊어져도 입력값 x와 큰 차이가 나지 않는 값이 출력된다; `Identity mapping`.<br /> 
ResNet은 입력값 x를 더하는 shortcut이 망에 추가된다.

Kaiming He, MS 북경연구소팀.<br />
2015년도 ILSVRC 대회에서 우승.<br />
Classification 뿐 아니라 localization, detection 분야에서도 우수.<br />
