# Front-End Convention
- 참고링크: [[FE 코딩 컨벤션](https://velog.io/@bleuuue/Front-End-%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98)](https://velog.io/@bleuuue/Front-End-%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98)
- 기본적인 ESLint, Prettier 규칙

- 들여쓰기  `2문자`
- 작은 따옴표 `‘ ‘`
- `Arrow function`
- 한줄 길이는 `100자`
- 컴포넌트 폴더는 다음과 같은 구조를 가진다. 컴포넌트를 사용할 때 `index.tsx`를 import 한다.
- `export`는 선언부와 같이 명시.
- 절대 경로를 사용한다 `@`

## 주석

- 한 줄은 `//`
- 두 줄 이상은 `/* */`
- 함수에 대한 설명이 필요하면 `JSdoc`을 사용한다
- 주석 문구와 // 사이에 공백 1칸 ex) //할일 → X,  // 할일 → O
- 해야할 부분이 남았거나 추후에 개선할 부분이 있으면 `TODO` 를 사용한다.
- VSCode에 Todo 익스텐션 사용
    
    https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree
    

## 네이밍 컨벤션

- 네이밍 컨벤션
    - 폴더/파일/함수/변수/컴포넌트/클래스명
        - 폴더명 `kebab-case`
        - 파일명
            - 컴포넌트 파일 `PascalCase`
            - 타입 및 통신 파일 `camelCase`
            - 컴포넌트일 경우만 .jsx (.tsx) 확장자를 사용 → 그 외에는 .js (.ts)
            - customHook을 사용하는 경우
                - use + 훅 이름
            - 전역 상태의 경우
                - 상태 이름 + store
        - 함수명 `camelCase`
        - 컴포넌트명 `PascalCase`
        - 클래스명 `PascalCase`
    - 작명 순서
        - 가급적이면 약어 대신 직관적인 네이밍. `명사+동사`  순서
        - 함수는 `동사 + 𝝰`로 작성
    - 상수는 `스네이크 케이스` + `_`
    - props로 전달하는 핸들러 함수는 `on` 으로 시작
    - 컴포넌트 내부에서 직접 정의하는 이벤트 핸들러 함수는 `handle` 로 시작
    - Boolean 타입 변수는 `is` 접두사
    - 배열은 접미사 `List`  ex) todoList
    - 객체는 접미사 `Obj` ex) userObj
    - type 선언은 접두사 `T`
        - 컴포넌트 props 타입은 `<컴포넌트명>Props` 형태로 선언한다.
            
            ```tsx
            export interface ButtonProps {}
            ```
            
- if문
    - 간단한 if문은 `삼항 연산자`
    - 사용시 항상 중괄호 { }
        
        ```jsx
        // Bad
        if (condition) return;
        
        // Good
        if (condition) {
          return;
        }
        ```
        
    - Early Return 패턴을 사용한다.
        
        ```tsx
        if (!password) {
        	alert("비밀번호를 입력해주세요");
          return;
        }
        ```
        
- 공백
    - 콤마 다음에 값이 오면 무조건 공백이 있어야 한다.
    - 키워드, 연산자와 다른 코드 사이에 공백 필수
        
        ```jsx
        // Good
        var value;
        if (typeof str === 'string') {
          value = (a + b);
        }
        
        // Bad
        var value;
        if(typeof str==='string') {
          value=(a+b);
        }
        ```