# Troubleshooting and Glossary
## 웹 개발 용어 사전 및 실전 오류 해결 가이드

웹사이트를 제작하고 관리하다 보면 다양한 개발 용어와 프로그램, 명령어를 접하게 된다. 또한 코드 작성뿐만 아니라 파일 관리, 로컬 환경 설정, Git을 이용한 버전 관리, GitHub 업로드, 웹사이트 배포 등 여러 작업을 수행해야 한다.

이 문서에서는 웹 개발에 필요한 핵심 용어부터 실제 작업 과정에서 사용하는 명령어, 자주 발생하는 오류와 해결 방법까지 종합적으로 정리한다.

이 페이지는 단순한 용어 사전이 아니라 웹사이트를 제작하고 유지보수할 때 참고할 수 있는 실전 기술 매뉴얼이다.

---

# PART 1. Basic Concepts
## 1. 웹 개발 기본 용어

### 1-1. 웹사이트의 기본 구조

| 용어 | 설명 |
|---|---|
| Website | 여러 웹페이지가 모여 구성된 웹사이트 |
| Webpage | 브라우저에서 표시되는 하나의 웹페이지 |
| HTML | 웹페이지의 기본 구조와 콘텐츠를 작성하는 마크업 언어 |
| CSS | 웹페이지의 디자인과 배치, 색상 등을 담당하는 스타일 언어 |
| JavaScript | 웹페이지에 동적인 기능과 상호작용을 추가하는 프로그래밍 언어 |
| DOM | 브라우저가 HTML 문서를 객체 형태로 표현한 구조 |
| Browser | 웹페이지를 해석하고 표시하는 프로그램 |
| URL | 인터넷상의 웹페이지나 파일의 위치를 나타내는 주소 |
| HTTP | 웹 브라우저와 서버가 데이터를 주고받을 때 사용하는 통신 규칙 |
| HTTPS | 암호화를 통해 통신을 보호하는 HTTP 방식 |
| Domain | 인터넷에서 웹사이트를 찾아가기 위한 이름 |
| Hosting | 웹사이트의 파일을 서버에 저장하고 인터넷에 공개하는 서비스 |
| Server | 요청에 따라 웹페이지나 데이터를 제공하는 시스템 |
| Client | 서버에 요청을 보내는 사용자 측 프로그램 또는 장치 |
| Front-end | 사용자가 직접 보고 조작하는 웹사이트 영역 |
| Back-end | 서버와 데이터베이스 등 웹사이트 내부에서 작동하는 영역 |
| Responsive Design | 화면 크기에 맞춰 웹페이지의 배치를 조정하는 설계 방식 |
| Favicon | 브라우저 탭이나 즐겨찾기에 표시되는 웹사이트 아이콘 |
| Cache | 자주 사용하는 파일이나 데이터를 임시로 저장하는 기능 |
| Cookie | 웹사이트가 브라우저에 저장하는 작은 데이터 |
| Session | 사용자와 서버 사이의 일정한 이용 상태를 관리하는 방식 |

### 1-2. 웹 개발 파일 확장자

| 확장자 | 용도 |
|---|---|
| `.html` | 웹페이지 구조 |
| `.css` | 웹페이지 디자인 |
| `.js` | JavaScript 코드 |
| `.md` | Markdown 문서 |
| `.yml` | YAML 설정 파일 |
| `.yaml` | YAML 설정 파일 |
| `.json` | 데이터 및 설정을 표현하는 파일 |
| `.py` | Python 프로그램 |
| `.png` | 이미지 파일 |
| `.jpg` | 이미지 파일 |
| `.jpeg` | 이미지 파일 |
| `.svg` | 벡터 이미지 |
| `.gif` | 움직이는 이미지 또는 정적 이미지 |
| `.ico` | 아이콘 파일 |
| `.webp` | 웹 환경에 적합한 이미지 형식 |
| `.mp4` | 동영상 파일 |
| `.pdf` | 문서 파일 |
| `.txt` | 일반 텍스트 파일 |
| `.gitignore` | Git 추적 제외 대상 설정 파일 |

### 1-3. 개발 환경 관련 용어

| 용어 | 설명 |
|---|---|
| IDE | 코드 작성, 실행, 디버깅 등을 지원하는 통합 개발 환경 |
| Code Editor | 소스 코드를 편집하는 프로그램 |
| Terminal | 명령어를 입력하여 컴퓨터 작업을 수행하는 인터페이스 |
| CLI | 명령어를 통해 프로그램을 조작하는 방식 |
| GUI | 그래픽 화면과 버튼을 이용하여 프로그램을 조작하는 방식 |
| Local Environment | 사용자의 컴퓨터에서 작동하는 작업 환경 |
| Remote Environment | 외부 서버나 원격 컴퓨터에서 작동하는 환경 |
| Path | 파일이나 폴더의 위치를 나타내는 경로 |
| Relative Path | 현재 파일이나 기준 위치를 바탕으로 작성하는 상대 경로 |
| Absolute Path | 드라이브 또는 최상위 위치부터 작성하는 절대 경로 |
| Dependency | 프로그램 실행에 필요한 외부 패키지나 라이브러리 |
| Package | 특정 기능을 제공하는 프로그램 구성 요소 |
| Version | 프로그램이나 파일의 특정 상태 또는 버전 |
| Debugging | 프로그램의 오류를 찾아 수정하는 과정 |

---

# PART 2. Local Development
## 2. 로컬 환경과 파일 관리

로컬(Local)은 인터넷에 공개된 서버가 아니라 자신의 컴퓨터에서 직접 작업하는 환경을 의미한다.

웹사이트를 수정할 때는 일반적으로 로컬에서 먼저 작업하고, 결과를 확인한 뒤 GitHub에 업로드한다.

### 2-1. 로컬과 원격 환경의 차이

| 구분 | 로컬(Local) | 원격(Remote) |
|---|---|---|
| 위치 | 개인 컴퓨터 | GitHub 등 외부 서비스 |
| 주요 역할 | 파일 작성 및 수정 | 변경 사항 저장 및 공유 |
| 파일 수정 | 직접 수정 | 주로 업로드된 결과를 관리 |
| 미리보기 | 로컬 서버로 확인 | 실제 인터넷 주소로 확인 |
| 접근 | 자신의 컴퓨터에서 작업 | 인터넷을 통해 접근 |

**중요한 점**

로컬에서 파일을 수정했다고 해서 인터넷에 공개된 웹사이트까지 자동으로 변경되는 것은 아니다.

일반적인 작업 순서는 다음과 같다.

1. 로컬 파일 수정
2. 로컬 웹사이트 미리보기
3. 오류 검사 및 빌드
4. Git Commit
5. Git Push
6. GitHub Actions 배포
7. 실제 웹사이트 확인

### 2-2. 프로젝트 폴더 구조

MkDocs 프로젝트는 일반적으로 다음과 같은 구조로 관리한다.

```text
project/
│
├── mkdocs.yml
├── .gitignore
│
├── docs/
│   ├── index.md
│   │
│   ├── stylesheets/
│   │   └── extra.css
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── favicon.png
│   │
│   └── reference/
│       ├── glossary.md
│       └── troubleshooting.md
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
└── site/
```

| 파일 또는 폴더 | 역할 |
|---|---|
| `mkdocs.yml` | 웹사이트 전체 설정 |
| `.gitignore` | Git에서 제외할 파일 지정 |
| `docs/` | 실제 웹사이트 콘텐츠 저장 |
| `index.md` | 메인 페이지 문서 |
| `stylesheets/` | CSS 파일 저장 |
| `assets/` | 이미지 및 기타 자료 저장 |
| `.github/workflows/` | GitHub Actions 설정 |
| `site/` | 빌드된 웹사이트 결과물 |

