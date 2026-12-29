
# Chapter 08. Markdown 치트시트와 mkdocs.yml 설정

이번 Chapter에서는 웹페이지를 만들 때 자주 사용하는 Markdown 문법을 정리하고, MkDocs의 핵심 설정 파일인 `mkdocs.yml`을 살펴본다.

Markdown은 간단한 기호를 이용해 문서의 구조와 디자인을 표현하는 문법이다. MkDocs에서는 Markdown으로 작성한 문서를 HTML 웹페이지로 변환하여 하나의 웹사이트로 만들 수 있다.

---

# 1. Markdown 치트시트

## 1-1. 제목 (Heading)

Markdown에서는 `#` 기호를 사용하여 제목의 크기와 단계에 따라 구분할 수 있다.

```markdown
# 제목 1
## 제목 2
### 제목 3
#### 제목 4
##### 제목 5
###### 제목 6
```

`#`의 개수가 많아질수록 제목의 단계가 낮아진다. 일반적으로 문서의 가장 큰 제목에는 `#`을 사용하고, 하위 항목에는 `##`, `###` 등을 사용한다.

## 1-2. 텍스트 강조 (Text Emphasis)

중요한 내용을 강조하거나 특정 부분을 구분할 때 기호를 이용한다.

```markdown
**굵은 글씨**

*기울임 글씨*

~~취소선~~

`코드 형식의 글씨`
```

실제 화면에서는 다음과 같이 나타난다.

**굵은 글씨**

*기울임 글씨*

~~취소선~~

`코드 형식의 글씨`

## 1-3. 목록 (List)

목록은 여러 내용을 정리하거나 순서에 따라 설명할 때 사용한다.

순서가 없는 목록:

```markdown
- 첫 번째 항목
- 두 번째 항목
- 세 번째 항목
```

순서가 있는 목록:

```markdown
1. 첫 번째 단계
2. 두 번째 단계
3. 세 번째 단계
```

하위 목록도 만들 수 있다.

```markdown
- 웹사이트 제작
  - Markdown 작성
  - MkDocs 설정
  - GitHub Pages 배포
```

## 1-4. 링크와 이미지 (Links and Images)

링크는 다른 웹사이트나 문서로 이동할 수 있도록 연결하는 기능이다.

```markdown
[GitHub 바로가기](https://github.com)
```

이미지는 다음과 같은 문법으로 삽입한다.

```markdown
![이미지 설명](assets/example.png)
```

이미지 파일은 프로젝트 내부의 `docs/assets/` 폴더에 저장하면 관리하기 편리하다.

링크와 이미지를 적절히 활용하면 문서를 더욱 이해하기 쉽게 구성할 수 있다.

## 1-5. 인용문 (Blockquote)

특정 문장을 강조하거나 참고 내용을 표시할 때 인용문을 사용한다.

```markdown
> 이것은 인용문입니다.
> 중요한 설명이나 참고 내용을 작성할 수 있습니다.
```

인용문 안에 여러 문장을 작성할 수도 있다.

## 1-6. 코드 (Code)

코드는 프로그램이나 명령어를 설명할 때 사용한다.

짧은 코드를 표시할 때는 백틱 하나를 사용한다.

```markdown
`print("Hello World")`
```

여러 줄의 코드는 백틱 세 개를 사용한다.

````markdown
```python
print("Hello World")
```
````

코드 블록에 언어 이름을 지정하면 해당 언어의 문법에 맞게 색상이 표시될 수 있다.

예를 들어 `python`, `html`, `css`, `javascript`, `bash`, `yaml` 등을 지정할 수 있다.

## 1-7. 표 (Table)

표는 여러 항목을 비교하거나 정보를 정리할 때 유용하다.

```markdown
| 항목 | 설명 | 비고 |
|---|---|---|
| Markdown | 문서 작성 문법 | .md |
| MkDocs | 웹사이트 생성 도구 | Python 기반 |
| GitHub | 코드와 파일 관리 | 원격 저장소 |
```

표의 첫 번째 행에는 항목 이름을 작성하고, 두 번째 행에는 구분선을 작성한다.

## 1-8. 수평선 (Horizontal Rule)

수평선은 문서의 내용을 구분할 때 사용한다.

```markdown
---
```

수평선을 이용하면 긴 문서에서도 각 내용을 명확하게 구분할 수 있다.

## 1-9. 체크박스 (Checkbox)

