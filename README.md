# A307 GitLab GroundRule
## 📎 Branch 구조
- `master` : 배포하는 브랜치, 매 배포 시 `develop`의 내용을 가져와서 배포
- `develop` : default branch, 기능 개발 및 버그 수정 후 이 브랜치에 merge 및 test
- `feature/` : 기능 개발 브랜치 → 개발 완료 후 `develop`으로 merge
- `fix/` : 버그 수정 브랜치 → 수정 완료 후 `develop`으로 merge
- `refactor/` : 리팩토링 브랜치 → 개선 완료 후 `develop`으로 merge


## 📎 브랜치 규칙
- 브랜치는 `feat/이슈번호-기능명` 형태의 이름을 사용한다
    
    (Ex. `feature/1-login`, `fix/2-edit-nickname`, `test/1-login`)
    
- 브랜치를 사용한 개발을 완료한 후, PR까지 완료하면 해당 브랜치는 삭제한다


## 📎 Commit 규칙
### 작성 양식 → `태그이름`: 작업내용

* Feat : 새로운 기능 구현
* Remove : 파일 삭제
* Chore : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 파일이름 변경
* Add : 코드 변경 없는 단순 파일 추가, 에셋 및 라이브러리 추가
* Fix : 버그, 오류 해결, 코드 수정
* Style : 코드 포맷팅, 코드 변경이 없는 경우, 주석 수정
* Docs : README나 WIKI 등의 문서 개정
* Refactor : 전면 수정이 있을 때 사용 (코드 구조를 새로 바꾼다거나 등..)
* Test : 테스트 모드, 리펙토링 테스트 코드 추가