**주의:** `site/` 폴더는 일반적으로 자동 생성되는 결과물이다. 별도의 이유가 없다면 직접 수정하지 않고, 원본인 `docs/`와 설정 파일을 수정해야 한다.

### 2-3. Windows PowerShell 기본 명령어

로컬 작업에서는 PowerShell을 자주 사용한다.

| 명령어 | 기능 |
|---|---|
| `Get-Location` | 현재 작업 위치 확인 |
| `Get-ChildItem` | 현재 폴더의 파일과 폴더 확인 |
| `Set-Location` | 작업 폴더 이동 |
| `Get-Content` | 파일 내용 읽기 |
| `Get-Item` | 파일 정보 확인 |
| `Test-Path` | 파일이나 폴더 존재 여부 확인 |
| `New-Item` | 새 파일 또는 폴더 생성 |
| `Copy-Item` | 파일 복사 |
| `Move-Item` | 파일 이동 |
| `Remove-Item` | 파일 삭제 |
| `Select-String` | 파일 내용에서 특정 문자열 검색 |
| `Format-Hex` | 파일의 16진수 데이터 확인 |
| `Clear-Host` | PowerShell 화면 지우기 |

#### 현재 위치 확인

```powershell
Get-Location
```

#### 프로젝트 폴더로 이동

```powershell
Set-Location "C:\Users\user\Desktop\파이썬\web"
```

#### 폴더 내부 파일 확인

```powershell
Get-ChildItem
```

#### 특정 파일이 존재하는지 확인

```powershell
Test-Path .\mkdocs.yml
```

결과가 `True`이면 파일이 존재하며, `False`이면 해당 위치에서 찾을 수 없다는 의미이다.

#### 파일 내용 확인

```powershell
Get-Content .\mkdocs.yml
```

#### 파일 크기와 위치 확인

```powershell
Get-Item .\docs\stylesheets\extra-v3.css |
Select-Object FullName, Length
```

#### 특정 문자열 검색

```powershell
Select-String -Path .\mkdocs.yml -Pattern "extra_css"
```

### 2-4. 파일 경로 이해하기

파일 경로는 오류가 발생하는 가장 흔한 원인 중 하나이다.

**절대 경로 예시**

```text
C:\Users\user\Desktop\파이썬\web\docs\index.md
```

**상대 경로 예시**

```text
docs/index.md
```

상대 경로는 기준 위치에 따라 실제 파일이 달라질 수 있다.

Windows 경로에서는 `\`를 자주 사용하지만, Markdown과 웹페이지의 파일 경로에서는 `/`를 사용하는 것이 일반적이다.

**잘못된 예시**

```markdown
![이미지](C:\Users\user\Desktop\image.png)
```

**올바른 예시**

```markdown
![이미지](assets/images/image.png)
```

웹사이트에 공개할 파일은 로컬 컴퓨터의 임의 위치가 아니라 프로젝트 내부에 저장하는 것이 좋다.

### 2-5. 로컬 서버 실행과 미리보기

MkDocs에서는 `mkdocs serve`를 사용하여 로컬 웹사이트를 확인할 수 있다.

```powershell
mkdocs serve
```

실행이 정상적으로 되면 보통 다음 주소에서 확인할 수 있다.

```text
http://127.0.0.1:8000/
```

또는

```text
http://localhost:8000/
```

**주요 개념**

| 용어 | 설명 |
|---|---|
| localhost | 현재 컴퓨터 자신을 가리키는 이름 |
| 127.0.0.1 | 로컬 컴퓨터를 가리키는 IP 주소 |
| Port | 하나의 컴퓨터에서 네트워크 서비스를 구분하는 번호 |
| Live Reload | 파일 변경을 감지하여 미리보기를 자동 갱신하는 기능 |
| Local Server | 자신의 컴퓨터에서 실행하는 테스트용 서버 |

`mkdocs serve`를 실행한 터미널은 서버가 작동하는 동안 계속 열어 두어야 한다.

서버를 종료하려면 다음 키를 사용한다.

```text
Ctrl + C
```

### 2-6. 로컬 파일을 수정할 때 지켜야 할 사항

1. 수정하기 전에 기존 파일을 확인한다.
2. 중요한 파일은 수정 전 백업을 고려한다.
3. 원본 문서와 빌드 결과물을 구분한다.
4. 파일을 수정한 후 저장했는지 확인한다.
5. 로컬 미리보기에서 결과를 먼저 확인한다.
6. 기존 CSS나 JavaScript를 무작정 삭제하지 않는다.
7. 설정 파일의 기존 항목을 유지하면서 필요한 부분만 수정한다.

---

# PART 3. Git and GitHub
## 3. 버전 관리와 원격 저장소

### 3-1. Git과 GitHub의 차이

| 항목 | Git | GitHub |
|---|---|---|
| 종류 | 버전 관리 시스템 | 온라인 저장소 플랫폼 |
| 작동 위치 | 주로 로컬 컴퓨터 | 인터넷 서버 |
| 주요 기능 | 변경 기록 및 버전 관리 | 저장소 공유 및 협업 |
| 연결 | 로컬 저장소 관리 | 원격 저장소 관리 |

Git은 파일의 변경 내역을 기록하고, GitHub는 그 저장소를 인터넷에서 관리할 수 있도록 도와준다.

### 3-2. 핵심 용어

| 용어 | 의미 |
|---|---|
| Repository | 프로젝트 파일과 변경 기록이 저장되는 저장소 |
| Local Repository | 내 컴퓨터에 있는 저장소 |
| Remote Repository | GitHub 등에 있는 원격 저장소 |
| Commit | 변경 사항을 기록하는 작업 |
| Push | 로컬 Commit을 원격 저장소로 전송 |
| Pull | 원격 저장소의 변경 사항을 로컬로 가져와 통합 |
| Fetch | 원격 저장소의 변경 정보를 가져오는 작업 |
| Clone | 원격 저장소를 로컬로 복제하는 작업 |
| Branch | 독립적인 작업 흐름 |
| Main | 일반적으로 기본 브랜치로 사용하는 이름 |
| Merge | 브랜치의 변경 사항을 합치는 작업 |
| Rebase | 기존 커밋을 다른 기준 위에 다시 적용하는 작업 |
| Conflict | 서로 충돌하는 변경 사항 |
| Staging Area | Commit할 파일을 임시로 모아 두는 영역 |
| HEAD | 현재 체크아웃한 커밋을 가리키는 참조 |
| Origin | 일반적으로 기본 원격 저장소에 사용하는 이름 |
| Working Directory | 실제 파일을 편집하는 작업 공간 |
| `.git` | Git 저장소의 기록과 설정이 저장되는 내부 폴더 |

### 3-3. Git의 세 가지 주요 공간

Git은 변경 사항을 관리할 때 세 가지 영역을 이해하는 것이 중요하다.

**① Working Directory**

실제로 파일을 수정하는 공간이다.

**② Staging Area**

Commit할 변경 사항을 선택하는 공간이다.

**③ Repository**

Commit한 변경 사항이 기록되는 공간이다.

```text
파일 수정
   ↓
Working Directory
   ↓ git add
Staging Area
   ↓ git commit
Local Repository
   ↓ git push
