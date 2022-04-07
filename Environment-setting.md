### 깃허브 프로젝트, 이슈 설정 및 템플릿 작성

- 깃허브의 프로젝트, 이슈 기능을 활용해 진행 상황을 관리
- TO DO LIST 프로젝트 하나로 진행
(각자 별도의 프로젝트를 운영하려고 했으나, 가독성을 위해 통합)
- 통일성을 위해 이슈와 PR 템플릿을 만들어서 적용

### `package.json`, `webpack.config.cjs` 설정

- webpack은 추후 json-server 활용을 위해 `.cjs` 로 설정
- babel loader를 통해 js 파일을 번들링
    - babel.config.json 파일에서 요구 사항대로 전세계 1% 범위 브라우저에서 지원되도록 설정
- mini css extract plugin ∙ css loader ∙ sass loader 로 scss 파일을 번들링
- html webpack plugin 적용해 `index.html` 파일을 번들링
- 변경이 이루어지는 js, scss 파일에 대해 webpack이 자동으로 다시 번들링

### json-server 환경 설정 및 적용

- 서버 구축을 위해 json-server 사용
- 아래와 같은 형식의 데이터 구조로 설정
```
Task

- id
- title
- contents
- author(userId)
- column(columnId)

Column

- id
- name

Action

- id
- user(userId)
- type
- contents: []
- time

User

- id
- userName
- password
- profile
```

- Todo를 등록하거나 수정하는 등의 사용자 액션이 발생했을 때, 들어온 `request`를 처리하면서 `request.body`의 데이터를 가공  
→ `db.json`에 `action` 데이터로 넣어줄 수 있도록 함
