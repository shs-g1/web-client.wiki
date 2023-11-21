# 예외처리 구현

~~~
const imageUrlValidation = (url) => { // 정규 표현식 이용해서 올바른 이미지 URL인지 확인
  const regex = /\.(jpeg|jpg|gif|png)$/i;
  return regex.test(url);
};
~~~

~~~
const isDataUrl = (url) => url.startsWith('data:image');  // Base64로 인코딩 된 이미지Url은 data:image로 시작
~~~

위 두 조건 중 하나만 만족하면 url을 그대로 사용하고, 아니면 기본 이미지를 랜더링한다.