Remote Repository
```

### 3-4. Git의 기본 명령어

| 명령어 | 설명 |
|---|---|
| `git init` | 새로운 Git 저장소 생성 |
| `git clone` | 원격 저장소 복제 |
| `git status` | 현재 변경 상태 확인 |
| `git add` | 변경 파일을 Staging Area에 추가 |
| `git commit` | 변경 사항 기록 |
| `git push` | 원격 저장소에 업로드 |
| `git pull` | 원격 변경 사항 가져오기 |
| `git fetch` | 원격 변경 정보 가져오기 |
| `git log` | Commit 기록 조회 |
| `git diff` | 변경된 내용 비교 |
| `git branch` | 브랜치 확인 및 관리 |
| `git switch` | 브랜치 전환 |
| `git merge` | 다른 브랜치 병합 |
| `git remote -v` | 원격 저장소 주소 확인 |
| `git restore` | 파일 변경 내용 복원 |
| `git reset` | Git의 기록이나 Staging 상태 조정 |
| `git stash` | 작업 중인 변경 사항 임시 보관 |

---

# PART 4. Local to GitHub Workflow
## 4. 로컬에서 작업한 내용을 GitHub로 보내기

웹사이트를 직접 수정할 때 가장 중요한 작업 흐름이다.

로컬에서 내용을 수정한 뒤 GitHub에 올리고 실제 웹사이트에 반영하기까지의 과정을 설명한다.

### 4-1. 작업 시작 전 원격 저장소 동기화

다른 컴퓨터에서 수정했거나 GitHub 웹사이트에서 직접 파일을 수정했다면 먼저 원격 저장소의 변경 사항을 확인하는 것이 좋다.

```powershell
git status
```

현재 작업 상태를 확인한 다음 다음 명령어를 실행한다.

```powershell
git pull --rebase origin main
```

이 명령어는 원격 저장소의 변경 사항을 먼저 가져오고, 로컬의 아직 원격에 반영되지 않은 커밋이 있다면 그 위에 다시 적용한다.

**주의:** 로컬에 커밋하지 않은 변경 사항이 있다면 먼저 내용을 확인하고 보관하거나 Commit하는 것이 안전하다.

### 4-2. 로컬에서 문서 수정

프로젝트 폴더의 원본 파일을 수정한다.

예시:

```text
docs/index.md
docs/reference/glossary.md
docs/stylesheets/extra-v3.css
mkdocs.yml
```

파일을 수정한 뒤 반드시 저장한다.

### 4-3. 로컬 미리보기

```powershell
mkdocs serve
```

브라우저에서 다음 주소를 연다.

```text
http://127.0.0.1:8000/
```

다음 항목을 확인한다.

- 페이지 내용이 정상적으로 표시되는가?
- 메뉴가 제대로 구성되어 있는가?
- CSS 디자인이 유지되는가?
- 이미지와 아이콘이 표시되는가?
- 링크가 정상적으로 작동하는가?

### 4-4. 빌드 검사

로컬 미리보기에서 확인한 후 빌드 검사를 진행한다.

```powershell
mkdocs build --strict
```

`--strict`는 경고도 빌드 실패로 처리하기 때문에 문서나 설정 문제를 발견하는 데 유용하다.

**결과에 따른 판단**

| 결과 | 의미 |
|---|---|
| Build completed successfully | 빌드 성공 |
| WARNING | 경고 발생 |
| ERROR | 오류 발생 |
| Aborted | 빌드 중단 |

빌드가 실패했다면 오류를 먼저 해결한 다음 GitHub에 올리는 것이 좋다.

### 4-5. 변경 파일 확인

```powershell
git status
```

어떤 파일이 변경되었는지 확인한다.

변경된 실제 내용을 확인하려면 다음 명령어를 사용한다.

```powershell
git diff
```

Commit 대상으로 올린 파일의 변경 사항을 확인하려면 다음 명령어를 사용한다.

```powershell
git diff --cached
```

### 4-6. Staging Area에 파일 추가

특정 파일만 추가할 경우:

```powershell
git add mkdocs.yml
```

특정 폴더를 추가할 경우:

```powershell
git add docs/
```

모든 변경 사항을 추가할 경우:

```powershell
git add .
```

**주의:** `git add .`는 현재 폴더 이하의 변경 파일을 한꺼번에 추가할 수 있으므로 불필요한 파일이 포함되지 않았는지 확인해야 한다.

### 4-7. Commit 실행

```powershell
git commit -m "Update website contents"
```

Commit은 변경 사항을 로컬 Git 저장소에 기록하는 단계이다.

권장 Commit 메시지 예시:

| 메시지 | 의미 |
|---|---|
| `Add new documentation` | 새 문서 추가 |
| `Update homepage` | 메인 페이지 수정 |
| `Fix navigation` | 메뉴 오류 수정 |
| `Fix CSS styling` | CSS 디자인 수정 |
| `Update favicon` | 파비콘 수정 |
| `Fix image paths` | 이미지 경로 수정 |
| `Update configuration` | 설정 파일 수정 |
| `Fix deployment error` | 배포 오류 수정 |

### 4-8. GitHub로 Push

```powershell
git push origin main
```

이 명령어를 실행하면 로컬에 Commit한 변경 사항이 GitHub의 `main` 브랜치로 전송된다.

단, Push가 성공했다고 실제 웹사이트까지 배포되었다고 확정할 수는 없다.

### 4-9. GitHub Actions 확인

GitHub 저장소에서 다음 메뉴로 이동한다.

```text
Repository
  → Actions
  → Deploy MkDocs to GitHub Pages
```

작업 상태를 확인한다.

| 상태 | 의미 |
|---|---|
| Success | 배포 작업 성공 |
| In progress | 작업 진행 중 |
| Failure | 작업 실패 |
| Cancelled | 작업 취소 |

실패했다면 해당 작업을 열어 로그에서 실제 오류 메시지를 찾아야 한다.

### 4-10. 최종 웹사이트 확인

배포 작업이 성공했다면 실제 웹사이트를 확인한다.

```text
https://gimdunggwon-eng.github.io/
```

배포 직후 변경 사항이 보이지 않는다면 강력 새로고침을 시도한다.

```text
Ctrl + Shift + R
```

단, 새로고침은 캐시 문제를 확인하는 방법이지 배포 실패 자체를 해결하는 방법은 아니다.

### 4-11. 전체 작업 순서 요약

```powershell
# 1. 프로젝트 폴더 이동
Set-Location "C:\Users\user\Desktop\파이썬\web"

# 2. 현재 상태 확인
git status

# 3. 원격 저장소 동기화
git pull --rebase origin main

# 4. 로컬 미리보기
mkdocs serve

# 5. 서버를 종료한 후 빌드 검사
mkdocs build --strict

# 6. 변경 내용 확인
git diff

# 7. 파일 추가
git add .

# 8. 변경 사항 기록
git commit -m "Update website"

# 9. GitHub 업로드
git push origin main
```

위 명령어는 정상적인 작업 흐름의 예시이다. 중간 단계에서 오류가 발생한다면 이후 명령어를 무작정 실행하지 말고 먼저 오류를 해결해야 한다.

---

# PART 5. MkDocs
## 5. MkDocs 사용법 및 설정

### 5-1. MkDocs란?

MkDocs는 Markdown 문서를 이용하여 정적 웹사이트를 제작할 수 있는 Python 기반 문서 사이트 생성 도구이다.

Markdown으로 작성한 문서를 HTML 페이지로 변환하며, 테마와 플러그인 등을 이용하여 디자인과 기능을 확장할 수 있다.

### 5-2. 주요 명령어

| 명령어 | 기능 |
|---|---|
| `mkdocs new .` | 현재 폴더에 새 MkDocs 프로젝트 생성 |
| `mkdocs serve` | 로컬 미리보기 실행 |
| `mkdocs build` | 웹사이트 빌드 |
| `mkdocs build --strict` | 엄격한 빌드 검사 |
| `mkdocs --version` | 설치된 MkDocs 버전 확인 |
| `pip show mkdocs` | MkDocs 패키지 정보 확인 |
| `pip install mkdocs-material` | Material 테마 설치 |
| `pip list` | 설치된 Python 패키지 확인 |

### 5-3. mkdocs.yml

`mkdocs.yml`은 웹사이트의 전체적인 설정을 담당하는 파일이다.

대표적으로 다음 항목을 관리한다.

| 설정 | 기능 |
|---|---|
| `site_name` | 웹사이트 이름 |
| `site_url` | 웹사이트 주소 |
| `site_description` | 웹사이트 설명 |
| `theme` | 테마 설정 |
| `nav` | 메뉴 구성 |
| `extra_css` | 추가 CSS 연결 |
| `extra_javascript` | 추가 JavaScript 연결 |
| `markdown_extensions` | Markdown 확장 기능 |
| `plugins` | 플러그인 설정 |
| `extra` | 추가 설정 |

예시:

```yaml
site_name: HISTORY ACADEMY
site_url: https://example.github.io/

