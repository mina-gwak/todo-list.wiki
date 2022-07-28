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