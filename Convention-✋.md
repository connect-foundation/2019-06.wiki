
## 코드 스타일
- airbnb설정을 기본으로 한다.
- 그외의 컨벤션은 링크를 참조한다. [참고](https://ui.toast.com/fe-guide/ko_CODING-CONVENSION/)

### prettierc
```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "tabWidth": 2,
  "printWidth": 100,
  "semi": true,
  "useTabs": false,
  "endOfLine": "lf",
  "bracketSpacing": true,
  "jsxBracketSameLine": true
}

```
<br>

### editorconfig
```
root = true

[*]
indent_style = space
indent_size = 2
tab_width = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```
<br>

### 파일명
```
directory: _ (ex: node_modules)
file: - (ex: express-session)
```

<br>

## Commit컨벤션
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
- type
    - feat (기능 추가)
    - fix (버그 수정)
    - docs (문서화)
    - style (포맷팅, 세미 콜론, …)
    - refactor (코드 개선)
    - test (테스트 추가)
    - chore (사소한 일)
    - build (소스를 빌드할 때)
    - ci (지속적 통합)
    - perf (성능 개선)
    - revert (코드를 되돌렸을 때)
- scope: type내에서 변경사항
- subject: 변경 내용 요약
- body: 변경에 대한 이유

```js
module.exports = {
  rules: {
    'body-leading-blank': [1, 'always'],
    'footer-leading-blank': [1, 'always'],
    'header-max-length': [2, 'always', 72],
    'scope-case': [2, 'always', 'lower-case'],
    'subject-case': [2, 'never', ['sentence-case', 'start-case', 'pascal-case', 'upper-case']],
    'subject-empty': [2, 'never'],
    'subject-full-stop': [2, 'never', '.'],
    'type-case': [2, 'always', 'lower-case'],
    'type-empty': [2, 'never'],
    'type-enum': [
      2,
      'always',
      ['build', 'chore', 'ci', 'docs', 'feat', 'fix', 'perf', 'refactor', 'revert', 'style', 'test'],
    ],
  },
};

```

<br>

## PR컨벤션
- 함수 하나에 개인당 testcase 3개씩 돌려보기
- 코드리뷰 approve 필수
- 테스트 코드가 동작해야만 PR가능

<br>

## 코드리뷰 문화
- 1커밋도 가능
- 10커밋 이하 장려
- 최소 2명 리뷰 후 merge
- 코드만 있다면 언제든 요청가능 (근무시간)
    - 슬랙 알람으로 코드리뷰 요청 확인

<br>

## 깃 hooks

### huskyrc
```json
{
  "hooks": {
    "pre-commit": "pretty-quick --staged && npm test",
    "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
  }
}
```

<br>

## 깃 플로우

- master
  - fe
    - release: 이번 출시 버전을 준비하는 브랜치
    - develop: 승인받은 feature들만 merge되는 브랜치 
    - feature: 기능을 개발하는 브랜치
    - hotfix: 출시 버전에 발생한 버그를 급하게 수정하는 브랜치
  - be
    - release
    - develop
    - feature
    - hotfix

- [참고](http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)

