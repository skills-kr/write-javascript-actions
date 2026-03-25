## Step 4: 액션 메타데이터 추가하기

잘했습니다! :tada: Dad Jokes GitHub Action을 단일 파일로 성공적으로 번들링했습니다.

이제 **액션 메타데이터 파일**을 만들 차례입니다 - 이 특별한 파일은 누군가 워크플로우에 여러분의 액션을 포함할 때 GitHub에 정확한 사용 방법을 알려줍니다!

### 📖 이론: 액션 메타데이터

모든 GitHub Action에는 액션의 실행 방식과 허용하는 매개변수를 정의하는 메타데이터 파일이 필요합니다.

#### 메타데이터 파일 요구사항

메타데이터 파일에는 특정 요구사항이 있습니다:

- **파일명**: 반드시 `action.yml`이어야 합니다
- **필수 대상**: JavaScript, [Docker 컨테이너](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-a-docker-container-action), [합성 액션](https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action) 등 모든 액션 유형
- **형식**: YAML 구문으로 작성

#### 핵심 메타데이터 매개변수

| 매개변수 | 설명 | 필수 |
| --- | --- | :---: |
| **`name`** | 액션의 이름 | ✅ |
| **`description`** | 액션이 하는 일에 대한 간단한 설명 | ✅ |
| **`author`** | 액션 작성자의 이름 | ○ |
| **`inputs`** | 액션이 받을 데이터 | ○ |
| **`outputs`** | 워크플로우의 하위 단계에서 사용할 수 있는 데이터 | ○ |
| **`runs`** | GitHub에 액션 실행 방법을 알려줌 | ✅ |
| **`branding`** | GitHub Marketplace에서의 색상과 아이콘 | ○ |

#### JavaScript 액션 `runs` 설정

JavaScript 액션의 경우 `runs` 섹션에 다음이 필요합니다:

- **`using`**: 사용할 Node.js 버전
- **`main`**: 실행할 메인 JavaScript 파일

> [!TIP]
> 사용 가능한 모든 메타데이터 매개변수, 선택적 필드 및 고급 설정에 대한 자세한 내용은 공식 [GitHub Actions 메타데이터 구문 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax)를 참고하세요.

---

### ⌨️ 활동: 메타데이터 파일 생성

1. 저장소 루트(`package.json`과 같은 레벨)에 `action.yml`을 생성합니다.

   ```yaml
   name: "Joke Action"
   description: "Fetches a random joke and exposes it as an output"

   outputs:
     joke:
       description: "The fetched joke text"

   runs:
     using: node24
     main: dist/index.js
   ```

1. 액션 메타데이터 파일을 `main` 브랜치에 커밋하고 푸시합니다:

   ```sh
   git add action.yml
   git commit -m "Add action metadata file"
   git push
   ```

1. 변경사항이 GitHub에 푸시되면 Mona가 작업을 검토하고 다음 단계를 안내합니다.
