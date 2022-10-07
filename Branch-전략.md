이 프로젝트는 간소화된 git-flow 전략을 채택합니다. 
https://techblog.woowahan.com/2553/

사용되는 브랜치는 다음과 같습니다. 

- `main`: 제품으로 출시(배포)되는 메인 브랜치입니다. 변경사항 발생시 Github-page 즉시 배포됩니다. 
- `develop`: 다음 출시 버전을 개발하는 브랜치입니다. `main`에서 생성해서 `main`으로 병합된다.
- `feature`: 기능을 개발하는 브랜치입니다. `develop`에서 생성해서 `develop`으로 병합된다.
- `hotfix`: 출시 버전에서 발생한 버그를 수정 하는 브랜치입니다. `main`에서 생성해서 `main`으로 병합됩니다. 
