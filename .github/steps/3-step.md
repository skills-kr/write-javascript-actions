## Step 3: 액션 번들링하기

잘했습니다! :tada:

소스 파일을 생성하고 로컬에서 테스트했으니, 이제 GitHub 워크플로우에서 사용할 수 있도록 액션을 번들링할 차례입니다.

### 📖 이론: 액션 번들링

누군가 워크플로우에서 여러분의 액션을 사용하면, GitHub는 전체 코드 패키지를 다운로드하여 실행합니다. 따라서 `@actions/core`와 `request-promise` 패키지 등 JavaScript 코드 실행에 필요한 모든 패키지 의존성을 포함해야 합니다.

`node_modules` 디렉토리를 커밋하면 저장소 크기와 성능에 문제가 생기므로, `@vercel/ncc` 같은 번들링 도구를 사용하여 코드와 의존성을 하나의 `dist/index.js` 파일로 결합하여 배포할 수 있습니다.

### ⌨️ 활동: 빌드 설정 및 번들링

1. `package.json`의 기존 `scripts` 객체 안에 새 `build` 스크립트를 추가합니다:

   ```json
   "scripts": {
      // 기존 스크립트...
     "build": "ncc build src/main.js -o dist"
   }
   ```

1. 빌드 명령을 실행합니다. 번들링된 `index.js` 파일이 포함된 `dist/` 디렉토리가 생성됩니다:

   ```sh
   npm run build
   ```

1. (선택사항) 번들링된 액션을 실행하여 동작을 확인합니다:

   ```sh
   node dist/index.js
   ```

1. 변경사항을 `main` 브랜치에 커밋하고 푸시합니다:

   ```sh
   git add .
   git commit -m "Add ncc build script and bundled dist/index.js"
   git push
   ```

1. 변경사항이 GitHub에 푸시되면 Mona가 작업을 검토하고 다음 단계를 안내합니다.
