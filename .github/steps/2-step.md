## Step 2: 소스 파일 생성 및 로컬 실행

잘했습니다! 프로젝트를 초기화하고 의존성을 설치했으니, 이제 Dad Jokes GitHub Action의 소스 파일을 만들 차례입니다.

### 📖 이론: GitHub Actions 툴킷

`@actions/core` 라이브러리는 [GitHub Actions Toolkit](https://github.com/actions/toolkit)의 핵심 라이브러리로, JavaScript GitHub Actions를 빌드하기 위한 패키지 모음입니다. GitHub Actions 런타임 환경과 상호작용하고, 액션 입력을 받고, 다른 워크플로우 단계를 위한 출력을 생성하는 필수 메서드를 제공합니다.

> [!TIP]
> [GitHub Actions Toolkit](https://github.com/actions/toolkit)에는 GitHub API와 상호작용하기 위한 `@actions/github`, 아티팩트 업로드/다운로드를 위한 `@actions/artifact` 등 다른 유용한 라이브러리도 포함되어 있습니다.
>
> 자세한 내용은 [actions/toolkit](https://github.com/actions/toolkit) 저장소를 참고하세요.

### ⌨️ 활동: Dad Jokes 액션 구현하기

소스 파일을 생성하고 액션의 로직을 구현해 봅시다.

1. JavaScript 파일을 담을 `src/` 디렉토리를 생성합니다:

1. `icanhazdadjoke.com` API에서 농담을 가져오는 로직을 담을 `src/joke.js` 파일을 생성합니다:

   ```js
   import request from "request-promise";

   const options = {
     method: "GET",
     uri: "https://icanhazdadjoke.com/",
     headers: {
       Accept: "application/json",
       "User-Agent": "Writing JavaScript action GitHub Skills exercise.",
     },
     json: true,
   };

   async function getJoke() {
     const res = await request(options);
     return res.joke;
   }

   export default getJoke;
   ```

   `getJoke` 함수는 `icanhazdadjoke.com` API에 HTTP GET 요청을 보내고 랜덤 아재 개그를 반환합니다.

   다른 파일에서 사용할 수 있도록 `getJoke` 함수를 내보냅니다.

1. 액션의 메인 진입점이 될 `src/main.js`를 생성합니다:

   ```js
   import getJoke from "./joke.js";
   import * as core from "@actions/core";

   async function run() {
     const joke = await getJoke();
     console.log(joke);
     core.setOutput("joke", joke);
   }

   run();
   ```

   `getJoke` 함수를 호출한 후 `core.setOutput()`으로 GitHub Action의 `joke` 출력을 설정합니다.

1. 로컬에서 액션을 실행하여 동작을 확인합니다:

   ```sh
   node src/main.js
   ```

1. 커밋하고 푸시합니다:

   ```sh
   git add src/
   git commit -m "Add Dad Joke action source files"
   git push
   ```

1. 변경사항이 GitHub에 푸시되면 Mona가 작업을 검토하고 다음 단계를 안내합니다.
