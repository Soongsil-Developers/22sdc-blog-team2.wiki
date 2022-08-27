## Todo 앱 예시
![image](https://user-images.githubusercontent.com/70834044/187013992-1097a4a2-696d-4a13-8a58-95d8ea0df2a7.png)


## 컴포넌트 구성
1. TodoTemplate: 일정 관리 기능들의 전체적인 틀을 잡아줌
2. TodoInsert: 새로운 일정을 추가함
3. TodoList: 각 일정 목록을 보여줌
4. TodoListItem: 각 일정에 대한 정보를 보여줌
5. App.js: 일정 항목 상태를 관리함

## Todo 앱의 기능
### 0. Todos 배열
- App 컴포넌트에서 useState를 사용하여 todos라는 상태를 정의하고, props로 TodoList에 전달
> todos 배열 안에는 고유id, 내용, 완료여부를 알려줌

### 1-1. 체크박스 기능
- TodoList 컴포넌트에서 map()을 사용하여 todos 배열 내의 배열 todo를 TodoListItem 컴포넌트에 전달
> map(): 배열 내의 모든 요소에 주어진 함수를 호출한 결과를 모아 새로운 배열을 반환
[map](https://velog.io/@pongdang/React%EC%97%90%EC%84%9C-%EB%B0%B0%EC%97%B4-%EB%82%B4%EC%9E%A5%ED%95%A8%EC%88%98-map-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0)      
- TodoListItem 컴포넌트에서 배열 todo를 받아, checked와 text를 렌더링함
- 삼항연산자를 사용하여 checked의 값(true,false)에 따라 UI를 다르게 적용함(classnames 모듈 사용)

### 1-2. 체크박스 수정 기능
- App 컴포넌트에서 onToggle 함수를 정의하여 map()로 새로운 객체를 만듦(... 연산자를 사용하여 불변성을 유지함)
- TodoList 컴포넌트에서 onToggle 함수를 호출하고, TodoListItem 컴포넌트에서 버튼을 누르면 함수를 호출하는 이벤트를 만듦

### 2. 일정 삽입 기능
- TodoInsert 컴포넌트에서 인풋 상태를 관리하고, App 컴포넌트에서는 todos 배열에 onInsert(새로운 객체를 추가하는 함수)를 만듦
- useState를 사용하여 value라는 상태를 정의하고 관리함
- onChange 함수를 정의하여 인풋 상태(e.target.value)를 받아서 변경함    
***
- App 컴포넌트에서 useRef를 사용하여 DOM 구조에 접근하여 todos의 고유id값을 참조함
> [useRef 개념](https://react.vlpt.us/basic/10-useRef.html)
- onInsert 함수를 정의하여 새로운 배열을 생성하고, concat으로 기존 배열과 병합함        
***
- TodoInsert 컴포넌트에서 onSubmit 함수를 정의하여 value 값을 호출함
- submit 이벤트는 브라우저에서 새로고침을 발생하기 때문에, e.preventDefault()를 사용하여 이를 방지함
 
### 3. 일정 삭제 기능
- App 컴포넌트에서 onRemove 함수를 정의하여 filter()로 id를 받아와서 같은 id를 가진 항목을 todos 배열에서 지움
- TodoList 컴포넌트에서 onRemove 함수를 호출하고, TodoListItem 컴포넌트에서 버튼을 누르면 함수를 호출하는 이벤트를 만듦

