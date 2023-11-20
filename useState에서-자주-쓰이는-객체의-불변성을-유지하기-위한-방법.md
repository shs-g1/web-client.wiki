## 객체
~~~
const [formState, setFormState] = useState({
    name: '',
    phoneNumber: '',
    imageUrl: '',
    email: '',
    careerList: [],
    educationList: [],
    specialization: [],
    certificates: [],
    introduction: ''
  });
~~~

## 상태 설정
~~~
const handleInputChange = (attribute, value) => {
    setFormState({
      ...formState,
      [attribute]: value,
    });
  };
~~~
formState 원본의 불변성을 유지하기 위해서 [스프레드 연산자](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)로 복사한 후, [Computed property names](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Object_initializer#computed_property_names) 로 값을 변경한다.\
React에서 상태를 업데이트할 때 불변성을 유지하는 것이 중요하며, 직접 객체를 수정하면 React가 상태 변경을 감지하지 못할 수 있다.