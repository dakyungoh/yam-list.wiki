# Branches

이 프로젝트는 git-flow 전략을 채택했습니다. 

프로젝트의 규모를 고려하여 `release(beta, stage)` 브랜치는 생략했습니다.

참고: [우아한형제들 기술 블로그의 git-flow 도입 사례 설명](https://techblog.woowahan.com/2553/)
 
- `main`: 제품으로 출시(배포)되는 메인 브랜치입니다. 변경사항 발생시 Github-page 즉시 배포됩니다. 
- `develop`: 다음 출시 버전을 개발하는 브랜치입니다. `main`에서 생성해서 `main`으로 병합된다.
- `feature`: 기능을 개발하는 브랜치입니다. `develop`에서 생성해서 `develop`으로 병합된다.
- `hotfix`: 출시 버전에서 발생한 버그를 수정 하는 브랜치입니다. `main`에서 생성해서 `main`으로 병합됩니다. 

<br/>

# Commit Message Convention 

이 프로젝트의 commit message convention은 Udacity Git Commit Message Style Guide를 참고하여 작성했습니다. 

프로젝트의 규모를 고려하여 commit message에는 title만 포함시키기로 결정했습니다. 
구체적인 설명은 PR을 통해 작성하는 것을 권장합니다. 

참고: [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/)

#### commit message 작성법
```
type: Subject
```

#### type의 종류 
- `feat`: A new feature
- `fix`: A bug fix
- `style`: Formatting, missing semi colons, etc; no code change
- `refactor`: Refactoring production code
- `test`: Adding tests, refactoring test; no production code change
- `chore`: Updating build tasks, package manager configs, etc; no production code change
- `docs`: Changes to documentation

<br/>