체크박스는 작업 목록이나 진행 상황을 표시할 때 사용한다.

```markdown
- [ ] Markdown 작성하기
- [x] MkDocs 설치하기
- [ ] GitHub Pages 배포하기
```

`[ ]`는 완료하지 않은 작업이고, `[x]`는 완료한 작업을 나타낸다.

체크박스 기능을 사용하려면 MkDocs 설정에서 `pymdownx.tasklist` 확장 기능을 활성화해야 한다.

## 1-10. 각주 (Footnote)

각주는 본문에서 추가 설명이나 참고 사항을 표시할 때 사용한다.

```markdown
MkDocs는 Markdown을 HTML 웹페이지로 변환한다.[^1]

[^1]: MkDocs는 Markdown 기반의 정적 사이트 생성 도구이다.
```

각주를 사용하면 본문을 복잡하게 만들지 않고도 추가 정보를 제공할 수 있다.

각주 기능을 사용하려면 `footnotes` 확장 기능을 활성화해야 한다.

## 1-11. 줄바꿈 (Line Break)

Markdown에서는 일반적인 줄바꿈이 HTML 화면에 그대로 반영되지 않을 수 있다.

줄을 확실하게 바꾸려면 문장 끝에 공백 두 칸을 입력하고 Enter를 누른다.

```markdown
첫 번째 문장입니다.  
두 번째 문장입니다.
```

또는 HTML의 `<br>` 태그를 사용할 수도 있다.

```markdown
첫 번째 문장입니다.<br>
두 번째 문장입니다.
```

## 1-12. 이스케이프 (Escape)

Markdown에서 특정 기호는 문법으로 인식된다. 기호 자체를 화면에 표시하고 싶다면 앞에 역슬래시 `\`를 입력한다.

```markdown
\*강조되지 않는 글씨\*

\# 제목이 아닌 일반 문자
```

이스케이프를 사용하면 Markdown 문법과 실제로 표시하고 싶은 문자를 구분할 수 있다.

---

# 2. mkdocs.yml 기본 설정

`mkdocs.yml`은 MkDocs 프로젝트의 전체 설정을 관리하는 파일이다.

웹사이트의 제목, 메뉴, 테마, 디자인, 아이콘, 추가 정보 등을 이 파일에서 설정한다.

## 2-1. 기본 설정 (Basic Configuration)

가장 기본적인 설정은 웹사이트의 이름과 설명을 지정하는 것이다.

```yaml
site_name: Web Blog 만들기
site_description: Markdown과 MkDocs를 활용한 웹사이트 제작 학습
```

- `site_name`: 웹사이트의 이름을 설정한다.
- `site_description`: 웹사이트의 간단한 설명을 설정한다.

이 설정은 웹사이트의 기본 정보를 지정하는 역할을 한다.

## 2-2. nav 설정 (Navigation)

`nav`는 웹사이트의 메뉴와 페이지 순서를 설정하는 항목이다.

```yaml
nav:
  - 홈: index.md
  - Web Page: 01-webpage.md
  - GitHub: 02-github-web-blog.md
  - Git: 03-git.md
  - Markdown: 04-markdown.md
  - MkDocs 설치: 05-mkdocs-setup.md
  - Git 배포: 06-git-deploy.md
  - Note 게시와 디자인: 07-note-posting-design.md
  - Markdown 치트시트: 08-markdown-cheatsheet-yml.md
```

왼쪽에 작성하는 항목은 웹사이트에 표시되는 메뉴 이름이고, 오른쪽은 실제 Markdown 파일의 경로이다.

`nav`를 활용하면 사용자가 원하는 순서대로 페이지를 배치할 수 있다.

## 2-3. theme 설정 (Theme)

`theme`은 웹사이트의 전체적인 디자인을 결정하는 항목이다.

MkDocs Material 테마를 사용하면 기본 디자인을 손쉽게 적용할 수 있다.

```yaml
theme:
  name: material
  language: ko
```

`name`은 사용할 테마를 지정하고, `language`는 웹사이트의 기본 언어를 설정한다.

Material 테마는 검색 기능, 메뉴, 색상 변경 등 다양한 기능을 제공한다.

## 2-4. 다크 모드와 나이트 모드 전환 버튼

웹사이트를 사용할 때 밝은 화면과 어두운 화면을 선택할 수 있도록 설정할 수 있다.

Material 테마에서는 `palette` 항목을 이용하여 여러 화면 테마를 구성한다.

```yaml
theme:
  name: material
  palette:
    - scheme: default
      primary: indigo
      accent: blue
      toggle:
        icon: material/brightness-7
        name: 다크 모드로 전환

    - scheme: slate
      primary: indigo
      accent: blue
      toggle:
        icon: material/brightness-4
        name: 라이트 모드로 전환
