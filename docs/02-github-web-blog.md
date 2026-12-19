# 02. GitHub와 Web Blog 시작하기

## 1. 저장소 기능 (Repository)

Repository(저장소)는 코드와 파일을 저장하는 공간입니다. 내 컴퓨터와 GitHub 원격 저장소 사이에서 파일을 주고받을 수 있습니다.

- **Push**: 내 컴퓨터의 변경 사항을 GitHub 원격 저장소에 올리는 작업입니다.
- **Pull**: 원격 저장소의 변경 사항을 내 컴퓨터로 가져오는 작업입니다.

```text
내 컴퓨터 -- push --> GitHub (remote)
내 컴퓨터 <-- pull -- GitHub (remote)
```

## 2. 버전 관리 (Version Control)

파일을 수정할 때마다 이전 상태를 기억하고 변경 이력을 관리하는 기능입니다.

### Commit

버전 관리의 기본 단위입니다. 파일을 수정하고 저장한 내용을 기록하며, 누가 언제 어떤 내용을 변경했는지 추적할 수 있습니다.

### Branch

기존 코드에서 가지를 뻗듯 독립적인 작업 공간을 만드는 기능입니다.

### Pull Request와 Merge

개발 Branch에서 작업하고 테스트가 끝난 코드를 Main Code에 합치는 과정과 관련된 기능입니다. Pull Request는 합치기를 요청하고, Merge는 실제로 내용을 합치는 작업입니다.

## 3. 협업 (Collaboration)

Repository에 저장된 내용을 공개 또는 비공개로 설정할 수 있습니다. 공개 저장소는 인터넷을 통해 누구나 내용을 볼 수 있고, 참여 권한이 있는 사람들과 협업할 수 있습니다.

## 4. GitHub Pages - 무료 웹 호스팅

GitHub에 가입하고 파일을 올린 뒤, 실제 URL로 접속할 수 있도록 웹사이트를 공개하는 기능입니다. 원본 자료에서는 이전 단원에서 작성한 `calcu02.html`을 배포하는 예를 들고 있습니다.

**호스팅(Hosting)**은 홈페이지를 인터넷에서 이용할 수 있도록 서비스하는 것을 뜻합니다.

## 핵심 정리

- Repository: 코드와 파일을 저장하는 공간
- Push / Pull: 원격 저장소와 파일을 주고받는 작업
- Commit: 변경 이력을 기록하는 단위
- Branch: 독립적인 작업 공간
- Pull Request / Merge: 작업 내용을 검토하고 합치는 과정
- GitHub Pages: GitHub 저장소의 웹사이트를 인터넷에 공개하는 기능
