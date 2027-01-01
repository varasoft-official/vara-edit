# VARA EDIT

**몇 GB짜리 로그 파일도 화면에 보이는 곳만 읽어 바로 여는 윈도우용 무료 텍스트 에디터입니다.**

VARA EDIT는 주식회사 바라소프트가 만들었습니다. 열 편집과 여러 커서, 정규식 찾기를 지원하고, EUC-KR(CP949) 파일을 다른 인코딩으로 바꾸지 않은 채 그대로 고칩니다. 광고가 없고 인터넷에 연결하지 않습니다.

> 이 저장소에는 설치 파일만 있습니다. 소스 코드는 공개하지 않습니다.

| 항목 | 내용 |
|---|---|
| 종류 | 윈도우용 대용량 텍스트 에디터 |
| 가격 | 무료(시험판, 회사에서도 무료), 광고 없음 |
| 운영체제 | 64비트 윈도우 10, 11 |
| 최신 버전 | 0.4.8 시험판 (2027-01-01) |
| 설치 파일 크기 | 2.9MB |
| 만든 곳 | 주식회사 바라소프트 (대전) |
| 홈페이지 | https://edit.vara.co.kr |

---

## 내려받기

**[최신 버전 내려받기](https://github.com/varasoft-official/vara-edit/releases/latest)**

릴리스 화면의 「Assets」에서 두 가지 중 하나를 고릅니다.

| 파일 | 설명 |
|---|---|
| `VARAEDIT-<버전>-setup.exe` (설치판) | 설치 프로그램입니다. 관리자 권한 없이 사용자 폴더에 설치되고, 시작 메뉴 바로 가기와 탐색기 오른쪽 단추 메뉴의 [VARA EDIT로 열기]가 생깁니다. 처음 쓰는 분께 권합니다. |
| `VARAEDIT-<버전>-portable.zip` (무설치판) | 압축을 풀어 `VARAEDIT.exe` 를 바로 실행합니다. 설치 과정과 탐색기 메뉴 등록이 없습니다. 한글 글꼴 D2Coding을 쓰려면 함께 들어 있는 `D2Coding.ttf` 를 `VARAEDIT.exe` 와 같은 폴더에 두세요. |

- 무설치판도 저장하지 않은 글과 설정은 `%LOCALAPPDATA%\VARA EDIT` 에 둡니다. USB 안에만 기록이 남는 방식은 아닙니다.
- 받은 파일이 바뀌지 않았는지는 각 릴리스 본문에 적힌 SHA-256 값으로 확인할 수 있습니다. PowerShell에서 다음과 같이 봅니다.

```powershell
Get-FileHash .\VARAEDIT-0.4.8-setup.exe -Algorithm SHA256
```

홈페이지 https://edit.vara.co.kr 에서도 설치판을 받을 수 있습니다.

---

## 주요 기능

- **큰 파일을 바로 열기**: 파일을 통째로 읽지 않고 화면에 보이는 곳만 읽습니다. 줄 수는 뒤에서 세고, 그동안에도 보고 고칠 수 있습니다.
- **큰 파일을 고쳐서 저장하기**: 고친 곳만 기억하다가, 저장할 때 새 파일을 다 쓴 뒤 원래 파일과 바꿉니다. 저장 도중에 꺼져도 원래 파일은 그대로입니다. 원하면 저장할 때 줄 끝의 빈칸을 지우고, 파일 끝에 줄바꿈을 맞추고, 앞의 내용을 .bak 파일로 남기고, 다른 프로그램으로 갈 때 알아서 저장하게 할 수 있습니다(모두 처음에는 꺼져 있습니다).
- **찾기와 바꾸기**: 정규식, 모두 바꾸기, 건수 세기를 지원합니다. 찾을 말을 치는 동안 바로 찾고, 건수는 뒤에서 셉니다. 큰 파일에서는 드문 말을 빨리 찾는 색인을 씁니다.
- **여러 파일에서 찾기**: 폴더와 파일 이름(`*.txt; *.log`)을 정해 한꺼번에 찾습니다. UTF-8, EUC-KR(CP949), UTF-16 파일을 가리지 않고 찾고, 결과 목록에서 Enter나 F4로 그 자리로 갑니다. 찾은 것을 여러 파일에서 한꺼번에 바꿀 수도 있습니다(파일의 인코딩과 줄바꿈은 그대로 둡니다).
- **로그 추리기**: 찾은 줄 모아 보기(Ctrl+Shift+L), 찾은 줄만 남기기, 찾은 줄 지우기, 겹치는 줄 세기(같은 줄이 몇 번 나왔는지 많은 순으로). 줄로 가기에 `100-200` 처럼 적어 줄 범위를 고르고, `50%` 나 `+1000` 처럼 적어 큰 파일 안을 바로 옮겨 다니고, 고른 범위만 다른 파일로 저장할 수 있습니다.
- **구문 강조**: 많이 쓰는 프로그래밍 언어와 JSON, YAML, INI, HTML, XML, 마크다운에 색을 입히고, 로그 파일은 ERROR·WARN 같은 수준과 시각을 구분해 보여 줍니다. 큰 파일에서도 화면에 보이는 곳만 계산합니다. CSV와 TSV 파일은 칸마다 색이 달라 어느 칸인지 바로 보이고, 상태 줄에 열 번호가 나옵니다.
- **책갈피**: Ctrl+F2로 줄에 책갈피를 놓고 F2로 오갑니다. 프로그램을 껐다 켜도 남습니다. 찾은 줄 모두에 책갈피를 놓고, 책갈피한 줄만 복사하거나 지우거나, 그 줄들만 남길 수 있습니다.
- **탭 고정과 보던 자리**: 자주 보는 파일의 탭을 고정해 두면 [다른 탭 닫기]에서 남습니다. 닫았던 파일을 다시 열면 보던 자리에서 이어집니다. 닫은 탭은 프로그램을 껐다 켠 뒤에도 Ctrl+Shift+T로 다시 엽니다. 열어 둔 파일의 이름을 바꾸거나(파일 → 파일 이름 바꾸기) 고친 탭을 한 번에 저장(Ctrl+Alt+S)할 수 있습니다.
- **표 파일(CSV·TSV)**: 커서가 있는 칸으로 정렬하고, 그 칸의 합계·평균·많이 나온 값을 봅니다. 칸을 통째로 지우거나 옆으로 옮기고, 한 칸의 값이 겹치는 줄과 값이 빠진 줄을 걸러 내고, 값마다 몇 줄인지 세며, 구분자를 쉼표 ↔ 탭으로 바꿉니다. 가로·세로(행 ↔ 열)를 뒤집고, 맨 아래에 합계 줄을 붙이며, 칸 폭을 맞춰 빈칸으로 나란히 놓거나 그렇게 놓인 글을 다시 탭 표로 바꿉니다. 합친 칸을 풀어 낸 표의 앞쪽 빈 칸을 위 줄 값으로 채우고, 첫 칸이 같은 줄끼리 묶어 합계를 냅니다. 표를 SQL INSERT 문이나 HTML 표(<table>)로 바꾸고, 줄마다 「칸 이름: 값」 꼴로 펴거나 그런 묶음을 다시 표로 모읍니다. 맨 앞에 순번 칸을 넣고, 칸 수가 다른 줄을 찾아 모자란 칸을 채우며, 칸마다 앞뒤 빈칸과 칸이 모두 빈 줄(,,,), 줄 끝에 남는 빈 칸을 지웁니다.
- **매크로와 변환**: 글쇠 입력을 기록해 F9로 되풀이합니다(여러 번 실행해도 되돌리기 한 번). 매크로에 이름을 붙여 여러 개 남겨 두고 골라 쓸 수 있습니다. 고른 글을 Base64·URL 인코딩·HTML 특수문자로 바꾸거나 풀고, JWT 토큰을 풀어 보고, URL 의 쿼리 문자열을 줄마다 펴거나 다시 잇고, HTML 태그를 걷어 내 글만 남기고, 한글을 유니코드 이스케이프(.properties 꼴)로 바꾸거나 풀고, 10진수와 16진수를 서로 바꾸고, 줄바꿈·탭·따옴표를 \n \t \" 로 적거나 되돌리고, 유닉스 시각과 날짜를 서로 바꾸고, 고른 계산식을 값으로 바꿉니다. 한 줄로 붙은 XML 과 SQL 도 보기 좋게 폅니다. CSV·TSV 를 마크다운 표나 JSON 으로 바꾸고 되돌리며, 겹겹이 든 JSON 을 줄마다 「경로 = 값」으로 펴고, 숫자에 천 단위 쉼표를 넣거나 빼고, 전각 영문·숫자를 반각으로 바꿉니다. 영문 자판으로 잘못 친 글(dkssud)을 한글로 바로잡고, 숫자를 계약서에 적는 한글 금액으로 바꾸거나 되돌리고 둘이 어긋난 곳을 찾으며, 날짜에 요일을 붙이고 날짜 사이의 날수를 세거나 날짜를 며칠씩(평일로도) 옮기며, 고른 금액의 부가세를 셈하고 고른 숫자마다 같은 셈(+10% · ×1.1)을 하며, 면적을 평과 ㎡ 사이에서 바꾸고, 잘못 적은 사업자등록번호와 잘못 적은 날짜(없는 날·틀린 요일), 짝이 안 맞는 괄호, 겹쳐 쓴 낱말, 보이지 않는 글자(전각 빈칸·폭 없는 빈칸)를 찾고 한꺼번에 지우며, 둥근 따옴표를 곧은 따옴표로, 긴 줄표·빼기 기호를 붙임표로 바꾸고(붙여 넣은 코드는 이 셋을 한 번에 다듬고), 글에서 메일 주소·웹 주소·전화번호만 뽑고, 줄 앞에 번호를 붙이거나 번호·글머리 기호를 떼고 번호를 다시 매기며, 줄마다 같은 글을 앞뒤에 붙이고, 줄 앞에 인용 기호(>)를 붙이거나 떼고, 코드 울타리로 감싸거나 풀고, 할 일 목록(- [ ])으로 만들어 끝냄 표시를 하고, 마크다운 제목 수준(#)을 한 번에 올리거나 내리고, 마크다운 표의 세로줄을 가지런히 맞추고, 제목들로 목차를 만들어 새로 고치고, 마크다운 표시를 걷어 내 보통 글로 만들고, 자료를 보내기 전에 주민등록번호·휴대전화 번호·메일 주소를 * 로 가립니다. 이름 표기(snake_case, camelCase, kebab-case, PascalCase, CONSTANT_CASE)도 서로 바꿉니다. 파일의 확인값(SHA-256·SHA-1·MD5)을 보고 복사해 둔 값과 같은지 견주며, 16진수 보기도 있습니다.
- **두 파일 비교**: [파일 > 다른 탭과 비교]로 열어 둔 두 파일을 줄 단위로 견줘, 더한 줄과 뺀 줄을 새 탭에 보여 줍니다. [저장된 내용과 비교]는 저장한 뒤로 고친 줄을 보여 줍니다. 결과는 통합 형식(unified diff)이라 그대로 저장해 쓸 수 있고, F4로 바뀐 곳 사이를 건너뜁니다.
- **빨리 옮겨 다니기**: 파일 빨리 열기(Ctrl+P)와 명령 찾기(Ctrl+Shift+P)로 이름 몇 글자만 쳐서 파일과 명령을 고릅니다. 줄로 가기나 찾기로 멀리 뛴 뒤에는 Alt+←로 보던 자리에 돌아옵니다. 스크롤 막대 옆에 책갈피와 찾은 자리가 표시됩니다.
- **코드 편집 도구**: 주석 켜고 끄기(Ctrl+/), 짝 괄호 표시와 이동, 괄호·따옴표 안 고르기, 줄 잇기(Ctrl+J), 고른 낱말과 같은 낱말 표시, 빈칸과 탭 보이기, 들여쓰기를 탭이나 빈칸으로 바꾸기, 날짜와 시각 넣기(F5). JSON 을 보기 좋게 펴거나 한 줄로 줄이기.
- **폴더 탐색**: 왼쪽에 폴더를 열어 두고 파일을 골라 엽니다. 폴더를 창에 끌어다 놓아도 열립니다.
- **줄 정렬·줄 고치기**: 줄 정렬(오름차순, 내림차순, 대소문자를 가리지 않고, 숫자 크기순, 글 속의 숫자를 크기로 보는 정렬), 겹치는 줄 지우기(대소문자·앞뒤 빈칸을 가리지 않고도)·세기, 겹치는 줄만·한 번만 나온 줄만 남기기, 빈 줄 지우기, 겹친 빈 줄을 하나로, 줄 끝의 빈칸 지우기, 들여쓰기 바꾸기, 줄 순서 뒤집기, 줄 길이순 정렬, 줄 섞기, 줄마다 차례 번호 붙이기, 줄마다 앞·끝에 글 붙이기·지우기, 글이 나오는 곳에서 줄 나누기, 글을 사이에 넣어 줄 잇기. 여러 줄을 골랐으면 그 줄만 바꿉니다.
- **열(세로) 편집과 여러 커서**: Alt+끌기로 여러 줄의 같은 칸을 고르고 그대로 치면 모든 줄에 들어갑니다. Ctrl+클릭으로 커서를 더하고, Ctrl+D로 같은 낱말을 하나씩 더 고르고, Ctrl+Shift+D로 문서의 같은 낱말을 모두 고릅니다. Ctrl+D로 하나씩 고르다가 바꾸지 않을 곳은 Ctrl+Alt+D로 건너뜁니다. 여러 줄을 고르고 Shift+Alt+I를 누르면 줄마다 끝에 커서가 놓입니다. Ctrl+Space는 커서 앞에 적은 글로 시작하는 문서 안의 낱말을 가까운 것부터 채워 줍니다. 편집 > 커서마다 번호 채우기로 커서마다 1, 2, 3… 을 차례로 넣습니다.
- **한글 파일을 그대로**: EUC-KR(CP949) 파일을 다른 인코딩으로 바꾸지 않고 그대로 고칩니다. 맥에서 온 파일의 자모로 풀어진 한글은 열 때 알려 주고 한 글자로 합칩니다. 고치지 않은 부분은 바이트까지 원본 그대로 저장됩니다.
- **한글 고정폭 글꼴 D2Coding 동봉**: 한글 폭이 영문의 꼭 두 배라 열 편집에서 줄이 맞습니다. 이 프로그램 안에서만 쓰며 시스템에 글꼴을 설치하지 않습니다. 보기 > 글꼴에서 바꿀 수 있습니다.
- **저장하지 않고 꺼도 남습니다**: 끌 때 저장할지 묻지 않습니다. 고치던 글과 열어 둔 탭이 다음에 켤 때 그대로 돌아옵니다. 프로그램에 문제가 생겨도 글부터 보관합니다.
- **늘어나는 로그 따라가기**: [보기 > 파일 끝 따라가기]를 켜면 파일에 줄이 더해질 때마다 끝을 따라갑니다.
- **탭**: 최근 파일, 닫은 탭 다시 열기, 탭이 많을 때 휠로 넘기기, 탭 오른쪽 단추 메뉴(닫기, 경로 복사, 폴더에서 보기).
- **밖에서 바뀐 파일 알아채기**: 다른 프로그램이 파일을 바꾸면, 고치지 않은 문서는 알아서 다시 읽고 고친 문서는 물어봅니다.
- **들여쓰기 자동 판별**: 탭 글자와 빈칸, 탭 너비(2, 4, 8)를 알아보고 아래 상태 줄에서 바꿀 수 있습니다.
- **보기 도구**: 읽기 전용으로 보기, 전체 화면(F11), 항상 위에. 글이 아닌 파일(실행 파일, 그림 등)은 실수로 고치지 않게 읽기 전용으로 열고, 읽기 전용 속성이 걸린 파일은 저장할 때 속성을 풀지 묻습니다. 숫자들을 고르면 상태 줄에 합계가 나옵니다.
- **어두운 화면**: 보기 > 어두운 화면. 밝은 화면과 어두운 화면 모두 바라소프트 로고의 남색과 청록을 바탕으로 합니다.
- **한글 조합 입력** 지원.
- **인터넷 연결 없음**: 업데이트 확인도, 사용 통계도, 광고도 없습니다. 새 버전은 이 저장소나 홈페이지에서 직접 받습니다.

### 아직 없거나 안 되는 것

- 인쇄, 플러그인은 없습니다.
- 줄 정렬·줄 고치기는 한 번에 1GB까지 됩니다. 여러 파일에서 찾기는 한 파일에서 2,000건까지, 모두 30만 줄까지 보여 줍니다.
- 정규식은 앞뒤 살피기와 역참조를 지원하지 않습니다.
- UTF-16 파일은 통째로 메모리에 올립니다.
- 64MB가 넘는 파일은 저장하는 동안 고칠 수 없고, 저장하면 되돌리기 기록이 비워집니다.
- 윈도우 프로그램으로 100GB 파일을 여는 시험은 아직 하지 못했습니다(10GB, 1억 1천만 줄 파일까지 확인).
- 맥과 리눅스 버전은 없습니다.

---

## 대용량 파일을 다루는 방식

| 하는 일 | 방식 |
|---|---|
| 열기 | 파일을 통째로 메모리에 올리지 않고 화면에 보이는 곳만 읽습니다. 64MB 이하 파일과 UTF-16 파일은 통째로 메모리에 올립니다. |
| 줄 세기 | 파일을 연 뒤 뒤에서 셉니다. 세는 동안에도 보고 고칠 수 있습니다. |
| 고치기 | 원본은 그대로 두고 고친 곳만 따로 기억합니다. |
| 저장 | 새 파일을 다 쓴 뒤 원래 파일과 바꿉니다. 그래서 **파일 크기만큼 빈 디스크 공간이 필요**하고, 도중에 꺼져도 원래 파일은 그대로입니다. |
| 찾기 색인 | 큰 파일은 처음 열 때 뒤에서 색인을 만들어, 요청 번호나 ID처럼 드문 말은 파일을 다 읽지 않고 찾습니다. 색인은 파일 크기의 약 2%를 `%LOCALAPPDATA%\VARA EDIT\index` 에 잠시 쓰고, 탭을 닫으면 지웁니다. 디스크에 4GB 넘게 남지 않으면 색인 없이 훑어서 찾습니다. |
| 색인이 듣지 않는 말 | ERROR처럼 파일 곳곳에 있는 말과 6자가 안 되는 숫자는 전체를 읽어야 합니다. Esc로 멈출 수 있습니다. |

### 자체 시험 결과 (0.1.2)

바라소프트가 직접 잰 값이며 외부 시험기관의 결과가 아닙니다. 컴퓨터에 따라 다릅니다.

| 조건 | 항목 | 결과 |
|---|---|---|
| 윈도우, 5GB 로그 | 프로그램 실행부터 첫 화면까지 | 0.15초 (7번 잰 중앙값) |
| 윈도우, 5GB 로그 | 파일을 연 뒤 메모리 | 29MB |
| 윈도우, 5GB 로그 | 앞뒤에 글자를 넣고 저장 | 43.5초 |
| 엔진만, 100GB 로그 | 색인을 만든 뒤 번호 한 건 찾기 | 1.82초 |
| 엔진만, 100GB 로그 | 가까이 있는 다음 찾기 | 44ms |
| 엔진만, 100GB 로그 | 처음 열 때 줄 세기와 색인 | 101.5초 |
| 엔진만, 100GB 로그 | 찾는 동안 메모리 | 43MB |
| 엔진만, 100GB 로그 | ERROR처럼 곳곳에 있는 말 모두 세기 | 54.7초 |

**측정 방법**

- 윈도우 시험: Windows Server 2025 Datacenter, AMD EPYC 7763, GitHub Actions 가상 컴퓨터. 설치 파일로 설치한 VARA EDIT 0.1.2, 기본 설정입니다.
- 파일: 5GB 로그(6,040만 줄, 한글이 섞인 UTF-8). 시험할 때마다 새로 만들었고, 만든 직후라 파일의 일부는 윈도우 메모리에 올라와 있을 수 있습니다.
- 첫 화면까지: 프로그램이 스스로 잰 값입니다. 프로세스가 만들어진 시각부터 창에 첫 화면을 다 그린 시각까지이며, 7번 잰 값은 150, 144, 145, 155, 141, 159, 149ms입니다. 같은 종류의 가상 컴퓨터에서 한 다른 두 번의 시험에서는 중앙값이 133ms와 739ms였습니다. 작은 파일은 134ms였습니다.
- 메모리는 파일을 연 직후 프로세스가 쓰는 양입니다. 저장은 파일 맨 앞과 맨 뒤에 세 글자씩 넣고 Ctrl+S를 누른 뒤 제목의 고친 표시가 사라질 때까지이며, 한 번 쟀습니다.
- 100GB 시험: 윈도우 프로그램이 아니라 같은 엔진을 쓰는 시험 프로그램을 맥미니(10코어, 메모리 16GB), 외장 SSD에서 한 번 잰 것입니다. 색인은 원본의 약 2%(1,863MB)를 디스크에 잠시 씁니다. 윈도우 프로그램으로 100GB를 여는 시험은 아직 하지 못했습니다.

---

## 지원 인코딩

파일을 열면 인코딩을 스스로 알아봅니다. 아래 오른쪽 상태 줄의 인코딩 표시를 누르면 다른 인코딩으로 다시 읽거나, 다른 인코딩으로 바꿔 저장할 수 있습니다.

| 인코딩 | 비고 |
|---|---|
| UTF-8 | BOM을 붙여 저장할지 고를 수 있습니다. |
| EUC-KR(CP949) | 다른 인코딩으로 바꾸지 않고 그대로 편집합니다. 고치지 않은 부분은 바이트까지 원본 그대로 저장됩니다. |
| Windows-1252 | |
| UTF-16 LE | 열 때 통째로 메모리에 올리고, 저장할 때 원래 인코딩으로 되돌립니다. |
| UTF-16 BE | 위와 같습니다. |

- 저장할 인코딩에 없는 글자를 치면 물음표로 바꾸지 않고 알려 줍니다.
- 줄바꿈(CRLF, LF)은 상태 줄의 줄바꿈 표시를 눌러 문서 전체를 바꿀 수 있습니다. 1GB가 넘는 파일은 줄바꿈을 한꺼번에 바꿀 수 없습니다.

---

## 단축키

프로그램 안에서 F1을 누르면 단축키 목록이 나옵니다.

**여러 곳을 한꺼번에**

| 단축키 | 하는 일 |
|---|---|
| Alt+끌기, Alt+Shift+방향키 | 열(세로) 선택. 그대로 치면 모든 줄에 들어갑니다. |
| Ctrl+클릭, Alt+클릭 | 커서 더하기 |
| Ctrl+D / Ctrl+Shift+D | 같은 낱말을 하나씩 더 고르기 / 모두 고르기 |
| Esc | 커서를 하나로 |

**찾기와 줄**

| 단축키 | 하는 일 |
|---|---|
| Ctrl+F / Ctrl+H | 찾기 / 바꾸기 (여러 줄을 고른 뒤 Ctrl+H 를 열면 그 범위 안에서만 모두 바꿈) |
| F3 / Shift+F3 | 다음 / 이전 찾기 |
| Ctrl+F3 / Ctrl+Shift+F3 | 고른 말(없으면 커서가 놓인 낱말)의 다음 / 이전 것 바로 찾기 |
| Ctrl+G | 줄로 가기 (`100-200` 처럼 적으면 그 줄들을 고름, `50%` 는 파일의 절반쯤, `+20` · `-20` 은 지금 줄에서) |
| Ctrl+Shift+F | 여러 파일에서 찾기·바꾸기 |
| Ctrl+P | 파일 빨리 열기: 열린 탭·최근 파일·연 폴더 안의 파일을 이름으로 찾아 열기 |
| Alt+← / Alt+→ | 이전 자리로 / 다음 자리로 (멀리 뛰기 전에 보던 곳) |
| Ctrl+Shift+P | 명령 찾기: 모든 명령을 이름으로 찾아 실행 (한글은 첫소리만 적어도 됨: `ㅈㄹㄱㄱ` → 줄로 가기) |
| Ctrl+Shift+L | 찾은 줄 모아 보기 |
| Ctrl+F2 / F2 / Shift+F2 | 책갈피 놓기·빼기 / 다음 / 이전 책갈피 |
| Ctrl+Shift+\\ | 짝 괄호로 가기 |
| F4 / Shift+F4 | 다음 / 이전 결과 |
| Alt+↑ / Alt+↓ | 줄 옮기기 |
| Shift+Alt+D | 줄 복제 |
| Ctrl+Shift+K | 줄 지우기 |
| Ctrl+J | 줄 잇기 |
| Ctrl+/ | 주석 켜고 끄기 |
| F5 | 날짜와 시각 넣기 |
| F11 | 전체 화면 |
| Tab / Shift+Tab | 고른 줄 들여쓰기 / 내어쓰기 |
| Ctrl+Shift+U / Ctrl+U | 고른 글을 대문자로 / 소문자로 |
| Ctrl+B | 폴더 탐색 보이기 / 감추기 |

정규식 바꾸기에서 묶음은 `$1`, 줄바꿈은 `\n`, 탭은 `\t` 로 적습니다.

**편집**

| 단축키 | 하는 일 |
|---|---|
| Ctrl+Z / Ctrl+Y | 되돌리기 / 다시 하기 |
| Ctrl+X / Ctrl+C / Ctrl+V | 잘라내기 / 복사 / 붙여넣기 |
| Ctrl+A | 모두 선택 |

**파일과 보기**

| 단축키 | 하는 일 |
|---|---|
| Ctrl+N / Ctrl+O / Ctrl+S | 새 문서 / 열기 / 저장 |
| Ctrl+Shift+S | 다른 이름으로 저장 |
| Ctrl+W | 탭 닫기 |
| Ctrl+Shift+T | 닫은 탭 다시 열기 |
| Ctrl+Tab / Ctrl+Shift+Tab | 다음 탭 / 이전 탭 |
| Alt+Z | 자동 줄바꿈 |
| Ctrl+휠, Ctrl++ / Ctrl+- | 글자 크기 |
| Ctrl+0 | 원래 글자 크기 |
| F1 | 단축키 보기 |
| Alt+F4 | 끝내기 |

---

## 시스템 요구 사항

| 항목 | 내용 |
|---|---|
| 운영체제 | 64비트 윈도우 10, 11 (32비트 윈도우와 윈도우 10보다 낮은 버전에는 설치되지 않습니다) |
| 권한 | 관리자 권한 없이 설치되고 실행됩니다. |
| 디스크 | 설치에 약 7MB. 큰 파일을 저장할 때는 그 파일 크기만큼 빈 공간, 찾기 색인에는 파일 크기의 약 2%가 더 필요합니다. |
| 인터넷 | 필요 없습니다. |

자동 시험은 Windows Server 2025에서 했고, 일반 윈도우 10과 11 컴퓨터에서는 아직 확인하지 못했습니다. 시험판이라 중요한 파일은 사본을 남겨 두고 쓰세요.

---

## 설치와 제거

### 설치 (설치판)

1. `VARAEDIT-<버전>-setup.exe` 를 실행합니다. 처음에 윈도우 경고가 나오면 아래 [설치할 때 파란 경고 화면이 나옵니다](#설치할-때-파란-경고-화면이-나옵니다)를 보세요.
2. 설치 위치는 기본으로 `%LOCALAPPDATA%\Programs\VARA EDIT` 입니다. 바탕 화면 바로 가기는 고를 수 있습니다(기본은 만들지 않음).
3. 설치가 끝나면 탐색기에서 파일을 오른쪽 단추로 누르고 [VARA EDIT로 열기]를 고르거나, 창에 파일을 끌어다 놓습니다.

- 설치판은 시작 메뉴 바로 가기, 탐색기 오른쪽 단추 메뉴, 「연결 프로그램」 목록에 VARA EDIT를 더합니다. **기본 앱은 바꾸지 않습니다.**
- 새 버전은 같은 설치 파일을 실행해 덮어 설치합니다. 프로그램이 스스로 업데이트를 확인하지 않습니다.

### 제거

- 윈도우 설정 > 앱 > 설치된 앱에서 「VARA EDIT」를 제거하거나, 설치 폴더의 `제거.exe` 를 실행합니다.
- 제거해도 저장하지 않은 글과 설정이 들어 있는 `%LOCALAPPDATA%\VARA EDIT` 폴더는 남겨 둡니다. 완전히 지우려면 이 폴더를 직접 지우세요.
- 무설치판은 압축을 푼 폴더를 지우면 됩니다. `%LOCALAPPDATA%\VARA EDIT` 폴더는 위와 같이 남습니다.

---

## 설치할 때 파란 경고 화면이 나옵니다

아직 코드 서명(만든 곳을 윈도우에 증명하는 인증서)을 하지 않아서, 윈도우(SmartScreen)가 처음 보는 프로그램으로 보고 실행을 한 번 막습니다. 아래 순서로 누르면 설치됩니다.

1. ‘Windows의 PC 보호’ 화면이 뜨면 글 아래의 **추가 정보**(More info)를 누릅니다.
2. 앱 이름이 `VARAEDIT-<버전>-setup.exe` 인지 보고 **실행**(Run anyway)을 누릅니다. 서명이 없어서 게시자는 ‘알 수 없는 게시자’로 나옵니다.

이 저장소나 https://edit.vara.co.kr 에서 받은 파일인지, 릴리스 본문의 SHA-256 값과 같은지 확인한 뒤 실행하세요. 실제 화면은 https://edit.vara.co.kr/#install 에서 볼 수 있습니다(영문 윈도우에서 찍은 화면이며, 한글 윈도우에서는 같은 자리에 한글로 나옵니다).

---

## 자주 묻는 질문

**설치할 때 경고가 나오면 어떻게 하나요?**
아직 코드 서명을 하지 않아 윈도우가 ‘Windows의 PC 보호’ 화면을 띄울 수 있습니다. 공식 경로에서 받은 파일이라면 [추가 정보]를 누른 뒤 [실행]을 누르세요. SHA-256 값으로 파일이 바뀌지 않았는지 확인할 수 있습니다.

**큰 파일을 열면 메모리를 얼마나 쓰나요?**
파일을 통째로 읽지 않고 화면에 보이는 곳만 읽습니다. 자체 시험에서 5GB 로그를 연 뒤 29MB를 썼습니다. 64MB 이하 파일과 UTF-16 파일은 통째로 메모리에 올립니다.

**큰 파일을 고쳐서 저장할 수 있나요?**
됩니다. 고친 곳만 기억하다가, 저장할 때 새 파일을 다 쓴 뒤 원래 파일과 바꿉니다. 그래서 파일 크기만큼 빈 공간이 필요하고, 도중에 꺼져도 원래 파일은 그대로입니다. 자체 시험에서 5GB 저장에 43.5초가 걸렸습니다. 64MB가 넘는 파일은 저장하는 동안 고칠 수 없고, 저장하면 되돌리기 기록이 비워집니다.

**찾기는 얼마나 걸리나요?**
큰 파일은 처음 열 때 뒤에서 색인을 만들어, 요청 번호처럼 드문 말은 파일을 다 읽지 않고 찾습니다. 100GB 로그에서 번호 한 건을 찾는 데 1.82초가 걸렸습니다(맥미니(10코어, 메모리 16GB), 외장 SSD에서 엔진만 잰 값). ERROR처럼 파일 곳곳에 있는 말과 6자가 안 되는 숫자는 전체를 읽어야 해서, 같은 시험에서 54.7초가 걸렸습니다.

**EUC-KR(CP949) 파일이 깨지지 않나요?**
인코딩을 스스로 알아보고, 다른 인코딩으로 바꾸지 않은 채 그대로 고칩니다. 고치지 않은 부분은 바이트까지 원본 그대로 저장됩니다. 저장할 인코딩에 없는 글자를 치면 물음표로 바꾸지 않고 알려 줍니다.

**글이 인터넷으로 전송되나요?**
아니요. 프로그램이 인터넷에 연결하지 않습니다. 업데이트 확인도, 사용 통계도, 광고도 없습니다.

**어떤 컴퓨터에서 쓸 수 있나요?**
64비트 윈도우 10과 11용이며 관리자 권한 없이 설치됩니다. 자동 시험은 Windows Server 2025에서 했고, 일반 윈도우 10과 11 컴퓨터에서는 아직 확인하지 못했습니다. 시험판이라 중요한 파일은 사본을 남겨 두고 쓰세요.

**무료인가요? 회사에서 써도 되나요?**
네. 집에서도 회사에서도 무료로 쓸 수 있습니다. 프로그램 안에 광고가 없고, 다른 프로그램을 함께 설치하지도 않습니다. 지금은 시험판이라 중요한 파일은 원본을 남겨 두고 쓰세요.

**메모장에서 안 열리는 큰 로그 파일도 열리나요?**
열립니다. 파일을 통째로 읽지 않고 보이는 곳만 읽기 때문입니다. 자세한 방법은 [메모장에서 안 열리는 대용량 로그 파일 여는 법](https://edit.vara.co.kr/guides/open-large-log-file/)에 있습니다.

**늘어나는 로그를 실시간으로 볼 수 있나요?**
[보기 > 파일 끝 따라가기]를 켜면 파일에 줄이 더해질 때마다 끝을 따라갑니다.

**구문 강조가 되나요?**
0.1.6부터 됩니다. 많이 쓰는 프로그래밍 언어와 JSON, YAML, INI, HTML, XML, 마크다운, 로그 파일에 색을 입힙니다.

**사용법을 더 보고 싶어요.**
- [메모장에서 안 열리는 대용량 로그 파일 여는 법](https://edit.vara.co.kr/guides/open-large-log-file/)
- [EUC-KR(CP949) 파일을 깨지지 않게 열고 고치는 법](https://edit.vara.co.kr/guides/edit-euc-kr-cp949/)
- [여러 줄을 한꺼번에 고치는 법: 열 편집과 여러 커서](https://edit.vara.co.kr/guides/column-edit-multi-cursor/)

---

## 버전 기록

| 버전 | 날짜 | 요약 |
|---|---|---|
| [0.4.8](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.8) | 2027-01-01 | 256MB 가 넘는 JSON 도 경로 = 값으로 펴기 |
| [0.4.7](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.7) | 2027-01-01 | 256MB 가 넘는 JSON 도 키를 이름순으로 정렬 |
| [0.4.6](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.6) | 2027-01-01 | 큰 문서의 글자 수 세기가 빨라짐 |
| [0.4.5](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.5) | 2027-01-01 | 1GB 가 넘는 표를 모두 고른 뒤에도 칸 명령이 됨 |
| [0.4.4](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.4) | 2027-01-01 | 1GB 가 넘는 문서에서도 줄 섞기 |
| [0.4.3](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.3) | 2027-01-01 | 1GB 넘는 문서를 모두 고른 뒤에도 정렬·줄 정리가 됨 |
| [0.4.2](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.2) | 2027-01-01 | 큰 파일의 확인값 계산이 빨라짐 |
| [0.4.1](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.1) | 2027-01-01 | 큰 줄 묶음을 표로 모으기가 빨라짐 |
| [0.4.0](https://github.com/varasoft-official/vara-edit/releases/tag/v0.4.0) | 2027-01-01 | 큰 JSON 을 표로 바꾸기, 큰 표의 빈칸 지우기가 빨라짐 |
| [0.3.99](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.99) | 2027-01-01 | 큰 문서에서 날짜 표기 바꾸기 |
| [0.3.98](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.98) | 2027-01-01 | 큰 표를 JSON·SQL·줄 묶음으로 바꾸기가 빨라짐 |
| [0.3.97](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.97) | 2027-01-01 | 한글 금액으로 바꿀 때 날짜는 그대로 |
| [0.3.96](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.96) | 2027-01-01 | 큰 문서에서 HTML 글자·요일·면적·한글 금액 바꾸기 |
| [0.3.95](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.95) | 2026-12-31 | 큰 「칸 이름: 값」 줄 묶음을 표로 모으기 |
| [0.3.94](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.94) | 2026-12-31 | 큰 표를 「칸 이름: 값」 꼴로 펴기 |
| [0.3.93](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.93) | 2026-12-31 | 큰 표를 같은 값끼리 묶어 합계 |
| [0.3.92](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.92) | 2026-12-31 | 큰 표에 합계 줄 붙이기 |
| [0.3.91](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.91) | 2026-12-31 | 큰 표 ↔ JSON, 큰 표의 순번 칸 넣기, 표 읽기 고속화 |
| [0.3.90](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.90) | 2026-12-31 | 큰 표를 SQL INSERT 문으로, 큰 표의 빈칸·빈 줄 정리 |
| [0.3.89](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.89) | 2026-12-31 | 큰 문서끼리 비교하기, 큰 문서에서 뽑기·바꾸기·글자 수 세기 |
| [0.3.87](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.87) | 2026-12-31 | 1GB 가 넘는 UTF-16 파일 열기, 큰 XML 다루기, 큰 글의 괄호 짝 검사 |
| [0.3.86](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.86) | 2026-12-31 | 큰 파일의 인코딩 바꾸기와 개인정보 가리기, 큰 표 다루기 |
| [0.3.85](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.85) | 2026-12-31 | 큰 JSON 펴기, 메모리가 모자랄 때 더 안전하게 |
| [0.3.84](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.84) | 2026-12-31 | 큰 로그에서 같은 줄 세기, 큰 표에서 값마다 줄 수 세기 |
| [0.3.83](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.83) | 2026-12-31 | 큰 표 파일의 칸 정렬·칸 지우기·칸 통계, CP949 문서의 글 붙이기 고침 |
| [0.3.82](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.82) | 2026-12-31 | 큰 로그에서 찾은 줄만 뽑아내기 |
| [0.3.81](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.81) | 2026-12-31 | 큰 문서의 정렬을 여섯 가지 모두 |
| [0.3.80](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.80) | 2026-12-31 | 1GB 가 넘는 문서도 줄을 정렬합니다 |
| [0.3.79](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.79) | 2026-12-31 | 1GB 가 넘는 문서도 겹친 줄을 지웁니다 |
| [0.3.78](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.78) | 2026-12-31 | 여러 줄에 걸친 정규식을 큰 파일에서 놓치던 것을 고쳤습니다 |
| [0.3.77](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.77) | 2026-12-31 | 1GB 가 넘는 문서도 빈 줄을 지웁니다 |
| [0.3.76](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.76) | 2026-12-31 | 1GB 가 넘는 문서도 줄 끝의 빈칸을 지웁니다 |
| [0.3.75](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.75) | 2026-12-31 | 1GB 가 넘는 문서도 줄바꿈을 바꿉니다 |
| [0.3.74](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.74) | 2026-12-31 | 바꿀 곳이 500만 곳을 넘어도 모두 바꿉니다 |
| [0.3.73](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.73) | 2026-12-31 | 화면 읽기 프로그램이 찾은 결과 목록을 읽습니다 |
| [0.3.72](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.72) | 2026-12-31 | 화면 읽기 프로그램에 탭과 찾기 줄을 알립니다 |
| [0.3.71](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.71) | 2026-12-30 | 화면 읽기 프로그램에 글과 커서를 알립니다 |
| [0.3.70](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.70) | 2026-12-30 | 이미 쓴 글자를 한자로 바꿉니다 |
| [0.3.69](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.69) | 2026-12-29 | 문서를 인쇄할 수 있습니다 |
| [0.3.68](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.68) | 2026-12-29 | 윈도우의 고대비와 커서 설정을 따릅니다 |
| [0.3.67](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.67) | 2026-12-29 | 인코딩을 바꾼 뒤 되돌려도 글이 사라지지 않습니다 |
| [0.3.66](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.66) | 2026-12-29 | 큰 XML·SQL 을 바꿀 때 화면이 멈추지 않습니다 |
| [0.3.65](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.65) | 2026-12-29 | 큰 문서에서도 개인정보와 잘못 적은 날짜를 찾습니다 |
| [0.3.64](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.64) | 2026-12-29 | 끊긴 네트워크에 저장하거나 열 때도 멈추지 않습니다 |
| [0.3.63](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.63) | 2026-12-29 | 끊긴 네트워크 드라이브가 있어도 바로 열립니다 |
| [0.3.62](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.62) | 2026-12-29 | 커서 수천 개로 오래 고쳐도 가볍습니다 |
| [0.3.61](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.61) | 2026-12-29 | 책갈피가 아주 많아도 가볍게 고칩니다 |
| [0.3.60](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.60) | 2026-12-29 | .bak 파일을 남기지 못하면 알려 줍니다 |
| [0.3.59](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.59) | 2026-12-29 | 다른 프로그램이 바꾼 큰 파일을 바르게 알아챕니다 |
| [0.3.58](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.58) | 2026-12-29 | 여러 파일에서 찾을 때 열지 못한 파일을 알려 줍니다 |
| [0.3.57](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.57) | 2026-12-29 | 오래 켜 두고 써도 메모리가 덜 쌓입니다 |
| [0.3.56](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.56) | 2026-12-29 | 컴퓨터가 갑자기 꺼져도 저장하지 않은 글을 더 확실히 지킵니다 |
| [0.3.55](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.55) | 2026-12-29 | 다른 프로그램이 인코딩을 바꾼 파일도 바르게 다시 읽습니다 |
| [0.3.54](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.54) | 2026-12-29 | 깨진 곳이 있는 UTF-16 파일도 원래 내용대로 저장합니다 |
| [0.3.53](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.53) | 2026-12-29 | 깨진 글자가 섞인 글에서도 전자우편·주소를 뽑습니다 |
| [0.3.52](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.52) | 2026-12-29 | 글을 바꿀 때 깨진 글자의 원래 내용을 지킵니다 |
| [0.3.51](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.51) | 2026-12-29 | 같은 낱말 모두 고르기에서 화면이 멈추지 않습니다 |
| [0.3.50](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.50) | 2026-12-28 | 커서를 옮기고 화면을 넘길 때 더 가볍습니다 |
| [0.3.49](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.49) | 2026-12-28 | 큰 문서의 대소문자를 더 빨리, 메모리를 덜 쓰고 바꿉니다 |
| [0.3.48](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.48) | 2026-12-28 | 줄바꿈이 없는 긴 파일을 더 빨리 넘깁니다 |
| [0.3.47](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.47) | 2026-12-28 | 큰 문서를 여러 번 고쳐도 메모리가 쌓이지 않습니다 |
| [0.3.46](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.46) | 2026-12-28 | 모두 바꾸기와 저장이 메모리를 덜 씁니다 |
| [0.3.45](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.45) | 2026-12-28 | 아주 긴 한 줄에서 커서가 많을 때 멈추지 않습니다 |
| [0.3.44](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.44) | 2026-12-28 | 커서가 아주 많을 때의 움직임이 빨라졌습니다 |
| [0.3.43](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.43) | 2026-12-28 | 여러 곳을 고친 큰 파일이 빨라졌습니다 |
| [0.3.42](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.42) | 2026-12-28 | 설치·제거 화면의 글을 다듬었습니다 |
| [0.3.41](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.41) | 2026-12-28 | 정규식 모두 바꾸기도 빨라졌습니다 |
| [0.3.40](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.40) | 2026-12-28 | 모두 바꾸기가 훨씬 빨라졌습니다 |
| [0.3.39](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.39) | 2026-12-28 | 열어 둔 파일이 지워지면 알립니다 |
| [0.3.38](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.38) | 2026-12-28 | 파일 오류를 쉬운 말로 알립니다 |
| [0.3.37](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.37) | 2026-12-28 | 창 제목에 파일 이름이 먼저 나옵니다 |
| [0.3.36](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.36) | 2026-12-28 | 설치·제거를 다듬었습니다 |
| [0.3.35](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.35) | 2026-12-28 | 큰 UTF-16 파일이 빨리 열립니다 |
| [0.3.34](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.34) | 2026-12-28 | 큰 범위를 바꿀 때 화면이 멈추지 않습니다 (한도 64MB → 256MB) |
| [0.3.33](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.33) | 2026-12-28 | 큰 JSON 펴기가 빨라지고, 낮은 화면에서 단축키 창이 잘리지 않습니다 |
| [0.3.32](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.32) | 2026-12-28 | XML 한 줄로: 낱말 사이 빈칸을 지킵니다 |
| [0.3.31](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.31) | 2026-12-28 | JSON 의 빠진 쉼표를 알려 줍니다 |
| [0.3.30](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.30) | 2026-12-28 | JSON 을 줄마다 경로 = 값으로 펴기 |
| [0.3.29](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.29) | 2026-12-28 | 한글을 유니코드 이스케이프로 바꾸기·풀기 |
| [0.3.28](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.28) | 2026-12-28 | HTML 태그 걷어 내고 글만 남기기 |
| [0.3.27](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.27) | 2026-12-28 | URL 의 쿼리 문자열 펴기·다시 잇기 |
| [0.3.26](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.26) | 2026-12-28 | JWT 토큰 풀어 보기 |
| [0.3.25](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.25) | 2026-12-28 | 번호 다시 매기기 명령 하나로 합침 |
| [0.3.24](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.24) | 2026-12-28 | 마크다운 표시 걷어 내기 |
| [0.3.23](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.23) | 2026-12-28 | 번호 목록의 번호 다시 매기기 |
| [0.3.22](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.22) | 2026-12-28 | 제목으로 목차 만들기 |
| [0.3.21](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.21) | 2026-12-28 | 마크다운 표 가지런히 맞추기 |
| [0.3.20](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.20) | 2026-12-28 | 마크다운 메뉴와 제목 수준 바꾸기 |
| [0.3.19](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.19) | 2026-12-28 | 할 일 목록으로 만들기·끝냄 표시 |
| [0.3.18](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.18) | 2026-12-28 | 코드 울타리로 감싸기·풀기 |
| [0.3.17](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.17) | 2026-12-28 | 줄 앞에 인용 기호 붙이기·떼기 |
| [0.3.16](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.16) | 2026-12-28 | 붙여 넣은 코드·명령 한 번에 다듬기 |
| [0.3.15](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.15) | 2026-12-28 | 긴 줄표·빼기 기호를 붙임표로 |
| [0.3.14](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.14) | 2026-12-28 | 줄 끝에 남는 빈 칸 지우기 |
| [0.3.13](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.13) | 2026-12-27 | 칸이 모두 빈 줄 지우기 |
| [0.3.12](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.12) | 2026-12-27 | 둥근 따옴표를 곧은 따옴표로 |
| [0.3.11](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.11) | 2026-12-27 | 칸마다 앞뒤 빈칸 지우기 |
| [0.3.10](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.10) | 2026-12-27 | 칸이 모자란 줄을 빈 칸으로 채우기 |
| [0.3.9](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.9) | 2026-12-27 | 보이지 않는 글자 지우기 |
| [0.3.8](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.8) | 2026-12-27 | 보이지 않는 글자 찾기 |
| [0.3.7](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.7) | 2026-12-27 | 칸 수가 다른 표의 줄 찾기 |
| [0.3.6](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.6) | 2026-12-27 | 겹쳐 쓴 낱말 찾기 |
| [0.3.5](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.5) | 2026-12-27 | 줄마다 앞뒤에 글 붙이기 |
| [0.3.4](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.4) | 2026-12-27 | 전화번호만 뽑아 한 줄에 하나씩 |
| [0.3.3](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.3) | 2026-12-27 | 짝이 안 맞는 괄호 찾기 |
| [0.3.2](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.2) | 2026-12-27 | 줄 앞에 번호 붙이기 |
| [0.3.1](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.1) | 2026-12-27 | 표 맨 앞에 순번 칸 넣기 |
| [0.3.0](https://github.com/varasoft-official/vara-edit/releases/tag/v0.3.0) | 2026-12-27 | 「칸 이름: 값」 묶음을 표로 모으기 |
| [0.2.99](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.99) | 2026-12-27 | 표를 줄마다 「칸 이름: 값」 꼴로 펴기 |
| [0.2.98](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.98) | 2026-12-27 | 잘못 적은 날짜 찾기 |
| [0.2.97](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.97) | 2026-12-27 | 줄 앞의 번호·글머리 기호 떼기 |
| [0.2.96](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.96) | 2026-12-27 | 메일 주소·웹 주소만 뽑기 |
| [0.2.95](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.95) | 2026-12-27 | 표를 HTML 표로 |
| [0.2.94](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.94) | 2026-12-27 | 표를 SQL INSERT 문으로 |
| [0.2.93](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.93) | 2026-12-27 | 첫 칸이 같은 줄끼리 묶어 합계 내기 |
| [0.2.92](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.92) | 2026-12-27 | 표의 앞쪽 빈 칸을 위 줄 값으로 채우기 |
| [0.2.91](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.91) | 2026-12-27 | 날짜 사이를 몇 년 몇 개월 며칠로 |
| [0.2.90](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.90) | 2026-12-27 | 빈칸으로 나란히 놓인 글을 탭 표로 |
| [0.2.89](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.89) | 2026-12-27 | 표에 합계 줄 붙이기 |
| [0.2.88](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.88) | 2026-12-27 | 표의 가로·세로 뒤집기 |
| [0.2.87](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.87) | 2026-12-27 | 몇 줄씩 묶어 한 줄로 |
| [0.2.86](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.86) | 2026-12-27 | 표의 칸 폭 맞춰 나란히 놓기 |
| [0.2.85](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.85) | 2026-12-27 | 번호 목록 다시 매기기 |
| [0.2.84](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.84) | 2026-12-27 | 고른 시간의 합계와 차이 |
| [0.2.83](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.83) | 2026-12-27 | 잘못 적은 사업자등록번호 찾기 |
| [0.2.82](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.82) | 2026-12-27 | 면적 평 ↔ ㎡ 바꾸기 |
| [0.2.81](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.81) | 2026-12-27 | 고른 숫자마다 같은 셈 하기 |
| [0.2.80](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.80) | 2026-12-27 | 부가세 계산 |
| [0.2.79](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.79) | 2026-12-27 | 날짜를 평일 수만큼 옮기기 |
| [0.2.78](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.78) | 2026-12-27 | 고른 숫자의 차이·증감률·평균 |
| [0.2.77](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.77) | 2026-12-27 | 날수 세기에 평일 수 |
| [0.2.76](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.76) | 2026-12-27 | 날짜에 날수 더하기·빼기 |
| [0.2.75](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.75) | 2026-12-27 | 숫자와 한글 금액이 다른 곳 찾기 |
| [0.2.74](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.74) | 2026-12-27 | 한글 금액을 숫자로 |
| [0.2.73](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.73) | 2026-12-27 | 날짜 사이의 날수 세기 (D-day) |
| [0.2.72](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.72) | 2026-12-27 | 날짜에 요일 붙이기·바로잡기 |
| [0.2.71](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.71) | 2026-12-27 | 전화번호·사업자등록번호에 붙임표 넣기 |
| [0.2.70](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.70) | 2026-12-27 | 표의 구분자 바꾸기 (쉼표 ↔ 탭) |
| [0.2.69](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.69) | 2026-12-27 | 표 다루기 메뉴, 칸의 값마다 줄 수 세기 |
| [0.2.68](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.68) | 2026-12-27 | 표에서 한 칸의 값이 같은 줄 지우기 |
| [0.2.67](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.67) | 2026-12-26 | 표 파일의 칸 지우기·옮기기 |
| [0.2.66](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.66) | 2026-12-26 | 개인정보로 보이는 곳 찾기 |
| [0.2.65](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.65) | 2026-12-26 | 공문 항목 기호 붙이기 |
| [0.2.64](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.64) | 2026-12-26 | 고른 글의 글자 수·바이트 수 |
| [0.2.63](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.63) | 2026-12-26 | 메뉴 정리 |
| [0.2.62](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.62) | 2026-12-26 | 날짜 표기 바꾸기 |
| [0.2.61](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.61) | 2026-12-26 | 숫자를 한글 금액으로 |
| [0.2.60](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.60) | 2026-12-26 | 개인정보 가리기 |
| [0.2.59](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.59) | 2026-12-26 | 자판을 잘못 두고 친 글 바로잡기 |
| [0.2.58](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.58) | 2026-12-26 | XML 태그 짝 검사 |
| [0.2.57](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.57) | 2026-12-26 | SQL 예약어 대문자 |
| [0.2.56](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.56) | 2026-12-26 | 메뉴 정리 |
| [0.2.55](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.55) | 2026-12-26 | SQL 한 줄로 |
| [0.2.54](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.54) | 2026-12-26 | SQL 펴기 |
| [0.2.53](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.53) | 2026-12-26 | 값 목록 만들기 |
| [0.2.52](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.52) | 2026-12-26 | CSV ↔ JSON |
| [0.2.51](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.51) | 2026-12-26 | CSV ↔ 마크다운 표 |
| [0.2.50](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.50) | 2026-12-26 | 전각을 반각으로 |
| [0.2.49](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.49) | 2026-12-26 | 잇달은 빈칸을 하나로 |
| [0.2.48](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.48) | 2026-12-26 | 천 단위 쉼표 |
| [0.2.47](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.47) | 2026-12-26 | 풀어진 한글 알림 |
| [0.2.46](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.46) | 2026-12-26 | 줄 고치기 메뉴 정리 |
| [0.2.45](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.45) | 2026-12-26 | 풀어진 한글 합치기 |
| [0.2.44](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.44) | 2026-12-26 | 문단마다 한 줄로 펴기 |
| [0.2.43](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.43) | 2026-12-26 | 긴 줄 접기 |
| [0.2.42](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.42) | 2026-12-26 | JSON 키를 이름순으로 |
| [0.2.41](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.41) | 2026-12-26 | 색상 코드 바꾸기 |
| [0.2.40](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.40) | 2026-12-26 | 날짜를 유닉스 시각으로 |
| [0.2.39](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.39) | 2026-12-26 | 편집 메뉴 다시 정리 |
| [0.2.38](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.38) | 2026-12-26 | XML 한 줄로 |
| [0.2.37](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.37) | 2026-12-26 | XML 보기 좋게 펴기 |
| [0.2.36](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.36) | 2026-12-26 | 아래·위에 새 줄 넣기 |
| [0.2.35](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.35) | 2026-12-26 | = 기호 나란히 놓기 |
| [0.2.34](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.34) | 2026-12-26 | 새 UUID 넣기 |
| [0.2.33](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.33) | 2026-12-26 | 계산식을 값으로 바꾸기 |
| [0.2.32](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.32) | 2026-12-26 | 숫자 올리기·내리기 |
| [0.2.31](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.31) | 2026-12-26 | 따옴표 종류 바꾸기 |
| [0.2.30](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.30) | 2026-12-26 | 편집 메뉴 정리 |
| [0.2.29](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.29) | 2026-12-26 | 문자열 이스케이프 바꾸기 |
| [0.2.28](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.28) | 2026-12-26 | 같은 낱말 고르기: 건너뛰기 |
| [0.2.27](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.27) | 2026-12-26 | 따옴표 안도 고르기 |
| [0.2.26](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.26) | 2026-12-26 | 괄호 안 고르기: 이어 누르면 바깥으로 |
| [0.2.25](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.25) | 2026-12-26 | 괄호 안 고르기 |
| [0.2.24](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.24) | 2026-12-26 | 문서 안의 낱말로 완성 |
| [0.2.23](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.23) | 2026-12-26 | 10진수와 16진수 바꾸기 |
| [0.2.22](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.22) | 2026-12-26 | HTML 특수문자 바꾸기 |
| [0.2.21](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.21) | 2026-12-26 | 이름 표기 두 가지 더 |
| [0.2.20](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.20) | 2026-12-26 | 이름 표기 바꾸기 |
| [0.2.19](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.19) | 2026-12-26 | 고른 줄마다 줄 끝에 커서 놓기 |
| [0.2.18](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.18) | 2026-12-26 | 같은 낱말 모두 고르기: 낱말 단위로 |
| [0.2.17](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.17) | 2026-12-26 | 같은 낱말 모두 고르기 |
| [0.2.16](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.16) | 2026-12-26 | 저장할 때 메뉴 이름 다듬기 |
| [0.2.15](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.15) | 2026-12-26 | 책갈피한 줄 지우기·남기기 뒤의 커서 |
| [0.2.14](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.14) | 2026-12-26 | 책갈피한 줄만 남기기 |
| [0.2.13](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.13) | 2026-12-26 | 대소문자·빈칸을 가리지 않고 겹치는 줄 지우기 |
| [0.2.12](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.12) | 2026-12-25 | 편집 메뉴 정리 |
| [0.2.11](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.11) | 2026-12-25 | 겹치는 줄만, 한 번만 나온 줄만 남기기 |
| [0.2.10](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.10) | 2026-12-25 | 최근 파일 목록 비우기 |
| [0.2.9](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.9) | 2026-12-25 | 글 속의 숫자를 크기로 보는 정렬 |
| [0.2.8](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.8) | 2026-12-25 | 글을 사이에 넣어 줄 잇기 |
| [0.2.7](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.7) | 2026-12-25 | 저장할 때 앞의 내용 남기기 |
| [0.2.6](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.6) | 2026-12-25 | 줄마다 앞·끝의 글 지우기 |
| [0.2.5](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.5) | 2026-12-25 | 줄 작업 창이 앞서 쓴 글을 기억 |
| [0.2.4](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.4) | 2026-12-25 | 글이 나오는 곳에서 줄 나누기 |
| [0.2.3](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.3) | 2026-12-25 | 줄마다 앞·끝에 글 붙이기 |
| [0.2.2](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.2) | 2026-12-25 | 줄마다 차례 번호 붙이기 |
| [0.2.1](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.1) | 2026-12-25 | 저장을 돕는 선택 사항 둘 |
| [0.2.0](https://github.com/varasoft-official/vara-edit/releases/tag/v0.2.0) | 2026-12-25 | 남겨 둔 매크로 지우기 |
| [0.1.99](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.99) | 2026-12-25 | 매크로 여러 개 |
| [0.1.98](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.98) | 2026-12-25 | 폴더 탐색 목록 맞추기 |
| [0.1.97](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.97) | 2026-12-25 | 목록에서 없어진 파일 |
| [0.1.96](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.96) | 2026-12-25 | 창의 가장 작은 크기 |
| [0.1.95](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.95) | 2026-12-25 | 파일 빨리 열기에서 없어진 파일 |
| [0.1.94](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.94) | 2026-12-25 | 최근 파일에서 없어진 파일 |
| [0.1.93](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.93) | 2026-12-25 | 긴 알림이 잘리지 않게 |
| [0.1.92](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.92) | 2026-12-25 | 없어진 파일 알림 |
| [0.1.91](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.91) | 2026-12-25 | 읽기 전용 파일을 풀고 저장 |
| [0.1.90](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.90) | 2026-12-25 | 모두 저장 알림 다듬기 |
| [0.1.89](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.89) | 2026-12-25 | 읽기 전용 알림 다듬기 |
| [0.1.88](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.88) | 2026-12-25 | 줄 앞뒤의 빈칸 지우기 |
| [0.1.87](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.87) | 2026-12-25 | 글이 아닌 파일은 읽기 전용으로 |
| [0.1.86](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.86) | 2026-12-25 | 읽기 전용 파일 알림 |
| [0.1.85](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.85) | 2026-12-25 | 껐다 켠 뒤에도 닫은 탭 다시 열기 |
| [0.1.84](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.84) | 2026-12-25 | MD5·SHA-1 확인값 |
| [0.1.83](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.83) | 2026-12-25 | 겹친 빈 줄을 하나로 |
| [0.1.82](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.82) | 2026-12-25 | 줄 번호 감추기 |
| [0.1.81](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.81) | 2026-12-25 | 긴 알림이 잘리지 않게 |
| [0.1.80](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.80) | 2026-12-25 | 모두 저장 |
| [0.1.79](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.79) | 2026-12-25 | 이름을 바꾸면 폴더 탐색도 새 이름으로 |
| [0.1.78](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.78) | 2026-12-25 | 「파일 이름 바꾸기」 창의 취소 단추 |
| [0.1.77](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.77) | 2026-12-25 | 파일 이름 바꾸기, SHA-256 값 견주기 |
| [0.1.76](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.76) | 2026-12-25 | 책갈피한 줄 지우기를 되돌릴 때 |
| [0.1.75](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.75) | 2026-12-25 | 저장할 때 줄 끝의 빈칸 지우기 |
| [0.1.74](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.74) | 2026-12-25 | 다시 열면 보던 자리로 |
| [0.1.73](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.73) | 2026-12-25 | 줄 길이순 정렬, 줄 섞기 |
| [0.1.72](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.72) | 2026-12-25 | SHA-256 확인값 |
| [0.1.71](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.71) | 2026-12-25 | 통계 복사, 매크로 유지 |
| [0.1.70](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.70) | 2026-12-25 | 탭 고정 |
| [0.1.69](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.69) | 2026-12-25 | 큰 파일에서 찾기 줄을 연 채 고칠 때 |
| [0.1.68](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.68) | 2026-12-25 | 찾은 줄에 책갈피, 책갈피한 줄 복사·지우기 |
| [0.1.67](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.67) | 2026-12-25 | 큰 파일 비교 |
| [0.1.66](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.66) | 2026-12-25 | 비교 결과에서 원래 줄로 가기 |
| [0.1.65](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.65) | 2026-12-25 | 매크로 실행을 한 번에 되돌리기 |
| [0.1.64](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.64) | 2026-12-25 | 16진수로 보기 |
| [0.1.63](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.63) | 2026-12-25 | 매크로: 한 번 한 일을 기록해 되풀이 |
| [0.1.62](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.62) | 2026-12-25 | 고른 글 바꾸기: Base64, URL 인코딩, 유닉스 시각 |
| [0.1.61](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.61) | 2026-12-25 | 표 파일의 칸 통계 |
| [0.1.60](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.60) | 2026-12-25 | 표 파일을 칸 기준으로 정렬 |
| [0.1.59](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.59) | 2026-12-25 | 감싸기와 세로 안내선 |
| [0.1.58](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.58) | 2026-12-25 | 비교 결과 둘러보기 |
| [0.1.57](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.57) | 2026-12-25 | 저장된 내용과 비교 |
| [0.1.56](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.56) | 2026-12-25 | 두 파일 비교 |
| [0.1.55](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.55) | 2026-12-24 | 이전 자리로 돌아가기 |
| [0.1.54](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.54) | 2026-12-24 | 단축키 창 |
| [0.1.53](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.53) | 2026-12-24 | 찾기 줄 다듬기 |
| [0.1.52](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.52) | 2026-12-24 | 스크롤 막대의 찾은 자리 표시 |
| [0.1.51](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.51) | 2026-12-24 | 스크롤 막대의 책갈피 표시 |
| [0.1.50](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.50) | 2026-12-24 | 파일 정보 |
| [0.1.49](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.49) | 2026-12-24 | 찾기 줄의 말풍선 |
| [0.1.48](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.48) | 2026-12-24 | 머리 줄을 눌러 맨 위로 |
| [0.1.47](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.47) | 2026-12-24 | 빈 문서에서 최근 파일 열기 |
| [0.1.46](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.46) | 2026-12-24 | 표 파일의 머리 줄 고정 |
| [0.1.45](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.45) | 2026-12-24 | 표 파일의 칸 이름 |
| [0.1.44](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.44) | 2026-12-24 | 말풍선 |
| [0.1.43](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.43) | 2026-12-24 | 오른쪽 탭 닫기 |
| [0.1.42](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.42) | 2026-12-24 | 빈 문서의 글쇠 안내 |
| [0.1.41](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.41) | 2026-12-24 | 들여쓰기 안내선 |
| [0.1.40](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.40) | 2026-12-24 | 바꿀 말도 기록 |
| [0.1.39](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.39) | 2026-12-24 | 줄로 가기 창 다듬기 |
| [0.1.38](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.38) | 2026-12-24 | 파일 빨리 열기 (Ctrl+P) |
| [0.1.37](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.37) | 2026-12-24 | 제목 줄도 같은 색으로 (윈도우 11) |
| [0.1.36](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.36) | 2026-12-24 | 탭 끌어 옮기기, 새 글꼴 고르기 창 |
| [0.1.35](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.35) | 2026-12-24 | 찾은 결과와 찾기 줄이 겹치던 것 고침 |
| [0.1.34](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.34) | 2026-12-24 | 폴더 탐색·찾은 결과의 스크롤 막대도 같은 모양으로 |
| [0.1.33](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.33) | 2026-12-24 | 명령 찾기 (Ctrl+Shift+P) |
| [0.1.32](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.32) | 2026-12-24 | 상태 줄 진행 띠와 올림 표시 |
| [0.1.31](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.31) | 2026-12-24 | 알림·확인 창을 화면과 같은 모양으로 |
| [0.1.30](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.30) | 2026-12-24 | 펼침 메뉴를 새로 그림 |
| [0.1.29](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.29) | 2026-12-24 | 폴더 탐색의 고른 줄 색, 사이트 그림 교체 |
| [0.1.28](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.28) | 2026-12-24 | 탭 줄을 새로 그림 |
| [0.1.27](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.27) | 2026-12-24 | 화면을 새로 그림: 단추·입력 칸·메뉴 줄·스크롤 막대 |
| [0.1.26](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.26) | 2026-12-24 | 바꾸기 범위를 줄 번호 옆 띠로 표시 |
| [0.1.25](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.25) | 2026-12-24 | 고른 범위 안에서만 모두 바꾸기 |
| [0.1.24](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.24) | 2026-12-24 | Ctrl+F3 고른 말 바로 찾기 |
| [0.1.23](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.23) | 2026-12-24 | 찾기에서 지금 몇 번째 결과인지 보이기 |
| [0.1.22](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.22) | 2026-12-24 | 커서마다 번호 채우기 |
| [0.1.21](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.21) | 2026-12-24 | 겹치는 줄 세기 |
| [0.1.20](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.20) | 2026-12-24 | 어두운 화면의 체크 칸 다듬음 |
| [0.1.19](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.19) | 2026-12-24 | 긴 한 줄짜리 파일의 줄바꿈 방식 판정 고침 |
| [0.1.18](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.18) | 2026-12-24 | 줄로 가기에 비율(50%)과 앞뒤 이동(+N·-N) |
| [0.1.17](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.17) | 2026-12-24 | 찾기 기록: 찾기 칸에서 위·아래 화살표 |
| [0.1.16](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.16) | 2026-12-24 | 어두운 화면에서 대화상자도 어둡게 |
| [0.1.15](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.15) | 2026-12-24 | 어두운 화면에서 찾기 줄도 화면 색으로 |
| [0.1.14](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.14) | 2026-12-24 | CSV 칸마다 색 구분, 열 번호 |
| [0.1.13](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.13) | 2026-12-24 | JSON 펴기·한 줄로, 낱말 첫 글자만 대문자 |
| [0.1.12](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.12) | 2026-12-24 | 읽기 전용, 전체 화면, 항상 위에, 고른 숫자 합계 |
| [0.1.11](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.11) | 2026-12-24 | 찾은 줄만 남기기, 찾은 줄 지우기 |
| [0.1.10](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.10) | 2026-12-24 | 고른 범위를 파일로 저장, 줄 범위 고르기 |
| [0.1.9](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.9) | 2026-12-24 | 책갈피를 세션에 남김, 날짜와 시각 넣기, 고른 줄 수 표시 |
| [0.1.8](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.8) | 2026-12-24 | 같은 낱말 표시, 줄 잇기, 들여쓰기 탭·빈칸 바꾸기 |
| [0.1.7](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.7) | 2026-12-24 | 주석 켜고 끄기, 짝 괄호 표시와 이동, 빈칸과 탭 보이기 |
| [0.1.6](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.6) | 2026-12-24 | 구문 강조(코드·설정 파일·HTML·마크다운·로그) |
| [0.1.5](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.5) | 2026-12-24 | 여러 파일에서 바꾸기, 찾은 줄 모아 보기, 책갈피, 로고 색 화면 |
| [0.1.4](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.4) | 2026-12-24 | 여러 파일에서 찾기, 폴더 탐색, 줄 정렬과 겹치는 줄 지우기, 대문자·소문자 바꾸기 |
| [0.1.3](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.3) | 2026-12-24 | 입력, 쪽 넘김, 저장이 빨라짐. 저장한 직후 원래 파일을 잠깐 남겨 두는 방식으로 바뀜 |
| [0.1.2](https://github.com/varasoft-official/vara-edit/releases/tag/v0.1.2) | 2026-12-23 | 첫 공개 버전. 한글 고정폭 글꼴 D2Coding을 함께 넣어 한글 글자 사이가 벌어져 보이던 문제를 고침 |
| 0.1.1 | 2026-12-23 | 공개 전 내부 버전. 큰 파일 찾기 색인, 치는 동안 찾기, 최근 파일, 닫은 탭 다시 열기, 화면 결함 수정 |
| 0.1.0 | 2026-12-23 | 공개 전 내부 버전. 첫 윈도우 화면: 탭, 열 편집과 여러 커서, 찾기와 바꾸기, 한글 조합 입력, 로그 따라가기, 저장 안 한 내용 유지 |

---

## 사용 조건

VARA EDIT는 무료로 쓸 수 있으나 저작권은 주식회사 바라소프트에 있으며, 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.

- 이 저장소에는 설치 파일만 있습니다. 소스 코드는 공개하지 않습니다.
- 프로그램에 쓰인 공개 소프트웨어 라이브러리의 이름과 라이선스는 설치 폴더(무설치판은 압축 파일 안)의 `라이선스.txt` 에 있습니다.
- 시험판이므로 중요한 파일은 사본을 남겨 두고 쓰세요.

### 함께 들어 있는 글꼴

| 항목 | 내용 |
|---|---|
| 글꼴 | D2Coding 1.3.2 (`D2Coding.ttf`, 0.1.2부터 동봉) |
| 저작권 | Copyright (c) 2015, NAVER Corporation, 예약 글꼴 이름 D2Coding |
| 라이선스 | SIL Open Font License 1.1 |
| 출처 | https://github.com/naver/d2codingfont |

D2Coding은 VARA EDIT의 라이선스가 아니라 SIL Open Font License 1.1에 따라 배포합니다. 라이선스 전문은 `라이선스.txt` 에 들어 있습니다.

---

## 문의

- 이메일: support@vara.co.kr
- 홈페이지: https://edit.vara.co.kr
- 회사: 주식회사 바라소프트 https://vara.co.kr

바라소프트의 다른 무료 윈도우 프로그램: [VARA ZIP](https://zip.vara.co.kr/) (압축 프로그램), [VARA VIEW](https://view.vara.co.kr/) (이미지 뷰어)
