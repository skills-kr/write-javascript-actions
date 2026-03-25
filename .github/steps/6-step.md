## Step 6: 트리거 및 검증

멋집니다! :rocket: Dad Jokes GitHub Action을 만들고, 메타데이터를 정의하고, 이를 사용하는 워크플로우까지 작성했습니다.

이제 남은 것은 테스트뿐입니다!

### ⌨️ 활동: 액션 사용해 보기

1. 이 이슈(또는 새 이슈)에 `/joke` 텍스트로 댓글을 작성합니다

1. **Actions** 탭에서 `Joke Action` 워크플로우가 완료되는지 확인합니다:

   <img width="400" alt="Joke Action 워크플로우 실행이 성공적으로 완료된 스크린샷" src="https://raw.githubusercontent.com/skills-kr/write-javascript-actions/main/.github/images/joke-action-workflow-run.png" />


1. 이슈로 돌아가면 `github-actions[bot]`이 랜덤 아재 개그가 담긴 새 댓글을 게시한 것을 확인할 수 있습니다!

1. 새 Dad Joke 워크플로우가 **성공적으로** 완료되면 Mona가 실습 리뷰를 게시합니다!

   <details>
   <summary>문제가 있나요? 🤷</summary><br/>

   워크플로우가 트리거되지 않거나 실패하는 경우:
   - 댓글이 정확히 `/joke`로 시작하는지 확인하세요
   - Actions 탭에서 오류 메시지를 확인하세요
   - `dist/index.js` 파일이 존재하고 커밋되었는지 확인하세요
   - 소스 코드를 업데이트한 경우 `npm run build`로 다시 번들링하고 변경사항을 푸시했는지 확인하세요
   - `action.yml` 파일의 형식이 올바른지 확인하세요

   </details>
