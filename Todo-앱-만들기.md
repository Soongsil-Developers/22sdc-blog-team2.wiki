## 컴포넌트 구성
1. TodoTemplate: 일정 관리 기능들의 전체적인 틀을 잡아줌
2. TodoInsert: 새로운 일정을 추가함
3. TodoList: 각 일정 목록을 보여줌
4. TodoListItem: 각 일정에 대한 정보를 보여줌
5. App.js: 일정 항목 상태를 관리함

## 1. TodoTemplate
- 화면을 가운데 정렬해줌

## 2. TodoInsert
- 

## 3. TodoList
- 체크박스 추가
- 내장 함수 map을 사용하여 TodoListItem으로 이루어진 배열을 변환하여 렌더링함
> map(): 배열 내의 모든 요소에 주어진 함수를 호출한 결과를 모아 새로운 배열을 반환     
> [map](https://velog.io/@pongdang/React%EC%97%90%EC%84%9C-%EB%B0%B0%EC%97%B4-%EB%82%B4%EC%9E%A5%ED%95%A8%EC%88%98-map-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0)      
> map()으로 컴포넌트 배열 만들기
> 

## 4. TodoListItem
- 

## 5. App.js
- useState를 사용하여 todos라는 상태를 정의하고, props로 TodoList에 전달
> todos 배열 안에는 고유id, 내용, 완료여부를 알려줌