theme:
  name: material
  language: ko

extra_css:
  - stylesheets/extra.css
```

기존 웹사이트의 이름, 테마, 색상, 메뉴 설정은 임의로 변경하지 않는 것이 좋다.

### 5-4. YAML 문법

YAML은 설정 데이터를 사람이 읽기 쉽게 작성하기 위한 형식이다.

가장 중요한 특징은 들여쓰기이다.

**잘못된 예시**

```yaml
theme:
name: material
```

**올바른 예시**

```yaml
theme:
  name: material
```

YAML 작성 시 주의할 점:

- 탭보다 공백을 사용한다.
- 일반적으로 두 칸 들여쓰기를 사용한다.
- 같은 계층의 항목은 동일한 들여쓰기를 사용한다.
- 문자열에 특수문자가 포함된다면 따옴표를 고려한다.
- 콜론 뒤에는 공백을 넣는다.
- 기존 설정을 삭제하기 전에 해당 설정의 역할을 확인한다.

### 5-5. Navigation 설정

Navigation은 웹사이트의 페이지 이동 메뉴를 구성한다.

예시:

```yaml
nav:
  - Home: index.md
  - Web Development:
      - HTML: html.md
      - CSS: css.md
  - Reference:
      - Glossary: reference/glossary.md
      - Troubleshooting: reference/troubleshooting.md
```

문서 경로는 일반적으로 `docs/` 폴더를 기준으로 작성한다.

예를 들어 `docs/reference/glossary.md` 파일은 다음과 같이 등록한다.

```yaml
- Glossary: reference/glossary.md
```

**주의:** 파일이 존재하더라도 `nav`에 등록되지 않으면 원하는 메뉴에 표시되지 않을 수 있다.

### 5-6. Theme과 Custom Theme

Theme은 웹사이트의 디자인과 화면 구성을 담당한다.

Material for MkDocs는 MkDocs에서 많이 사용하는 테마 중 하나이다.

주요 요소:

- Header
- Navigation
- Sidebar
- Search
- Content Area
- Footer
- Color Palette
- Typography

`custom_dir`는 테마를 확장하거나 사용자 정의 템플릿을 추가할 때 사용하는 설정이다.

```yaml
theme:
  name: material
  custom_dir: overrides
```

이 설정을 사용하는 경우 지정한 폴더가 실제로 존재해야 한다.

폴더가 없으면 빌드 과정에서 Configuration Error가 발생할 수 있다.

### 5-7. Build와 Deploy의 차이

| 항목 | Build | Deploy |
|---|---|---|
| 의미 | 소스 문서를 웹사이트 파일로 변환 | 빌드 결과물을 웹에 공개 |
| 실행 예시 | `mkdocs build` | GitHub Pages 배포 |
| 주요 결과 | HTML, CSS, JS 등의 파일 생성 | 인터넷에서 접근 가능 |
| 위치 | 로컬의 `site/` 폴더 | 웹 호스팅 환경 |

Build에 성공했다고 Deploy까지 성공한 것은 아니다.

---

# PART 6. Markdown
## 6. Markdown 작성법

Markdown은 간단한 기호로 문서를 작성할 수 있는 문법이다.

### 6-1. 제목

```markdown
# 대제목
## 중제목
### 소제목
#### 세부 제목
```

`#`의 개수가 많아질수록 제목 단계가 낮아진다.

### 6-2. 글자 강조

```markdown
**굵은 글씨**

*기울임 글씨*

~~취소선~~
```

### 6-3. 목록 작성

```markdown
- 항목 1
- 항목 2
- 항목 3
```

번호가 있는 목록:

```markdown
1. 첫 번째 항목
2. 두 번째 항목
3. 세 번째 항목
```

### 6-4. 링크 작성

```markdown
[GitHub 공식 사이트](https://github.com/)
```

### 6-5. 이미지 삽입

```markdown
![이미지 설명](assets/images/example.png)
```

이미지 파일 경로가 정확해야 정상적으로 표시된다.

### 6-6. 코드 블록

일반 코드:

```markdown
```python
print("Hello World")
```
```

특정 언어를 지정하면 문법에 따른 색상 표시가 적용될 수 있다.

### 6-7. 표 작성

```markdown
| 이름 | 설명 |
|---|---|
| HTML | 웹 구조 |
| CSS | 웹 디자인 |
```

### 6-8. 인용문

```markdown
> 중요한 내용을 인용할 때 사용한다.
```

### 6-9. 수평선

```markdown
---
```

문서의 내용을 구분할 때 사용한다.

### 6-10. Admonition

Material for MkDocs에서 제공하는 문서 강조 블록이다. 사용할 수 있는 확장 기능이 활성화되어 있어야 한다.

```markdown
!!! note "참고"
    참고할 내용을 작성한다.

!!! warning "주의"
    주의해야 하는 내용을 작성한다.

!!! tip "팁"
    유용한 정보를 작성한다.

!!! danger "위험"
    중요한 위험이나 경고 내용을 작성한다.
```

---

# PART 7. HTML, CSS and JavaScript
## 7. 웹페이지 디자인과 기능

### 7-1. HTML 주요 요소

| 태그 | 기능 |
|---|---|
| `<html>` | HTML 문서의 최상위 요소 |
| `<head>` | 문서의 설정 및 메타데이터 |
| `<body>` | 화면에 표시할 콘텐츠 |
| `<title>` | 브라우저 탭에 표시되는 문서 제목 |
| `<header>` | 페이지의 머리 영역 |
| `<nav>` | 내비게이션 영역 |
| `<main>` | 주요 콘텐츠 영역 |
| `<section>` | 콘텐츠 구역 |
| `<article>` | 독립적인 콘텐츠 |
| `<footer>` | 페이지 하단 영역 |
| `<h1>`~`<h6>` | 제목 |
| `<p>` | 문단 |
| `<a>` | 링크 |
| `<img>` | 이미지 |
| `<div>` | 콘텐츠를 묶는 블록 요소 |
| `<span>` | 문장 일부를 묶는 인라인 요소 |
| `<ul>` | 순서 없는 목록 |
| `<ol>` | 순서 있는 목록 |
| `<li>` | 목록 항목 |
| `<table>` | 표 |
| `<button>` | 버튼 |
| `<input>` | 입력 요소 |

### 7-2. CSS 주요 개념

| 용어 | 설명 |
|---|---|
| Selector | 스타일을 적용할 HTML 요소를 선택 |
| Property | 변경할 디자인 속성 |
| Value | 속성에 지정하는 값 |
| Class | 여러 요소에 공통으로 적용할 수 있는 식별자 |
| ID | 문서 내 특정 요소를 구분하기 위한 식별자 |
| Margin | 요소 바깥쪽 여백 |
| Padding | 요소 내부 여백 |
| Border | 요소의 테두리 |
| Background | 배경 설정 |
| Font | 글꼴 |
| Flexbox | 유연한 1차원 레이아웃 구성 방식 |
| Grid | 행과 열을 이용한 2차원 레이아웃 |
| Media Query | 화면 크기 등에 따라 다른 스타일을 적용 |
| Pseudo-class | 특정 상태의 요소를 선택하는 방식 |
| Specificity | 여러 CSS 규칙의 우선순위를 판단하는 기준 |
| Inheritance | 부모 요소의 스타일이 자식 요소에 전달되는 현상 |

