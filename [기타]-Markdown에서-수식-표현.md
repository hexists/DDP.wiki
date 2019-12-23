[기타] Markdown에서 수식 표현
-----

이게 은근히 복잡하다.

## 전체 과정

  1. latex로 수식을 작성한다.    
  여러군데 써봤지만, 아래 사이트가 좋다.    
  [http://latex.codecogs.com/](http://latex.codecogs.com/)

  2. 작성된 수식을 복사한다.
  **http://latex.codecogs.com/png.latex?** 이 주소 뒤에 결합하여 사용한다.    
    ```
    ex) http://latex.codecogs.com/png.latex?\frac{1}{1+sin(x)}
    ```

  3. Markdown에는 \!\[abc\]\(url\)을 넣어 사용한다.    
    ![img](http://latex.codecogs.com/png.latex?\frac{1}{1+sin(x)})