## 서버 폴더 구조

```
📦server
 ┣ 📂controller # API 라우터
 ┃ ┣ 📜__init__.py
 ┃ ┣ 📜download.py
 ┃ ┣ 📜get_reply_keywords.py
 ┃ ┣ 📜get_reply_text.py
 ┃ ┣ 📜history.py
 ┃ ┗ 📜video.py
 ┣ 📂crawler # 댓글 크롤러
 ┣ 📂models  # database schema 
 ┃ ┣ 📜__init__.py
 ┃ ┣ 📜download.py
 ┃ ┣ 📜history.py
 ┃ ┣ 📜response.py
 ┃ ┗ 📜video.py
 ┣ 📂pytube  # 영상 다운로드 모듈
 ┣ 📂sentiment # 감성분석
 ┃ ┣ 📂model
 ┃ ┃ ┗ 📂slang
 ┃ ┃ ┃ ┗ 📜slang_dict.txt
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📜__init__.py
 ┃ ┃ ┣ 📜preprocess.py
 ┃ ┃ ┣ 📜sentiment_analysis.py
 ┃ ┃ ┗ 📜test.py
 ┃ ┣ 📜README.md
 ┃ ┗ 📜requirements.txt
 ┣ 📂slang # 욕설사전
 ┃ ┣ 📜slang.ipynb
 ┃ ┣ 📜slang_dict.txt
 ┃ ┣ 📜slang_dict_en.txt
 ┃ ┗ 📜slang_dict_kr.txt
 ┣ 📂src   # 구현 로직
 ┃ ┣ 📜download.py
 ┃ ┣ 📜keyword.py
 ┃ ┣ 📜reply_gif.py
 ┃ ┣ 📜thumbnail.py
 ┃ ┗ 📜utils.py
 ┣ 📂tensorflow  # 감성분석 코드
 ┃ ┣ 📂model
 ┃ ┃ ┗ 📂word2vec
 ┃ ┃ ┃ ┣ 📜word2vec.model
 ┃ ┃ ┃ ┣ 📜word2vec.model.trainables.syn1neg.npy
 ┃ ┃ ┃ ┗ 📜word2vec.model.wv.vectors.npy
 ┃ ┗ 📂src
 ┃ ┃ ┣ 📜SentimentAnalysisEN.py
 ┃ ┃ ┣ 📜SentimentAnalysisKR.py
 ┃ ┃ ┣ 📜glove.ipynb
 ┃ ┃ ┣ 📜test_EN.ipynb
 ┃ ┃ ┗ 📜test_KR.ipynb
 ┣ 📜README.md
 ┣ 📜__init__.py
 ┣ 📜app.py
 ┣ 📜db_connect.py
 ┣ 📜helper.py
 ┣ 📜iogiftest2.gif
 ┣ 📜requirements.txt
 ┣ 📜run.py    # 시작 포인트
 ┣ 📜run_crawler.sh
 ┣ 📜thread_job.py
```

## 클라이언트 폴더 구조

```
📦client
 ┣ 📂.storybook
 ┃ ┗ 📜config.js
 ┣ 📂functions
 ┃ ┣ 📜.eslintrc.js
 ┃ ┣ 📜.gitignore
 ┃ ┣ 📜index.js
 ┃ ┣ 📜package-lock.json
 ┃ ┗ 📜package.json
 ┣ 📂public
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂css
 ┃ ┃ ┃ ┣ 📜foundation-icons.css
 ┃ ┃ ┃ ┣ 📜foundation-icons.woff
 ┃ ┃ ┃ ┗ 📜foundation.min.css
 ┃ ┃ ┗ 📂js
 ┃ ┃ ┃ ┗ 📜firebaseui.js
 ┃ ┗ 📜index.html
 ┣ 📂src
 ┃ ┣ 📂_locale
 ┃ ┃ ┗ 📜ko.js
 ┃ ┣ 📂components
 ┃ ┃ ┣ 📜app-footer.js
 ┃ ┃ ┣ 📜filter-list.js
 ┃ ┃ ┣ 📜modal-report.js
 ┃ ┃ ┣ 📜modal-request-report.js
 ┃ ┃ ┣ 📜nav-top.js
 ┃ ┃ ┗ 📜report-list.js
 ┃ ┣ 📂libs
 ┃ ┃ ┣ 📜actions.js
 ┃ ┃ ┣ 📜i18n.js
 ┃ ┃ ┣ 📜redux-zero.js
 ┃ ┃ ┗ 📜store.js
 ┃ ┣ 📂pages
 ┃ ┃ ┣ 📜page-login.js
 ┃ ┃ ┗ 📜page-reports.js
 ┃ ┣ 📂scss
 ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┣ 📜app-footer.scss
 ┃ ┃ ┃ ┣ 📜filter-list.scss
 ┃ ┃ ┃ ┣ 📜modal-report.scss
 ┃ ┃ ┃ ┣ 📜modal-request-report.scss
 ┃ ┃ ┃ ┣ 📜nav-top.scss
 ┃ ┃ ┃ ┗ 📜report-list.scss
 ┃ ┃ ┣ 📂pages
 ┃ ┃ ┃ ┣ 📜page-login.scss
 ┃ ┃ ┃ ┗ 📜page-reports.scss
 ┃ ┃ ┣ 📜init.scss
 ┃ ┃ ┣ 📜main.scss
 ┃ ┃ ┗ 📜vars.scss
 ┃ ┣ 📂stories
 ┃ ┃ ┗ 📜index.stories.js
 ┃ ┗ 📜main.js
 ┣ 📂test
 ┃ ┗ 📜index.html
 ┣ 📜.babelrc
 ┣ 📜.codebeatignore
 ┣ 📜.eslintignore
 ┣ 📜.eslintrc.js
 ┣ 📜.firebaserc
 ┣ 📜.gitignore
 ┣ 📜.travis.yml
 ┣ 📜README.md
 ┣ 📜database.rules.json
 ┣ 📜firebase.json
 ┣ 📜firestore.indexes.json
 ┣ 📜firestore.rules
 ┣ 📜package-lock.json
 ┣ 📜package.json
 ┣ 📜postcss.config.js
 ┣ 📜storage.rules
 ┣ 📜wct.conf.json
 ┗ 📜webpack.config.js
```

## 테스트하기

- 개발과정 테스트

```bash
# client 폴더로 이동
cd client

# webpack-dev-server 실행
npm run dev

# UI 테스트
npm run storybook
```

- 배포 전 테스트

```bash
# Travis CI 자동 Build 검사
# 단위 테스트
npm test
```

## 배포하기

```bash
# Develop 버전 배포
npm run bundle

# Production 버전 배포
npm run production

## main-bundle.js 생성 후, server에서 구동
## (이후, 파이어베이스에서 사용할 예정)
```

[Accordion](http://101.101.167.71:30000) 에서 관리 가능