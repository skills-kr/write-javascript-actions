## Step 5: 워크플로우 작성 및 출력 활용하기

잘했습니다! :clap: Dad Jokes GitHub Action을 만들고 메타데이터를 정의했습니다.

이제 여러분의 액션을 모든 GitHub 저장소에서 사용할 준비가 되었습니다!

### ⌨️ 활동: 워크플로우 작성하기

Dad Jokes 액션을 사용하는 GitHub Actions 워크플로우를 만들어서 실제로 동작하는 모습을 확인합시다!

1. 다음 이름으로 새 GitHub Actions 워크플로우 파일을 생성합니다

   ```txt
   .github/workflows/joke-action.yml
   ```

1. 워크플로우 파일에 다음 내용을 추가합니다:

   ```yaml
   name: Joke Action
   run-name: {% raw %}Dad Joke for issue ${{ github.event.issue.number }} by ${{ github.event.comment.user.login }}{% endraw %}

   on:
    issue_comment:
      types: [created]

   permissions:
    issues: write
    contents: read
  
   jobs:
     joke:
       if: startsWith(github.event.comment.body, '/joke')
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v5
         - name: Get Joke
           id: get-joke
           uses: ./
         - name: Create comment
           uses: peter-evans/create-or-update-comment@v5
           with:
            issue-number: {% raw %}${{ github.event.issue.number }}{% endraw %}
            body: {% raw %}${{ steps.get-joke.outputs.joke }}{% endraw %}
   ```

   이 워크플로우는 저장소의 모든 새 이슈 댓글에 대해 트리거됩니다.

   `if` 조건문 덕분에 `joke` 작업은 댓글이 `/joke`로 시작하는 경우에만 실행됩니다.

1. 워크플로우 파일을 `main` 브랜치에 커밋하고 푸시합니다:

   ```sh
   git add .github/workflows/joke-action.yml
   git commit -m "Add workflow to test joke action"
   git push
   ```


1. 워크플로우가 GitHub에 푸시되면 Mona가 작업을 검토하고 다음 단계를 안내합니다.
