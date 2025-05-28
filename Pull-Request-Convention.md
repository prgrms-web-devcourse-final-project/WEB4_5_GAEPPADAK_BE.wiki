# 😃 **PR 컨벤션**

1. **Project Kanban**에 Issue 생성
2. Issue 번호에 맞춰 **`feature` 브랜치** 생성
    - 브랜치 전략
        - `main` → 최종 결과물 브랜치(배포 자동화)
        - `develop` → 개발 과정에서 병합하는 브랜치
        - `feature` → 기능 개발 브랜치 `{tag}/{issueNo}-{issue-name}`
3. 개발 작업 수행
    - 명령어: `git push origin {tag}/{issueNo}-{issue-name}`
4. **`develop` 브랜치 rebase**로 최신화
5. `develop` 브랜치로 Pull Request (PR) 생성
    
    > 📌 PR 규칙
    > 
    > 1. Merge 전 3명 이상 승인 필요(PR 규모가 클 경우 or Release 할 때는 모든 팀원 승인 필요)
    > 2. PR 설명에 구현한 기능 간단히 작성
    > 3. PR 전 rebase 확인 필수
6. PR 작성자가 직접 `develop` 브랜치로 **Squash and merge**
    - 리뷰어 자동 할당 & Spring Boot Test CI 자동화 워크플로우 추가
    - 코드 PR 시 동작하는 코드를 올리기

## 칸반보드 규칙

- Issue 단위를 4시간 이내 작업량으로 한정
- Estimate : 시간 단위