### 7-3. CSS 선택자

```css
/* 태그 선택자 */
p {
  color: black;
}

/* 클래스 선택자 */
.card {
  padding: 20px;
}

/* ID 선택자 */
#main-title {
  font-size: 32px;
}

/* 가상 클래스 */
a:hover {
  text-decoration: underline;
}
```

### 7-4. CSS 레이아웃

Flexbox 예시:

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}
```

Grid 예시:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```

### 7-5. CSS 우선순위

동일한 요소에 여러 스타일이 적용되면 CSS 우선순위에 따라 최종 디자인이 결정된다.

일반적인 우선순위는 다음과 같다.

1. `!important`가 적용된 선언
2. ID 선택자
3. 클래스, 속성, 가상 클래스 선택자
4. 태그 및 가상 요소 선택자

단, `!important`는 캐스케이드 규칙과 출처에 따라 예외가 있으며, 무분별하게 사용하면 나중에 유지보수가 어려워진다.

### 7-6. JavaScript 주요 개념

| 용어 | 설명 |
|---|---|
| Variable | 데이터를 저장하는 변수 |
| Function | 특정 작업을 수행하는 코드 묶음 |
| Event | 클릭, 입력 등 발생하는 사건 |
| Event Listener | 특정 이벤트를 감지하는 기능 |
| Array | 여러 데이터를 순서대로 저장하는 자료형 |
| Object | 이름과 값으로 구성된 데이터 |
| Null | 의도적으로 값이 없음을 나타내는 값 |
| Undefined | 값이 할당되지 않은 상태 |
| Promise | 비동기 작업의 완료 또는 실패를 나타내는 객체 |
| Async/Await | 비동기 작업을 처리하는 문법 |
| API | 프로그램끼리 기능이나 데이터를 주고받는 인터페이스 |
| DOM Manipulation | JavaScript를 이용하여 HTML 요소를 변경하는 작업 |

### 7-7. 자주 사용하는 웹 개발 도구

| 도구 | 기능 |
|---|---|
| Browser DevTools | 브라우저에서 HTML, CSS, JavaScript 확인 |
| Elements | HTML 구조와 CSS 확인 |
| Console | JavaScript 오류와 로그 확인 |
| Network | 파일과 요청의 로딩 상태 확인 |
| Sources | 코드 및 디버깅 확인 |
| Lighthouse | 웹페이지 성능과 품질 검사 |
| Responsive Mode | 다양한 화면 크기에서 테스트 |

---

# PART 8. Image, Path and Assets
## 8. 이미지와 리소스 관리

### 8-1. 이미지 경로 오류

이미지가 보이지 않는다면 다음을 확인한다.

- 파일이 실제로 존재하는가?
- 경로가 올바른가?
- 확장자가 정확한가?
- 파일명의 대소문자가 같은가?
- GitHub 저장소에 파일이 업로드되었는가?
- 파일을 요청했을 때 서버에서 404가 발생하는가?

### 8-2. 이미지 경로 예시

프로젝트 구조:

```text
docs/
├── index.md
└── assets/
    └── images/
        └── logo.png
```

Markdown:

```markdown
![Logo](assets/images/logo.png)
```

### 8-3. Favicon

Favicon은 브라우저 탭이나 북마크에서 웹사이트를 식별하는 아이콘이다.

설정 예시:

```yaml
theme:
  name: material
  favicon: assets/images/favicon.png
```

이미지 파일은 일반적으로 다음 위치에 저장한다.

```text
docs/assets/images/favicon.png
```

파비콘이 표시되지 않는다면 파일 경로, 빌드 결과, 브라우저 캐시를 확인한다.

### 8-4. 이미지 최적화

웹사이트에 이미지가 너무 크거나 무거우면 로딩 속도가 느려질 수 있다.

| 요소 | 설명 |
|---|---|
| Resolution | 이미지의 해상도 |
| File Size | 이미지 파일의 크기 |
| Compression | 이미지 용량을 줄이는 작업 |
| PNG | 투명 배경 등에 적합한 이미지 형식 |
| JPEG | 사진에 적합한 이미지 형식 |
| SVG | 확대해도 선명한 벡터 형식 |
| WebP | 웹 환경에서 효율적인 이미지 형식 |
| Alt Text | 이미지가 표시되지 않을 때 등을 고려한 대체 설명 |

---

# PART 9. GitHub Pages and Deployment
## 9. 웹사이트 배포와 GitHub Actions

### 9-1. GitHub Pages란?

GitHub Pages는 GitHub 저장소의 파일을 이용해 정적 웹사이트를 공개할 수 있는 서비스이다.

MkDocs를 사용하면 Markdown 문서를 HTML 파일로 변환하고, 이를 GitHub Pages에 배포할 수 있다.

### 9-2. CI/CD

| 용어 | 설명 |
|---|---|
| CI | 지속적 통합. 코드 변경 사항을 자동으로 검사하고 통합 |
| CD | 지속적 전달 또는 배포. 빌드 결과물을 배포하는 과정 |
| Workflow | GitHub Actions에서 실행하는 자동화 작업 |
| Job | Workflow를 구성하는 작업 단위 |
| Step | Job 안에서 실행하는 각각의 단계 |
| Runner | Workflow를 실행하는 가상 또는 자체 호스팅 환경 |
| Artifact | 작업 결과로 생성되거나 전달되는 파일 |
| YAML Workflow | 자동화 작업의 실행 조건과 명령어를 정의한 파일 |
| Trigger | Workflow를 실행시키는 조건 |

### 9-3. GitHub Actions의 기본 구조

```text
GitHub Push
    ↓
Workflow 실행
    ↓
Repository Checkout
    ↓
Python 환경 준비
    ↓
MkDocs 설치
    ↓
MkDocs Build
    ↓
Artifact 생성
    ↓
GitHub Pages Deploy
    ↓
웹사이트 공개
```

### 9-4. GitHub Actions에서 자주 확인하는 항목

| 항목 | 확인 내용 |
|---|---|
| Checkout | 저장소 코드 가져오기 성공 여부 |
| Setup Python | Python 환경 준비 여부 |
| Install | 필요한 패키지 설치 여부 |
| Build | MkDocs 빌드 성공 여부 |
| Upload Artifact | 빌드 파일 업로드 여부 |
| Deploy | GitHub Pages 배포 여부 |
| Permissions | 작업에 필요한 권한이 있는지 여부 |
| Workflow Trigger | 실행 조건이 올바르게 설정되었는지 여부 |

### 9-5. 배포 실패 시 확인 순서

1. GitHub 저장소의 Actions를 연다.
2. 실패한 Workflow를 선택한다.
3. 실패 표시가 있는 Job을 선택한다.
4. 실패한 Step을 확인한다.
5. 가장 먼저 발생한 실제 오류를 찾는다.
6. 해당 오류와 관련된 로컬 파일을 확인한다.
7. 수정 후 로컬에서 다시 빌드한다.
8. 정상이라면 GitHub에 Push하고 다시 확인한다.

**주의:** 마지막에 표시된 오류가 항상 최초 원인은 아니다. 로그에서 가장 먼저 발생한 실제 오류를 확인해야 한다.

---

# PART 10. Troubleshooting
## 10. 자주 발생하는 오류와 해결 방법

### 10-1. MkDocs Configuration Error

**증상**

```text
Configuration Error
```

**주요 원인**

- YAML 들여쓰기 오류
- 잘못 작성된 설정 이름
- 존재하지 않는 폴더 경로
- 테마 설정 문제
- 설치되지 않은 플러그인 사용

**해결 방법**

```powershell
Get-Content .\mkdocs.yml
```

설정 파일을 확인한 다음 경로가 실제로 존재하는지 검사한다.

