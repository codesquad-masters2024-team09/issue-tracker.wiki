작성일: 2024-05-07  
최종 수정일: 2024-05-10

# 브랜치 전략
- 기본적으로 간단한 프로젝트에 적합한 GitHub Flow 전략을 따른다.

## 브랜치 이름 규칙
main(프로덕션) - dev(개발) - *issue-task/#{issue-number}*

ex) feat/#1

- PR 전략 : origin/dev -> upstream/team09 -> merge -> origin/main -> merge -> origin/dev
- 리뷰어 피드백: GitHub Issue 생성 (Fix) -> fix/#{PR번호} 브랜치에서 작업

# 메시지 컨벤션
- 커밋 메시지는 한글로 작성한다.

## 타입
> - feat: 새로운 기능 추가
> - fix: 버그, 기능 수정
> - docs: 문서 수정
> - test: 테스트 코드 추가
> - refactor: 코드 리팩토링
> - style: 코드 의미에 영향을 주지 않는 변경사항
> - chore: 빌드 부분 혹은 패키지 매니저 수정사항

**ex1)** 예를 들어 feature 이슈고, 1번 이슈에 댓글 추가 기능 구현이라는 커밋을 한다고 하면
⇒ [feat/#1] feat: 댓글 추가 구현

**ex2)** 예를 들어서 테스트 코드를 작성했을때
⇒ [feat/#1] test: 댓글 추가 테스트 구현