```

각 설정의 의미는 다음과 같다.

- `scheme: default`: 밝은 화면을 사용한다.
- `scheme: slate`: 어두운 화면을 사용한다.
- `primary`: 웹사이트의 주요 색상을 설정한다.
- `accent`: 강조 색상을 설정한다.
- `toggle`: 화면 모드를 변경하는 버튼을 설정한다.

사용자는 웹사이트 상단의 전환 버튼을 눌러 밝은 화면과 어두운 화면을 변경할 수 있다.

## 2-5. 아이콘, 로고와 파비콘 (Icon, Logo and Favicon)

웹사이트의 정체성을 표현하기 위해 로고와 파비콘을 설정할 수 있다.

아이콘을 로고로 사용하는 방법:

```yaml
theme:
  name: material
  icon:
    logo: material/school
```

이미지 파일을 로고로 사용하는 방법:

```yaml
theme:
  name: material
  logo: assets/logo.png
```

파비콘은 브라우저 탭에 표시되는 작은 아이콘이다.

```yaml
theme:
  favicon: assets/favicon.png
```

이미지 파일을 사용하는 경우 `logo.png`와 `favicon.png`를 `docs/assets/` 폴더에 저장해야 한다.

로고와 파비콘을 설정하면 웹사이트의 개성을 표현할 수 있다.

## 2-6. extra 추가 정보 (Extra)

`extra`는 웹사이트에 추가적인 정보를 표시할 때 사용하는 설정이다.

예를 들어 GitHub 주소나 SNS 링크 등을 연결할 수 있다.

```yaml
extra:
  social:
    - icon: fontawesome/brands/github
      link: https://github.com/사용자이름
      name: GitHub
```

위 설정을 이용하면 웹사이트에 GitHub 바로가기 링크를 표시할 수 있다.

사용하지 않는 항목은 삭제해도 된다.

## 2-7. 카피라이트 (Copyright)

웹사이트 하단에 표시되는 저작권 문구도 설정할 수 있다.

```yaml
copyright: Copyright © 2026 Web Blog 만들기
```

이 설정은 웹사이트의 하단에 표시되는 저작권 정보를 지정한다.

---

# 3. 정리

이번 Chapter에서는 Markdown의 주요 문법과 MkDocs의 핵심 설정 파일인 `mkdocs.yml`의 구성 방법을 살펴보았다.

Markdown은 간단한 기호만으로 제목, 목록, 링크, 이미지, 표, 코드 등을 표현할 수 있는 문서 작성 방식이다. 이러한 문법을 활용하면 복잡한 HTML 코드를 직접 작성하지 않고도 구조적인 문서를 만들 수 있다.

또한 `mkdocs.yml`에서는 웹사이트의 메뉴와 테마, 색상, 다크 모드, 로고, 파비콘, 추가 정보 등을 설정할 수 있다. 특히 `nav`를 이용하면 여러 Markdown 파일을 하나의 웹사이트로 연결하고 원하는 순서로 구성할 수 있다.

결국 Markdown은 웹페이지의 내용을 작성하는 역할을 하고, `mkdocs.yml`은 그 내용을 어떤 디자인과 구조로 보여줄지 결정하는 역할을 한다.

두 가지를 함께 활용하면 별도의 복잡한 웹 개발 과정을 거치지 않고도 자신만의 웹사이트를 만들고 관리할 수 있다.

**핵심 정리**

1. Markdown은 문서의 구조와 서식을 간단하게 작성하는 문법이다.
2. Markdown에서는 제목, 강조, 목록, 링크, 이미지, 코드, 표 등을 표현할 수 있다.
3. MkDocs는 Markdown 문서를 HTML 웹사이트로 변환하는 도구이다.
4. `mkdocs.yml`은 웹사이트의 메뉴와 디자인을 설정하는 핵심 파일이다.
5. Material 테마를 사용하면 검색, 다크 모드, 아이콘 등 다양한 기능을 활용할 수 있다.

이제 Markdown 문서 작성과 MkDocs 설정을 활용하여 자신만의 웹사이트를 구성할 수 있다.
