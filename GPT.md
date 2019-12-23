GPT
-----

[한글로 번역된 논문](https://vanche.github.io/NLP_Pretrained_Model_GPT/)을 보고 이해된 내용입니다.
(참고, GPT의 논문 제목은 **Improving Language Understanding by Generative Pre-Training** 입니다.)

번역한 이는 LM pre-training후에 fine-tuning이 어떻게 등장하였는지 소개한다는 점에서 GPT 논문의 기여를 찾고 있습니다.


## GPT vs BERT

- GPT는 transformer의 decoder를 사용합니다.
  - BERT의 경우 transformer의 encoder를 사용합니다.
- GPT는 일반적인 LM을 사용합니다.    
  - BERT는 masked LM을 사용합니다.
  - 일반적인 LM은 현재를 기준으로 다음을 예측하는 것을 의미합니다.

![transformer](https://cdn-images-1.medium.com/max/1200/1*HunNdlTmoPj8EKpl-jqvBA.png)    
[https://reniew.github.io/43/](https://reniew.github.io/43/)

## 목적

GPT의 목적은 Universal Representation을 학습하는 것입니다.

이 논문에서는 unsupervised pre-training + supervised fine-tuning을 결합하여 language understanding task에 대한 semi-supervised approach를 연구합니다.

이 과정은 두 단계로 이뤄집니다.    
  1. 레이블되지 않은 데이터로 language model objective로 network 학습하고,    
  2. target task를 위한 supervised object로 파라미터를 fine-tuning한다.    

## Model(Framework)

### unsupervised pre-training

![unsuper](http://latex.codecogs.com/png.latex?L_1%28%5Cmathcal%7BU%7D%29%3D%5Csum_%7Bi%7D%5Clog%7BP%28u_i%7Cu_%7Bi-k%7D%2C...%2Cu_%7Bi-1%7D%3B%5CTheta%29%7D)

- 코퍼스 ![u](http://latex.codecogs.com/png.latex?%5Cmathcal%7BU%7D%3D%7Bu_1%2C%20%E2%80%A6%2C%20u_n%7D)가 주어지면, 다음의 likelihood를 최대화하는 standard language modeling objective 사용
- k: context window 크기
- ![theta](http://latex.codecogs.com/png.latex?%5CTheta): NN parameters
- ![context](http://latex.codecogs.com/png.latex?U%3D%28u_%7B-k%7D%2C%E2%80%A6u_%7B-1%7D%29)는 token context vector, n은 layer 수, We token embedding matrix, Wp는 positional embedding matrix일 때, 다음의 구조를 가진다.    

![h0](http://latex.codecogs.com/png.latex?h_0%20%3D%20UW_e%20%2B%20W_p)

![h1](http://latex.codecogs.com/png.latex?h_l%20%3D%20transformer%20block%28h_%7Bl-1%7D%29%5Cforall%7Bi%7D%5Cin%5B1%2C%20n%5D)

![pu](http://latex.codecogs.com/png.latex?P%28u%29%3Dsoftmax%28h_nW_e%5ET%29)

### supervised fine-tuning

LM objective에 대해 모델을 pre-training한 뒤, labeled dataset C를 가지는 target task에 대해 parameter 조정한다.

input tokens x1~ xn에 해당하는 label y 예측시, 마지막 transformer block의 activation hm_l을 input으로 하는 linear layer를 추가한다.

![super_1](http://latex.codecogs.com/png.latex?P%28y%7Cx%5E1%2C...%2Cx%5Em%29%3Dsoftmax%28h_l%5EmW_y%29)

![super_2](http://latex.codecogs.com/png.latex?L_2%28%5Cmathcal%7BC%7D%29%3D%5Csum_%7B%28x%2Cy%29%7D%5Clog%7BP%28y%7Cx%5E1%2C...%2Cx%5Em%29%7D)

또한 추가로 auxiliary objective로 LM을 포함한다.

![super_3](http://latex.codecogs.com/png.latex?L3%28%5Cmathcal%7BC%7D%29%20%3D%20L_2%28%5Cmathcal%7BC%7D%29%20%2B%20%5Clambda%2AL1%28%5Cmathcal%7BC%7D%29)

### Task-specific input transformations

![gpt-model](https://vanche.github.io/assets/images/gpt/gpt_architecture.png)
[https://vanche.github.io/NLP_Pretrained_Model_GPT/](https://vanche.github.io/NLP_Pretrained_Model_GPT/)

supervised fine-tuning을 어떻게 했는지에 대한 설명되어 있습니다.