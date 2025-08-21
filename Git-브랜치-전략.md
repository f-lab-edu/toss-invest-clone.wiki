> **안정적인 코드 관리**를 위해 Git Flow를 기반으로 한 브랜치 전략을 사용합니다.
> 

## ✅ 브랜치 구조
1. **main** 
    - 프로덕션 환경에 배포되는 브랜치
    - 태그(Tag)를 붙여 배포 버전을 관리

2. **develop** 
    - 다음 배포를 위해 **모든 개발 내용이 통합되는 메인 브랜치**
    - `feature` 브랜치에서 개발된 모든 기능이 이 브랜치로 병합

3. **feature**
    - 새로운 기능 개발을 위한 브랜치
    - `develop` 브랜치에서 분기하며, 기능 개발이 완료되면 다시 `develop` 브랜치로 병합
    - 브랜치명은 `feat/이슈번호-기능명` 으로 지정 ex) feat/1-user-auth

4. **release**
    - 배포 준비를 위한 브랜치
    - `develop` 브랜치에서 분기하며, 배포 전 최종적인 버그 수정이나 테스트를 진행
    - `main`과 `develop` 브랜치에 동시에 병합하고, 병합 후에는 브랜치를 삭제
    - 브랜치명은 `release/버전이름`과 같이 지정 ex) release/v1.0.0

5. **hotfix**
    - 긴급 버그 수정을 위한 브랜치
    - `main` 브랜치에서 분기하며, `main`과 `develop` 브랜치에 동시에 병합
    - 브랜치명은 `hotfix/이슈번호-버그이름`과 같이 지정 ex) hotfix/2-critical-bug-on-login

<br>

## ☁️ 브랜치 작업 흐름

1. 기능 개발 
    - 작업을 실행하기 전 `develop` 브랜치에서 최신 코드를 업데이트 한다.
    - 신규 기능 개발을 위해`feature` 브랜치를 `develop` 브랜치에서 분기하여 생성한다.
    - 브랜치명은 `feat/이슈번호-기능명` 형태로 지정한다.

2. commit
    - 변경 사항을 작은 단위로 자주 커밋한다.
    - [커밋 컨벤션](https://github.com/f-lab-edu/toss-invest-clone/wiki/%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%BB%A8%EB%B2%A4%EC%85%98)을 참고하여 작성한다.

3. Pull Request 생성 및 리뷰 받기
    - 기능 개발이 완료되면, Pull Request를 생성하여 리뷰를 요청한다.
    - 리뷰어를 지정하고 코드 리뷰를 요청한다.
    - PR에는 기능 설명, 변경 사항, 테스트 방법 등을 상세히 작성한다.

4. Merge
    - 리뷰가 승인되면 `feature` 브랜치를 `develop` 브랜치에 병합한다.
    - 병합 방식은 `Squash and Merge`를 기본으로 한다.
    - 병합 후 `feature` 브랜치는 삭제한다.

5. 긴급 수정 (hotfix 브랜치)
    - 운영 중 긴급한 문제가 발생한 경우, `main` 브랜치에서 `hotfix/버그명` 브랜치를 생성한다.
    - 수정 완료 후 `main`과 `develop` 브랜치에 병합한다.