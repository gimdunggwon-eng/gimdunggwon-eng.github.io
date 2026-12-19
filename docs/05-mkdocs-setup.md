# 05. MkDocs 설치 및 프로젝트 구조 설정

이번 단원에서는 Markdown 파일을 HTML 웹페이지로 변환하고, 로컬 브라우저에서 확인하는 방법을 다룹니다.

## 1. MkDocs 설치

MkDocs는 Markdown 파일을 활용해 정적 사이트(HTML)를 생성하는 도구입니다. 주로 소프트웨어 문서화를 위해 설계되었으며 Python 기반으로 만들어졌습니다.

Python이 설치되어 있다면 `pip`를 이용해 설치할 수 있습니다.

```bash
pip install mkdocs-material
```

`mkdocs-material`은 MkDocs 본체와 Material 테마를 함께 설치합니다.

### 설치 확인

```bash
mkdocs --version
```

버전 번호가 출력되면 설치가 완료된 것입니다.

## 2. 프로젝트 폴더 구조

원하는 위치에 폴더를 만들고 VS Code에서 `File → Open Folder`를 선택해 엽니다. 원본 자료에서는 기존 Note 폴더를 프로젝트 폴더로 사용합니다.

터미널에서 프로젝트를 초기화합니다.

```bash
mkdocs new .
```

명령을 실행하면 다음과 같은 구조가 생성됩니다.

```text
프로젝트 폴더/
├── docs/
│   └── index.md
└── mkdocs.yml
```

| 항목 | 역할 |
|---|---|
| `docs/` | Markdown 파일을 저장하는 폴더 |
| `docs/index.md` | 웹사이트 첫 화면에 표시되는 파일 |
| `mkdocs.yml` | 웹사이트 제목, 테마 등을 설정하는 파일 |

## 3. mkdocs.yml 기본 설정

`mkdocs.yml`은 웹사이트의 설정 파일입니다. 원본 자료는 제목과 테마 등의 설정을 언급하지만, 이 항목에 대한 구체적인 설정 예시는 제공하지 않습니다.

## 4. 로컬에서 미리 보기

설정이 끝나면 다음 명령어로 내 컴퓨터에서 웹사이트를 미리 볼 수 있습니다.

```bash
mkdocs serve
```

터미널에 다음과 같은 메시지가 나타나면 로컬 서버가 작동 중인 것입니다.

```text
INFO - Serving on http://127.0.0.1:8000/
```

브라우저에서 다음 주소로 접속합니다.

```text
http://127.0.0.1:8000
```

`docs/index.md`의 내용이 웹페이지로 표시됩니다. Material 테마가 적용되며, `docs/index.md`를 수정하고 저장하면 화면이 자동으로 업데이트됩니다.

### 서버 종료

미리 보기를 종료하려면 터미널에서 `Ctrl + C`를 누릅니다.

변경 사항이 반영되지 않으면 터미널에서 서버를 종료한 뒤 `mkdocs serve`를 다시 실행합니다.

## 5. serve와 build의 차이

- `mkdocs serve`: 로컬에서 웹페이지를 미리 확인합니다. 생성된 HTML은 미리 보기 서버에서 사용됩니다.
- `mkdocs build`: 변환된 HTML 문서를 파일로 생성해 저장합니다.

## 핵심 명령어

| 명령어 | 기능 |
|---|---|
| `pip install mkdocs-material` | MkDocs와 Material 테마 설치 |
| `mkdocs --version` | 설치 버전 확인 |
| `mkdocs new .` | 현재 폴더에 프로젝트 초기화 |
| `mkdocs serve` | 로컬 미리 보기 서버 실행 |
| `Ctrl + C` | 서버 종료 |
| `mkdocs build` | HTML 파일 생성 |