```powershell
Test-Path .\overrides
```

설정에서 `custom_dir: overrides`를 사용한다면 실제로 해당 폴더가 존재해야 한다.

### 10-2. MkDocs Navigation Warning

**증상**

```text
The following pages exist in the docs directory
but are not included in the navigation
```

**원인**

문서가 `docs/` 안에 있지만 `mkdocs.yml`의 메뉴에 등록되지 않았다.

**해결 방법**

```yaml
nav:
  - Home: index.md
  - Reference:
      - Glossary: reference/glossary.md
```

실제 파일 경로와 메뉴 경로가 일치하는지 확인한다.

### 10-3. CSS가 적용되지 않는 현상

**주요 원인**

- `extra_css` 경로 오류
- CSS 파일이 존재하지 않음
- 잘못된 CSS 선택자
- CSS 우선순위 문제
- 브라우저 캐시
- 잘못된 빌드 결과물

**확인 명령어**

```powershell
Test-Path .\docs\stylesheets\extra-v3.css
```

`mkdocs.yml`의 설정도 확인한다.

```yaml
extra_css:
  - stylesheets/extra-v3.css
```

### 10-4. Favicon이 사라지는 현상

**주요 원인**

- 설정에서 favicon 항목이 삭제됨
- 이미지가 이동되거나 삭제됨
- 경로가 잘못됨
- 파일이 배포 결과물에 포함되지 않음
- 브라우저 캐시

**확인 명령어**

```powershell
Test-Path .\docs\assets\images\favicon.png
```

빌드 후 다음 경로도 확인한다.

```powershell
Test-Path .\site\assets\images\favicon.png
```

### 10-5. Git Push Rejected

**증상**

```text
! [rejected] main -> main (fetch first)
```

**원인**

원격 저장소에 로컬 저장소에 없는 변경 사항이 존재한다.

**해결 방법**

먼저 작업 상태를 확인한다.

```powershell
git status
```

로컬 변경 사항을 안전하게 정리한 뒤 다음을 실행한다.

```powershell
git pull --rebase origin main
git push origin main
```

충돌이 발생하면 먼저 충돌을 해결해야 한다.

### 10-6. Merge Conflict

**증상**

```text
CONFLICT (content): Merge conflict in filename
```

**원인**

같은 파일의 같은 부분이 서로 다르게 변경되어 Git이 자동으로 통합하지 못하는 상황이다.

**해결 방법**

현재 상태를 확인한다.

```powershell
git status
```

충돌이 발생한 파일을 연다.

파일에는 다음과 같은 표시가 나타날 수 있다.

```text
<<<<<<< HEAD
현재 적용된 내용
=======
다른 변경 내용
>>>>>>> commit
```

원하는 최종 내용을 직접 정리하고 충돌 표시를 모두 제거한다.

그다음:

```powershell
git add .
git rebase --continue
```

일반적인 Merge 과정에서 충돌이 발생했다면 해당 과정에 맞게 `git merge --continue`를 사용한다.

작업을 시작하기 전 상태로 되돌려야 한다면 진행 중인 작업 종류에 따라 `git rebase --abort` 또는 `git merge --abort`를 사용할 수 있다.

### 10-7. 404 Page Not Found

**원인**

- 잘못된 URL
- 잘못된 파일 경로
- `index.html`이 생성되지 않음
- 배포 실패
- GitHub Pages 경로 설정 문제

**해결 방법**

```powershell
mkdocs build --strict
```

빌드 후:

```powershell
Test-Path .\site\index.html
```

GitHub Actions의 배포 상태도 확인한다.

### 10-8. 로컬에서는 되지만 인터넷에서는 안 되는 경우

**주요 원인**

- 대소문자 차이
- 상대 경로 오류
- 파일 업로드 누락
- 배포 실패
- 캐시 문제
- 운영 환경과 로컬 환경의 차이

Windows에서는 파일명의 대소문자 차이를 쉽게 발견하지 못할 수 있지만, Linux 기반 배포 환경에서는 서로 다른 파일로 처리될 수 있다.

따라서 다음 두 경로는 구분될 수 있다.

```text
Images/Logo.png
images/logo.png
```

파일을 참조할 때 실제 이름과 정확히 일치시켜야 한다.

### 10-9. Python 또는 MkDocs 명령어를 찾을 수 없는 경우

**증상**

```text
'mkdocs' is not recognized as an internal or external command
```

**원인**

- MkDocs가 설치되지 않음
- Python 환경이 잘못 선택됨
- 가상환경이 활성화되지 않음
- PATH 설정 문제

**해결 방법**

```powershell
python --version
python -m pip show mkdocs
```

설치 여부를 확인한다.

필요하다면:

```powershell
python -m pip install mkdocs-material
```

특정 Python 환경을 사용하고 있다면 해당 환경에서 설치 및 실행해야 한다.

### 10-10. Port Already in Use

**증상**

```text
Address already in use
```

**원인**

이미 다른 프로그램이 같은 포트를 사용하고 있다.

**해결 방법**

기존에 실행한 `mkdocs serve`가 있는지 확인하고 해당 터미널에서 `Ctrl + C`로 종료한다.

다른 포트를 이용하려면:

```powershell
mkdocs serve --dev-addr 127.0.0.1:8001
```

### 10-11. 이미지가 정상적으로 표시되지 않는 경우

**확인 사항**

1. 파일이 실제로 존재하는가?
2. Markdown의 경로가 정확한가?
3. 확장자가 일치하는가?
4. Git에 파일이 추가되었는가?
5. 배포 결과물에 파일이 포함되었는가?

Network 탭에서 이미지 요청의 응답 상태도 확인한다.

### 10-12. 브라우저에 이전 디자인이 계속 표시되는 경우

**원인**

브라우저가 이전 CSS, JavaScript 또는 이미지를 캐시에 저장했을 수 있다.

**해결 방법**

```text
Ctrl + Shift + R
```

그래도 해결되지 않는다면 개발자 도구의 Network 탭에서 캐시 비활성화 옵션을 사용하여 확인한다.

### 10-13. Git에서 파일이 계속 추적되는 경우

`.gitignore`에 폴더를 추가해도 이미 Git이 추적하고 있는 파일은 자동으로 추적 해제되지 않는다.

예를 들어 `site/`를 더 이상 추적하지 않으려면:

```powershell
git rm -r --cached site
```

그다음:

```powershell
git add .gitignore
git commit -m "Stop tracking build output"
```

이 작업은 Git의 추적 대상에서 제외하는 것이며, 로컬의 `site/` 파일 자체를 지우는 작업은 아니다.

### 10-14. YAML 파일의 인코딩 문제

파일 인코딩이 맞지 않으면 한글이 깨져 보이거나 프로그램이 파일을 제대로 읽지 못할 수 있다.

확인할 사항:

- 파일이 UTF-8로 저장되어 있는가?
- 저장 프로그램에서 다른 인코딩으로 변경하지 않았는가?
- 불필요한 특수문자가 포함되지 않았는가?
- 복사와 붙여넣기 과정에서 문자가 깨지지 않았는가?

VS Code에서 파일을 열고 하단의 인코딩 표시를 확인할 수 있다.

### 10-15. Git에서 잘못된 파일을 Commit한 경우

이미 Commit한 변경 사항을 되돌릴 때는 상황을 먼저 구분해야 한다.

- 아직 Push하지 않은 경우
- 이미 Push한 경우
- 다른 사람과 공유한 Commit인 경우
- 단순히 파일 내용만 수정하면 되는 경우

이미 공유한 기록을 강제로 변경하기보다는 새로운 수정 Commit을 만들어 되돌리는 방법이 더 안전한 경우가 많다.

`git reset --hard`는 현재 작업 내용을 삭제할 수 있으므로 정확한 상황을 확인하지 않고 사용하지 않는다.

