# 06. Git 기초 배포

앞 단원에서는 `mkdocs serve`를 이용해 내 컴퓨터에서만 웹페이지를 확인했습니다. 이번 단원은 파일을 GitHub에 올리고 인터넷에 공개하는 방법을 다룹니다.

## 1. Repository 만들기 및 Pages 설정

GitHub Pages는 Repository 이름을 사용자 이름과 동일한 형식으로 만들면 `.github.io` 형식의 웹사이트 주소를 제공합니다.

Repository 이름 규칙은 다음과 같습니다.

```text
<username>.github.io
```

예를 들어 GitHub 사용자 이름이 `hong-gildong`이라면 Repository 이름은 다음과 같습니다.

```text
hong-gildong.github.io
```

웹사이트 주소는 다음과 같은 형식입니다.

```text
https://hong-gildong.github.io
```

여기서 username은 로그인 이메일 주소가 아니라 GitHub 사용자 이름을 의미합니다.

사용자 이름과 Repository 이름이 일치하지 않는 경우에는 다음과 같은 주소 형식을 사용합니다.

```text
https://hong-gildong.github.io/repository_name
```

## 2. GitHub Actions 설정

원본 자료에서 다루는 항목은 다음과 같습니다.

- GitHub Pages 설정 변경
- Actions 실행 확인
- 이후 작업 흐름
- 터미널을 이용한 배포 방법

다만 원본 파일에는 각 설정 화면, 구체적인 설정값, 터미널 명령어가 기재되어 있지 않습니다. 따라서 이 페이지에서는 해당 항목을 학습 목차로 정리했습니다.

## 핵심 정리

- 로컬 서버에서 확인한 웹사이트를 GitHub에 올려 인터넷에 공개하는 것이 목표입니다.
- 사용자 이름과 같은 Repository 이름을 사용하면 `username.github.io` 형식의 주소를 사용할 수 있습니다.
- GitHub Pages 설정과 Actions 실행 여부를 확인해야 합니다.
