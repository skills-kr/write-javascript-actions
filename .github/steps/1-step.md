## Step 1: 프로젝트 설정하기

자동화하고 싶은 반복적인 작업이 있다고 상상해 보세요. [**GitHub Marketplace**](https://github.com/marketplace?type=actions)에서 도움이 될 기존 액션을 찾아봤지만, 빈손으로 돌아왔습니다…

아마 여러분의 작업이 좀 _너무_ 독특하기 때문일 거예요 😆

**아재 개그 생성하기**! 🎭

<img width="600" alt="dadjoke-mona" src="https://raw.githubusercontent.com/skills-kr/write-javascript-actions/main/.github/images/dadjoke-mona.png" />

미리 만들어진 액션이 없으니, 직접 만들어 봅시다!

### ⌨️ 활동: 개발 환경 설정하기

**GitHub Codespaces**를 사용하여 클라우드 기반 개발 환경을 설정하고 나머지 실습을 진행합시다!

1. 아래 버튼을 우클릭하여 새 탭에서 **Create Codespace** 페이지를 엽니다. 기본 구성을 사용하세요.

   [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/{{full_repo_name}}?quickstart=1)

1. **Repository** 필드가 원본이 아닌 여러분의 복사본인지 확인한 후 녹색 **Create Codespace** 버튼을 클릭합니다.

   - ✅ 내 복사본: `/{{full_repo_name}}`
   - ❌ 원본: `/skills/write-javascript-actions`

1. 브라우저에서 Visual Studio Code가 로드될 때까지 잠시 기다립니다.

1. 터미널을 열고 다음을 실행하여 **Node.js**가 사용 가능한지 확인합니다:

   ```sh
   node --version
   npm --version
   ```

   <details>
   <summary>문제가 있나요? 🤷</summary><br/>

   - 원본 템플릿이 아닌 여러분의 개인 복사본을 선택했는지 확인하세요.
   - Codespace가 시작되지 않으면 페이지를 새로고침하고 새로 만들어 보세요.
   - Node.js와 npm은 개발 환경에 미리 설치되어 있어야 합니다.

   </details>

### ⌨️ 활동: 프로젝트 초기화하기

Codespace가 준비되었으니, 새 Node.js 프로젝트를 초기화하고 Dad Jokes 액션에 필요한 의존성을 설치합시다.

1. GitHub Codespace 터미널 창에서 새 프로젝트를 초기화합니다:

   ```sh
   npm init -y && npm pkg set type=module
   ```

1. 필요한 의존성을 설치합니다:

   ```sh
   npm install request request-promise @actions/core @vercel/ncc
   ```

   > 🪧 **참고:** 각 라이브러리의 용도는 다음 단계에서 배웁니다

1. `package.json`을 검토하여 의존성이 `dependencies` 섹션에 나열되어 있는지 확인합니다.

1. `.gitignore` 파일을 열고 `node_modules` 디렉토리가 Git에서 추적되지 않도록 항목을 추가합니다:

   ```text
   node_modules/
   ```

   `node_modules`를 커밋하지 않는 이유는 수천 개의 파일이 포함되어 있어 저장소가 비대해지기 때문입니다.

   > 🪧 **참고:** 대신, 이 실습의 후반부에서 모든 의존성을 포함한 단일 JavaScript 파일로 액션을 번들링합니다.

1. 변경사항을 커밋하고 푸시합니다:

   ```sh
   git status
   git add .
   git commit -m "Initialize project"
   git push
   ```

1. 변경사항이 GitHub에 푸시되면 Mona가 작업을 검토하고 다음 단계를 안내합니다.

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- `npm init -y`를 실행하기 전에 저장소 루트에 있는지 확인하세요.
- `node_modules/`를 저장소에 커밋하지 마세요. `.gitignore`에 등록되어 있는지 확인하세요.

</details>