---

# PART 11. Common Mistakes
## 11. 개발 과정에서 자주 하는 실수

### 11-1. 로컬에서 수정했는데 웹사이트가 바뀌지 않는 경우

로컬 파일 변경은 자동으로 GitHub에 반영되지 않는다.

수정 → 빌드 확인 → Commit → Push → 배포 확인 과정이 필요하다.

### 11-2. Commit만 하고 Push하지 않는 경우

Commit과 Push는 서로 다른 작업이다.

Commit은 로컬에 기록하며, Push는 원격 저장소로 전송한다.

### 11-3. 원본 파일이 아닌 결과물 수정

MkDocs에서는 `docs/`의 문서를 수정하는 것이 일반적이다.

`site/`는 빌드 결과물이므로 직접 수정하면 다음 빌드 때 변경 내용이 사라질 수 있다.

### 11-4. 기존 설정을 모두 교체하는 경우

`mkdocs.yml`에는 웹사이트 이름, 테마, 색상, 메뉴, CSS, 플러그인 등 다양한 정보가 들어간다.

새 설정을 적용할 때 기존 내용을 무조건 통째로 교체하면 필요한 기능이 사라질 수 있다.

변경할 항목만 수정하고 나머지는 유지하는 것이 좋다.

### 11-5. CSS 코드를 무작정 추가하는 경우

CSS 코드를 계속 추가하면 중복 규칙과 우선순위 충돌이 발생할 수 있다.

수정할 때는 기존 규칙을 확인하고 중복된 선택자를 정리하는 것이 좋다.

### 11-6. 파일 이름을 임의로 변경하는 경우

코드에서 참조하는 파일의 이름까지 함께 변경하지 않으면 이미지, CSS, JavaScript 등의 연결이 끊어질 수 있다.

### 11-7. 대소문자를 확인하지 않는 경우

로컬 Windows 환경에서 정상적으로 작동해도 GitHub Pages에서는 파일명을 구분하는 방식 때문에 문제가 발생할 수 있다.

### 11-8. 오류 메시지를 끝까지 확인하지 않는 경우

오류 로그의 마지막 부분만 보고 원인을 추측하면 잘못된 부분을 수정할 수 있다.

가장 먼저 발생한 오류부터 확인해야 한다.

### 11-9. 여러 파일을 한 번에 수정하는 경우

여러 종류의 파일을 동시에 수정하면 어떤 수정 때문에 문제가 발생했는지 파악하기 어려워진다.

큰 수정은 작업 단위별로 나누어 진행하는 것이 좋다.

### 11-10. 백업 없이 기존 파일을 교체하는 경우

중요한 설정이나 디자인 파일을 수정하기 전에 백업 또는 Git Commit 기록을 확보하는 것이 좋다.

---

# PART 12. Git File States
## 12. Git 파일 상태 이해하기

Git은 파일의 변경 상태를 여러 단계로 구분한다.

| 상태 | 의미 |
|---|---|
| Untracked | Git이 아직 추적하지 않는 새 파일 |
| Modified | 기존 파일이 변경된 상태 |
| Staged | Commit 대상으로 추가한 상태 |
| Committed | Commit으로 기록된 상태 |
| Clean | 기록되지 않은 변경 사항이 없는 상태 |
| Deleted | 파일이 삭제된 상태 |
| Renamed | 파일 이름이 변경된 상태 |

### 12-1. Git Status 읽는 방법

```text
Changes not staged for commit
```

파일은 수정되었지만 Staging Area에 추가되지 않았다는 의미이다.

```text
Changes to be committed
```

Commit할 준비가 된 파일이 있다는 의미이다.

```text
Untracked files
```

Git이 아직 추적하지 않는 파일이 있다는 의미이다.

```text
nothing to commit, working tree clean
```

기록할 변경 사항이 없는 깨끗한 상태라는 의미이다.

### 12-2. 파일의 변경 내용 확인

```powershell
git diff
```

Staging하지 않은 변경 사항을 확인한다.

```powershell
git diff --cached
```

Staging된 변경 사항을 확인한다.

```powershell
git log --oneline
```

최근 Commit 기록을 간단하게 확인한다.

```powershell
git remote -v
```

연결된 원격 저장소의 주소를 확인한다.

```powershell
git branch --show-current
```

현재 브랜치 이름을 확인한다.

---

# PART 13. Practical Commands
## 13. 자주 사용하는 명령어 모음

### 13-1. PowerShell

```powershell
# 현재 위치
Get-Location

# 파일 목록
Get-ChildItem

# 프로젝트 폴더 이동
Set-Location "C:\Users\user\Desktop\파이썬\web"

# 파일 존재 확인
Test-Path .\mkdocs.yml

# 파일 내용 확인
Get-Content .\mkdocs.yml

# 파일 정보 확인
Get-Item .\mkdocs.yml

# 특정 내용 검색
Select-String -Path .\mkdocs.yml -Pattern "theme"

# 파일의 인코딩 및 바이트 확인
Format-Hex .\mkdocs.yml
```

### 13-2. MkDocs

```powershell
# 로컬 서버 실행
mkdocs serve

# 웹사이트 빌드
mkdocs build

# 엄격한 빌드 검사
mkdocs build --strict

# 프로그램 버전 확인
mkdocs --version
```

### 13-3. Git

```powershell
# 작업 상태
git status

# 변경 사항 비교
git diff

# 변경 파일 추가
git add .

# Commit
git commit -m "Update website"

# 원격 저장소에 업로드
git push origin main

# 원격 저장소 변경 내용 가져오기
git pull --rebase origin main

# Commit 기록 확인
git log --oneline

# 원격 저장소 주소 확인
git remote -v

# 현재 브랜치 확인
git branch --show-current
```

---

# PART 14. Asking for Technical Help
## 14. 코드와 오류 내용을 전달하는 방법

웹사이트의 문제를 해결하려면 단순히 오류가 발생했다고 설명하는 것보다 실제 파일과 오류 메시지를 함께 확인하는 것이 중요하다.

ChatGPT나 다른 개발 도구에 도움을 요청할 때도 마찬가지이다.

### 14-1. 파일 내용을 전달하는 방법

특정 파일의 내용을 전달할 때는 파일 전체를 복사하는 것이 가장 좋다.

예를 들어 `mkdocs.yml`을 전달하려면:

1. 파일을 연다.
2. 전체 내용을 복사한다.
3. 코드 블록 안에 붙여 넣는다.
4. 어떤 부분을 수정하려는지 설명한다.

파일 일부만 전달하면 연결된 다른 설정을 확인하기 어려울 수 있다.

### 14-2. 오류 로그 전달하기

오류가 발생했다면 다음 내용을 함께 전달하는 것이 좋다.

- 실행한 명령어
- 오류가 발생한 프로그램
- 오류 메시지 전체
- 오류 발생 직전 수행한 작업
- 현재 수정한 파일
- 정상 작동할 때와 달라진 점

### 14-3. 화면 캡처 전달

화면 캡처는 실제 화면 배치나 디자인 오류를 설명할 때 유용하다.

다음 상황에서 특히 도움이 된다.

- CSS가 깨지는 현상
- 메뉴 배치 오류
- 버튼이 작동하지 않는 현상
- 브라우저 콘솔 오류
- GitHub Actions 화면
- PowerShell 오류

단, 코드를 확인해야 하는 문제라면 화면 캡처만 보내기보다 코드와 로그도 함께 제공하는 것이 좋다.

### 14-4. 영상으로 오류 전달하기

버튼을 클릭했을 때 발생하는 문제처럼 시간 순서가 중요한 오류는 화면 녹화가 유용하다.

영상에는 다음 장면이 포함되면 좋다.

