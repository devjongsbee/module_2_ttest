---
name : git-commit
description: 
  현재 세션에서의 작업 내용을 git 에 commit -> push 할 때 사용하는 스킬.
---

# git commit skill 사용법

## 사전 조건
- git이 초기화되어 있고 remote가 설정되어 있어야 한다.

## git 사용 순서
- Step 1. `git status` 명령어로 변경된 파일들을 확인
- Step 2. 해당 세션에서 작업한 파일들을 `git add`
- Step 3. add 된 파일들을 `git commit` 진행
  - commit 네이밍과 커밋메세지는 `git branch` 네이밍을 따른다.
- Step 4. 커밋 후 `git push` 진행
  - 사용자가 특별한 branch 네이밍을 하지 않았다면, `main` 브랜치로 push 한다.

## 하지 말 것.
- `git push --force` 는 절대 실행하지 않는다.