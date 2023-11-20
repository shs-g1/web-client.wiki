# 고객이 보는 페이지

### 1) 진심으로 고객을 위하는 PB OOO 입니다. 
#### _GET_
내용 : string 이름 값을 요청한다.\
형식 : JSON
~~~
{
  "name": "홍박사"
}
~~~

### 2) 프로필 사진
#### _GET_
내용 : string 사진 url을 호출한다.\
형식 : JSON
~~~
{
  "imageUrl": "https://example.com/profile.jpg"
}
~~~

### 3) Contact
#### _GET_
내용 : 연락 관련 정보들을 호출한다.\
형식 : JSON
~~~
{
  "tel": "010-1234-5678",
  "email": "101chimee@gmail.com",
  "current": "신한투자증권 여의도영업부",
}
~~~

### 4) 전문분야
#### _GET_
내용 : 전문 분야들을 호출한다.\
형식 : JSON
~~~
{
  "specialization":["#해외주식","#전문분야","#부동산"]
}
~~~

### 5) 누적XXX
#### _GET_
내용 : 누적 수익률 등 데이터를 호출한다.\
형식 : JSON
~~~
{
  "customers": "23518",
  "totalAmount": "121,314,134,500",
  "profitMargin": "300"
}
~~~

### 7) 자기소개
#### _GET_
내용 : 자기소개를 호출한다.\
형식 : JSON
~~~
{
  "introduction": "안녕하세요. 저는 개발자입니다."
}
~~~

### 8) 경력사항
#### _GET_
내용 : 경력사항을 호출한다.\
형식 : JSON
~~~
{
  "experience": [
    { "position": "Frontend Developer", "company": "ABC Inc.", "period": "2020-2022" },
    { "position": "Backend Developer", "company": "XYZ Corp.", "period": "2018-2020" }
  ]
}
~~~

### 9) 교육사항
#### _GET_
내용 : 교육사항을 호출한다.\
형식 : JSON
~~~
{
  "education": [
    { "school": "University of ABC", "period": "2014-2018" },
    { "school": "High School XYZ", "period": "2010-2014" }
  ]
}
~~~

### 10) 자격증
#### _GET_
내용 : 자격증 내역을 호출한다.\
형식 : JSON
~~~
{
  "certificates":["투운사","세무사","펀드..."]
}
~~~

### 11) 포트폴리오 리스트
#### _GET_
내용 : 포트폴리오 목록을 호출한다.(PB 과거이력)\
형식 : JSON
~~~
{
  "portfolioID": [1, 2, 3], // id값 추가
  "portfolioNames": ["자문사 펀드1", "자문사 펀드2", "자문사 펀드3"],
  "principals": [1000000, 1000000, 1000000],
  "returns": [1602346, 1602346, 1602346],
  "MDDs": [-11, -11, -11],
  "cumulativeRORs": [1025.25, 1025.25, 200],
  "durations": ["2013.10.11~2023.05.23", "2013.10.11~2023.05.23", "2013.10.11~2023.05.23"]
}
~~~

### 12) 포트폴리오 상세 구성
#### _GET_
내용 : 모달 창에서 사용할 포트폴리오 구성을 호출한다.\
형식 : JSON
~~~
{
  "labels": ["국내채권", "해외채권", "해외선물", "국내주식"],
  "productNames": ["상품1", "상품2", "상품3", "상품4"],
  "accumRORs": [1062.5, 235.8, 230.6, 684.5],
  "durations": ["10년 2개월", "5년 2개월", "10년 2개월", "8년 3개월"],
  "ratios": [25, 25, 25, 25]
}
~~~

***
## 작성자 : [이재연](https://github.com/LIG-JY)