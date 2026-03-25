# JavaScript Actions 작성하기

_나만의 GitHub JavaScript Action을 작성하고 워크플로우에 맞는 맞춤형 작업을 자동화해 보세요._

## 환영합니다

- **대상**: 개발자, GitHub 사용자, Git 입문자, 학생, 관리자 및 팀
- **배울 내용**: 커스텀 JavaScript 기반 GitHub Actions를 만들고, 배포용으로 번들링하고, 워크플로우에서 사용하는 방법을 배웁니다.
- **만들 것**: 랜덤 아재 개그를 가져와서 출력으로 노출하는 JavaScript 기반 GitHub Action을 만듭니다.
- **사전 요구사항**:

  - GitHub와 GitHub Actions에 익숙해야 합니다. 먼저 [GitHub Actions 시작하기](https://github.com/skills-kr/hello-github-actions) 실습을 진행하는 것을 권장합니다.

- **소요 시간**: 이 실습은 1시간 이내에 완료할 수 있습니다.

이 실습에서 다음을 수행합니다:

1. JavaScript 프로젝트 초기화하기
2. Dad Jokes 액션용 JavaScript 소스 파일 만들기
3. 액션을 배포 가능한 파일로 번들링하기
4. `action.yml`로 액션 메타데이터 만들기
5. 커스텀 액션을 사용하는 워크플로우 작성하기
6. 이슈 댓글로 액션을 트리거하여 테스트하기

### 이 실습을 시작하는 방법

실습을 내 계정으로 복사한 뒤, Octocat(Mona)이 첫 번째 레슨을 준비할 때까지 **약 20초** 기다린 후 **페이지를 새로고침**하세요.

[![](https://img.shields.io/badge/실습%20복사-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills-kr&template_name=write-javascript-actions&owner=%40me&name=skills-write-javascript-actions&description=실습:+JavaScript+Actions+작성하기&visibility=public)

<details>
<summary>문제가 있나요? 🤷</summary><br/>

실습을 복사할 때 다음 설정을 권장합니다:

- 소유자(owner)는 개인 계정 또는 조직(organization)을 선택하세요.

- 비공개 저장소는 Actions 사용 시간이 소모되므로 공개 저장소를 만드는 것을 권장합니다.

20초 후에도 실습이 준비되지 않으면 [Actions](../../actions) 탭을 확인하세요.

- 작업이 실행 중인지 확인하세요. 때로는 조금 더 오래 걸릴 수 있습니다.

- 페이지에 실패한 작업이 표시되면 이슈를 제출해 주세요. 버그를 발견하셨네요! 🐛

</details>

---

> **참고**: 이 실습은 [skills/write-javascript-actions](https://github.com/skills/write-javascript-actions)를 기반으로 한글화하고, [🏆 GitHub Skills Workshop Dashboard](https://github-skills.studydev.com)와 연계되어 있습니다.

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)
