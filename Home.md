## 참고자료
+https://docs.github.com/ko/get-started/writing-on-github/working-with-advanced-formatting<br>
<!-- -->
---

## 목차
+ [테이블로 구성 정보](#테이블로-구성-정보)
+ [축소된 세션을 사용하여 정보 구성](#축소된-세션을-사용하여-정보-구성)
+ [코드 블록 만들기 및 강조 표시](#코드-블록-만들기-및-강조-표시)
+ [다이어그램 만들기](#다이어그램-만들기)
+ [수학 식 작성](#수학-식-작성)
+ [자동 링크된 참조 및 URL](#자동-링크된-참조-및-url)
+ [파일 첨부](#파일-첨부)
+ [코드 조각에 대한 고정 링크 만들기](#코드-조각에-대한-고정-링크-만들기)
+ [이슈 및 끌어오기 요청에 키위드 사용](#이슈-및-끌어오기-요청에-키위드-사용)

---
# 고급 서식 지정 작업

테이블, 구문 강조 표시 및 자동 연결과 같은 서식을 사용하면 끌어오<br>기 요청, 문제 및 주석에서 복잡한 정보를 명확하게 정렬할 수 있습니<br>다.

## 테이블로 구성 정보

주석, 이슈, 끌어오기 요청 및 wiki의 정보를 구성하는 테이블을 작성할 수 있습니다.

### 테이블 생성

`|`파이프 와 하이픈 으로 테이블을 만들 수 있습니다 `-`. 하이픈은 각 열의 헤더를 만드는 데 사용되고<br> 파이프는 각 열을 구분합니다. 테이블이 올바르게 렌더링되도록 테이블 앞에 빈 줄을 포함해야 합니다.
```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

테이블 양쪽 끝의 파이프는 선택 사항입니다.

셀은 너비가 다를 수 있으며 열 내에서 완벽하게 정렬할 필요는 없습니다. 헤더 행의 각 열에는 최소 3<br>개의 하이픈이 있어야 합니다.

```
| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

```
| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

코드 조각과 표를 자주 편집하는 경우 GitHub의 모든 주석 필드에서 고정 너비 글꼴을 활성화하면 도움<br>이 될 수 있습니다. 자세한 내용은 " [GitHub에서 쓰기 및 서식 지정에 관하여](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github#enabling-fixed-width-fonts-in-the-editor) "를 참조하세요.

### 표 내의 콘텐츠 서식 지정

표 내에서 링크, 인라인 코드 블록, 텍스트 스타일과 같은 서식을 사용할 수 있습니다 .
```
| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |
```
| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

`:`헤더 행 내 하이픈의 왼쪽, 오른쪽 또는 양쪽에 콜론을 포함하여 텍스트를 열의 왼쪽, 오른쪽 또는 가<br>운데에 맞출 수 있습니다.

```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |
```
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

`|`셀 내에 파이프를 콘텐츠로 포함하려면 `\`파이프 앞에 a를 사용합니다.

```
| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |
```
| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |
<!-- -->
[처음으로](#)
<!-- -->
---

## 축소된 세션을 사용하여 정보 구성

`<details>` 태그를 사용하여 축소된 섹션을 만들어 Markdown을 간<br>소화할 수 있습니다.

### 축소된 섹션 만들기

사용자가 확장하도록 선택할 수 있는 축소된 섹션을 만들어 Markdown의 섹션을 일시적으로 가릴 수<br> 있습니다. 예를 들어, 모든 사용자와 관련이 없거나 흥미롭지 않을 수 있는 이슈 주석에 기술 세부 정보를 포함하려는 경우 해당 세부 정보<br>를 축소된 섹션에 넣을 수 있습니다.

`<details>` 블록 내의 Markdown은 사용자가 
![image](https://github.com/user-attachments/assets/39874690-0e98-4d8e-a58d-e667db77616c)
 아이콘을 클릭하여 세부 정보를 확장하기 전까지는 접<br>혀 있습니다.

`<details>` 블록 내에서 `<summary>` 태그를 사용하여 판독기 내에 무엇이 있는지 알 수 있습니다. 레이<br>블은 
![image](https://github.com/user-attachments/assets/d96f112c-1764-4784-becd-89e669612e48)
 아이콘의 오른쪽에 표시됩니다.
```
<details>

<summary>Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section. 

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

<details>

<summary>Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section. 

You can add an image or a code block, too.
````
```ruby
   puts "Hello World"
```
</details>
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```
````
`<summary>` 레이블 내 Markdown은 기본적으로 축소됩니다.
<!-- -->
[처음으로](#)
<!-- -->
---

## 코드 블록 만들기 및 강조 표시

울타리친 코드 블록과 코드 샘플을 공유하고 구문 강조 표시를 사용<br>하도록 설정합니다.

### 펜싱된 코드 블록

코드 블록 앞뒤에 삼중 백틱` ``` `을 배치하여 펜싱된 코드 블록을 만들 수 있습니다. 원시 서식을 더 쉽<br>게 읽을 수 있도록 코드 블록 전후에 빈 줄을 배치하는 것이 좋습니다.
````
```
function test() {
  console.log("notice the blank line before this function?");
}
```
````
```
function test() {
  console.log("notice the blank line before this function?");
}
```
> [!TIP]
>  목록 내에서 서식을 유지하려면 펜싱되지 않은 코드 블록을 8개 공백으로 들여써야 합니다.

펜싱된 코드 블록에 3중 백틱을 표시하려면 4중 백틱 안에 넣습니다.

`````
````
```
Look! You can see my backticks.
```
````
`````
````
```
Look! You can see my backticks.
```
````
코드 조각과 테이블을 자주 편집하는 경우 GitHub의 모든 주석 필드에서 고정 너비 글꼴을 사용하도록<br> 설정하면 도움이 될 수 있습니다. 자세한 정보는 "[GitHub에서의 쓰기 및 서식 지정 정보](https://docs.github.com/ko/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github#enabling-fixed-width-fonts-in-the-editor)"을(를) 참조<br>하세요.

### 구문 강조

선택적 언어 식별자를 추가하여 펜싱된 코드 블록에서 구문을 강조하도록 설정할 수 있습니다.

강조 표시된 구문은 쉽게 읽을 수 있도록 소스 코드의 색과 스타일을 변경합니다.

예를 들어 구문에서 Ruby 코드를 강조 표시하려면 다음을 수행합니다.

````
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```
````
그러면 구문이 강조 표시된 코드 블록이 표시됩니다.

[Linguist](https://github.com/github-linguist/linguist)를 사용하여 언어 검색을 수행하고 구문 강조를 위해 [타사 문법](https://github.com/github-linguist/linguist/blob/master/vendor/README.md)을 선택합니다. [언어 YAML 파일<br>](https://github.com/github-linguist/linguist/blob/master/lib/linguist/languages.yml)에서 유효한 키워드를 확인할 수 있습니다.
<!-- -->
[처음으로](#)
<!-- -->
---

## 다이어그램 만들기

차트 및 그래프를 통해 정보를 전달하는 다이어그램 만들기

### 다이어그램 만들기 정보

Mermaid, geoJSON과 topoJSON, ASCII STL의 세 가지 구문을 사용하여 Markdown으로 다이어그램을<br> 만들 수 있습니다. 다이어그램 렌더링은 GitHub Issues, GitHub Discussions, 끌어오기 요청, wiki 및<br> Markdown 파일에서 사용할 수 있습니다.

### Mermaid 다이어그램 만들기

Mermaid는 Markdown에서 영감을 받은 도구로, 텍스트를 다이어그램으로 렌더링합니다. 예를 들어<br> Mermaid는 순서도, 시퀀스 다이어그램, 원형 차트 등을 렌더링할 수 있습니다. 자세한 정보는 [Mermaid<br> 설명서](https://mermaid-js.github.io/mermaid/#/)를 참조하세요.

Mermaid 다이어그램을 만들려면 `mermaid` 언어 식별자를 사용하여 펜싱된 코드 블록 내에 Mermaid<br> 구문을 추가합니다. 코드 블록 만들기에 대한 자세한 정보는 “[코드 블록 만들기 및 강조 표시](https://docs.github.com/ko/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks)” 항목을<br> 참조하세요.

예를 들어 값과 화살표를 지정하여 흐름도를 만들 수 있습니다.

````
Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
````
<!-- -->
[처음으로](#)
<!-- -->
---

## 수학 식 작성

<!-- -->
[처음으로](#)
<!-- -->
---

## 자동 링크된 참조 및 URL

<!-- -->
[처음으로](#)
<!-- -->
---

## 파일 첨부

<!-- -->
[처음으로](#)
<!-- -->
---

## 코드 조각에 대한 고정 링크 만들기

<!-- -->
[처음으로](#)
<!-- -->
---

## 이슈 및 끌어오기 요청에 키위드 사용

<!-- -->
[처음으로](#)
<!-- -->
---