1. 문제가 발생하는 페이지
2. 오류 발생 전의 상태
3. 문제를 발생시키는 조작
4. 오류 발생 후의 화면

### 14-5. 개발 작업 요청 템플릿

문제를 정확하게 전달할 때 다음 양식을 활용할 수 있다.

```text
[프로젝트]
HISTORY ACADEMY

[작업 환경]
Windows 11
PowerShell
MkDocs Material
GitHub Pages

[작업 목표]
수정하고 싶은 내용을 작성

[현재 문제]
현재 발생하는 문제를 구체적으로 작성

[실행한 작업]
문제가 발생하기 전에 한 작업 작성

[오류 메시지]
오류 메시지 전체 붙여넣기

[관련 파일]
수정한 파일과 전체 코드 첨부

[유지해야 할 사항]
기존 디자인, 메뉴, 로고, 기능 등

[원하는 결과]
최종적으로 작동해야 하는 상태
```

### 14-6. 코드 수정 요청 시 중요한 원칙

- 기존 코드를 먼저 분석한다.
- 수정 범위를 명확히 정한다.
- 요청하지 않은 디자인 변경을 피한다.
- 기존 기능과 연결된 코드를 임의로 삭제하지 않는다.
- 변경 전후의 차이를 확인한다.
- 수정 후 로컬에서 테스트한다.
- 오류가 발생하면 원인을 확인한 뒤 다시 수정한다.

### 14-7. 보안 정보 전달 주의사항

다음 정보는 공개된 채팅이나 코드에 그대로 올리지 않는 것이 좋다.

- GitHub Personal Access Token
- API Key
- 비밀번호
- 인증 쿠키
- 개인 액세스 정보
- SSH 개인 키
- 비공개 저장소의 민감한 정보

로그나 설정 파일을 공유할 때는 민감한 값을 가리고 전달한다.

---

# PART 15. Maintenance and Backup
## 15. 웹사이트 유지보수 및 백업

웹사이트를 제작하는 것만큼 중요한 것이 지속적인 유지보수이다.

### 15-1. 백업의 종류

| 종류 | 설명 |
|---|---|
| File Backup | 파일 자체를 복사하여 별도 보관 |
| Git Commit | 변경 내용을 기록 |
| Remote Backup | 원격 저장소에 파일 보관 |
| Version History | 과거 변경 기록 확인 |
| Release | 특정 버전의 프로젝트를 별도로 표시 |

### 15-2. 수정 전 확인 사항

- 기존 파일이 정상적으로 작동하는가?
- 현재 Git 상태가 깨끗한가?
- 최근 Commit이 존재하는가?
- 수정할 파일이 정확한가?
- 변경 사항이 기존 기능에 영향을 주는가?

### 15-3. 수정 후 확인 사항

- 로컬 미리보기 정상 여부
- 빌드 성공 여부
- 링크 정상 작동 여부
- 이미지 표시 여부
- CSS 적용 여부
- GitHub Push 성공 여부
- Actions 배포 성공 여부
- 실제 웹사이트 작동 여부

### 15-4. 불필요한 파일 관리

일반적으로 다음 파일은 프로젝트 상황에 따라 Git 추적 대상에서 제외할 수 있다.

```gitignore
__pycache__/
*.pyc
.venv/
venv/
site/
```

다만 기존 저장소에서 이미 추적 중인 파일은 `.gitignore`에 추가하는 것만으로 추적이 해제되지 않는다.

또한 프로젝트에서 실제로 필요한 파일을 실수로 제외하지 않도록 주의한다.

---

# PART 16. Final Checklist
## 16. 웹사이트 작업 최종 점검표

### 로컬 작업

- [ ] 올바른 프로젝트 폴더에서 작업하고 있는가?
- [ ] 수정하려는 파일이 정확한가?
- [ ] 기존 파일을 확인했는가?
- [ ] 수정한 내용을 저장했는가?
- [ ] 로컬 미리보기가 정상적으로 표시되는가?

### 코드 및 설정

- [ ] YAML 들여쓰기가 올바른가?
- [ ] Markdown 문법이 정상적인가?
- [ ] CSS 파일 경로가 올바른가?
- [ ] 이미지 경로가 올바른가?
- [ ] 기존 설정이 불필요하게 삭제되지 않았는가?
- [ ] HTML과 JavaScript 오류가 없는가?

### Git 작업

- [ ] `git status`를 확인했는가?
- [ ] 필요한 파일만 Staging했는가?
- [ ] Commit 전에 변경 내용을 확인했는가?
- [ ] Commit 메시지를 작성했는가?
- [ ] Push가 정상적으로 완료되었는가?

### 배포 작업

- [ ] `mkdocs build --strict`가 성공했는가?
- [ ] GitHub Actions가 성공했는가?
- [ ] GitHub Pages 배포가 완료되었는가?
- [ ] 실제 웹사이트가 정상적으로 표시되는가?
- [ ] 이미지, 아이콘, CSS가 정상적으로 작동하는가?
- [ ] 모바일 화면도 확인했는가?

---

# PART 17. Quick Reference
## 17. 핵심 용어 빠른 검색

| 용어 | 핵심 의미 |
|---|---|
| Local | 내 컴퓨터에서 작업하는 환경 |
| Remote | 외부 원격 저장소 |
| Repository | 프로젝트 저장소 |
| Commit | 변경 사항 기록 |
| Push | 원격 저장소로 전송 |
| Pull | 원격 변경 사항 가져오기 |
| Fetch | 원격 변경 정보 확인 |
| Clone | 저장소 복제 |
| Branch | 독립적인 작업 공간 |
| Merge | 변경 사항 병합 |
| Conflict | 변경 사항 충돌 |
| Build | 웹사이트 파일 생성 |
| Deploy | 웹사이트 배포 |
| Workflow | 자동화된 작업 절차 |
| Runner | 자동화 작업 실행 환경 |
| Artifact | 작업 결과물 |
| YAML | 설정 데이터 작성 형식 |
| Markdown | 간단한 문서 작성 문법 |
| HTML | 웹페이지 구조 |
| CSS | 웹페이지 디자인 |
| JavaScript | 웹페이지 기능 |
| DOM | HTML 문서의 객체 구조 |
| API | 프로그램 간 통신 인터페이스 |
| CLI | 명령어 기반 인터페이스 |
| GUI | 그래픽 기반 인터페이스 |
| Debugging | 오류 분석 및 수정 |
| Cache | 임시 데이터 저장 |
| Path | 파일 위치 |
| Favicon | 웹사이트 아이콘 |
| Responsive | 화면 크기에 대응하는 설계 |
| Dependency | 프로그램 실행에 필요한 구성 요소 |
| CI/CD | 자동화된 통합 및 배포 과정 |
| Terminal | 명령어를 실행하는 프로그램 |
| PowerShell | Windows의 명령어 셸 및 스크립팅 환경 |

---

# Conclusion
## 마무리

웹사이트 개발은 HTML이나 CSS를 작성하는 것만으로 끝나지 않는다.

로컬 환경에서 파일을 관리하고, Git을 이용해 변경 사항을 기록하며, GitHub를 통해 프로젝트를 공유하고, 배포 과정을 거쳐 실제 웹사이트를 운영하는 모든 과정이 개발의 일부이다.

특히 오류가 발생했을 때 무작정 코드를 수정하기보다는 오류 메시지를 확인하고, 발생 원인을 분석하고, 작은 단위로 수정한 뒤 결과를 검증하는 습관이 중요하다.

이 문서는 HISTORY ACADEMY의 웹사이트 제작 및 유지보수 과정에서 지속적으로 활용하는 기술 참고 자료이다.

새로운 도구나 명령어를 사용하게 되거나 이전에 경험하지 못한 오류가 발생한다면 해당 내용을 추가하여 더욱 완성도 높은 개발 지식 사전으로 발전시킨다.