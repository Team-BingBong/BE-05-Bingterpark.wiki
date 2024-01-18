## 커밋 컨벤션

| 커밋 유형 | 의미                                     |
| ---------- | ---------------------------------------- |
| feat       | 새로운 기능 추가                           |
| fix        | 버그 수정                                 |
| docs       | 문서 수정                                 |
| style      | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
| refactor   | 코드 리팩토링                             |
| test       | 테스트 코드, 리팩토링 테스트 코드 추가        |
| chore      | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore |
| !hotfix    | 급하게 치명적인 버그를 고쳐야 하는 경우       |

## Github Flow 전략

![image](https://github.com/Team-BingBong/BE-05-Bingterpark/assets/77001047/0be8f3bc-6153-4305-9ce4-798cb2b50b4d)

## PR
+ 같은 도메인을 맡은 팀원을 리뷰어로 지정. Approve가 있어야 머지 가능
+ Github Action 빌드 테스트를 성공해야 머지 가능
