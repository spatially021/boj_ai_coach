
# 백준 AI 코치 (BOJ AI Coach)

solved.ac 풀이 기록을 기반으로 사용자에게 적합한 백준 문제를 추천하고, 단계별 힌트와 코드 리뷰를 제공하는 로컬 AI 코칭 프로그램입니다.

Streamlit 기반의 웹 인터페이스를 사용하며, AI 모델은 Ollama를 통해 로컬 PC에서 실행됩니다.

## 주요 기능

- **맞춤형 문제 추천** — 사용자의 풀이 기록, 난이도 및 알고리즘별 숙련도를 기반으로 문제 추천
- **단계별 힌트** — 직접 문제를 해결할 수 있도록 단계적으로 힌트 제공
- **코드 리뷰** — 작성한 코드의 논리적 오류, 구현 방식 및 개선점 분석
- **코딩 성향 분석** — 누적 풀이 코드를 기반으로 코딩 스타일 및 취약점 분석
- **GitHub 연동** — 백준허브 저장소를 통한 풀이 코드 자동 수집
- **로컬 AI 실행** — Ollama를 활용하여 외부 AI API 없이 실행
- **커스텀 추천 설정** — 원하는 난이도 및 알고리즘 태그 직접 설정

## 목차

- [다운로드](#다운로드)
- [시스템 요구 사항](#시스템-요구-사항)
- [Windows 설치 및 실행](#windows-설치-및-실행)
- [macOS 및 Linux 설치](#macos-및-linux-설치)
- [사용 방법](#사용-방법)
- [문제 해결](#문제-해결)
- [데이터 저장 및 개인정보](#데이터-저장-및-개인정보)

## 다운로드

[최신 릴리스 다운로드](https://github.com/spatially021/boj_ai_coach/releases/latest)

1. 최신 릴리스 페이지에 접속합니다.
2. `Assets`에서 `boj_ai_coach-1.0.0.zip`을 다운로드합니다.
3. 다운로드한 압축 파일을 모두 해제합니다.

> [!IMPORTANT]
> `Source code` 또는 `Code → Download ZIP`에는 배포용 실행 파일이 포함되어 있지 않습니다. 반드시 Releases의 Assets에서 다운로드하세요.

## 시스템 요구 사항

| 항목 | 요구 사항 |
| --- | --- |
| 운영체제 | Windows / macOS / Linux |
| Python | 3.10 이상 |
| AI 실행 환경 | Ollama |
| 기본 AI 모델 | qwen2.5-coder:7b |
| 인터페이스 | Streamlit |
| 인터넷 연결 | 문제 및 풀이 기록 조회 시 필요 |
| solved.ac API 키 | 문제 추천 기능 사용 시 필요 |

## Windows 설치 및 실행

### 1. Python 설치

[Python 다운로드](https://www.python.org/downloads/windows/)

Python 3.10 이상을 설치합니다.

설치 과정에서 반드시 `Add Python to PATH` 옵션을 선택하세요.

### 2. 프로그램 설치

압축을 해제한 폴더에서 다음 파일을 실행합니다.

```text
install.bat
```

설치가 완료되면 다음 메시지가 표시됩니다.

```text
Installation complete.
```

### 3. Ollama 및 AI 모델 설치

[Ollama 다운로드](https://ollama.com/download/windows)

Ollama를 설치하고 실행한 뒤, PowerShell에서 다음 명령어를 입력합니다.

```powershell
ollama pull qwen2.5-coder:7b
```

모델 설치 여부는 다음 명령어로 확인할 수 있습니다.

```powershell
ollama list
```

### 4. solved.ac API 설정

`app.py`와 같은 폴더에 위치한 `config.json` 파일을 메모장 또는 텍스트 편집기로 엽니다.

아래 두 항목을 본인의 solved.ac v4 API 인증 정보로 변경합니다.

```json
{
    "solved_client_id": "본인의 Client ID",
    "solved_client_secret": "본인의 Client Secret"
}
```

문제 추천 기능을 사용하지 않고 채팅 및 코드 리뷰만 사용하려면 두 값을 빈 문자열로 설정합니다.

```json
{
    "solved_client_id": "",
    "solved_client_secret": ""
}
```

> [!WARNING]
> 공개 배포본에 포함된 API 키는 사용하지 마세요. 반드시 본인의 API 인증 정보를 사용해야 합니다.

### 5. 프로그램 실행

Ollama가 실행 중인 상태에서 다음 파일을 더블 클릭합니다.

```text
백준AI.bat
```

브라우저가 자동으로 실행되지 않는 경우 아래 주소로 접속합니다.

**http://localhost:8501**

프로그램을 종료하려면 실행 창에서 `Ctrl + C`를 입력합니다.

이후에는 별도의 설치 과정 없이 실행 파일을 통해 프로그램을 실행할 수 있습니다.

## macOS 및 Linux 설치

Python 3.10 이상과 [Ollama](https://ollama.com/download)를 설치합니다.

`config.json` 설정을 완료하고 Ollama를 실행한 뒤, `app.py`가 위치한 폴더에서 다음 명령어를 실행합니다.

```bash
# 가상 환경 생성
python3 -m venv .venv

# 가상 환경 활성화
source .venv/bin/activate

# 의존성 설치
python -m pip install -r requirements.txt

# AI 모델 다운로드
ollama pull qwen2.5-coder:7b

# 프로그램 실행
python -m streamlit run app.py
```

설치 완료 후에는 다음 명령어만 실행하면 됩니다.

```bash
source .venv/bin/activate
python -m streamlit run app.py
```

## 사용 방법

### 계정 연동

사이드바의 **계정 연동** 메뉴에서 사용자 정보를 설정합니다.

| 설정 항목 | 설명 |
| --- | --- |
| solved.ac 아이디 | 사용자의 solved.ac 핸들 |
| GitHub 저장소 주소 | 백준허브를 통해 풀이 코드가 저장되는 공개 저장소 |

GitHub 저장소 주소는 다음 형식으로 입력합니다.

```text
사용자명/저장소명
```

GitHub 연동은 선택 사항이며, 연동하지 않아도 채팅을 통한 코드 리뷰를 사용할 수 있습니다.

설정을 완료한 뒤 **저장 · 풀이 새로고침 · 리포트 업데이트** 버튼을 누릅니다.

### 문제 추천

연동된 solved.ac 계정의 풀이 기록을 기반으로 사용자에게 적합한 문제를 추천합니다.

- 이미 해결한 문제는 추천 대상에서 제외
- 난이도별 풀이 기록 분석
- 알고리즘 태그별 풀이 기록 분석
- 사용자 수준에 적합한 문제 추천

**나에게 맞는 문제 1개 추천받기** 버튼을 누르면 추천 조건에 맞는 문제 하나를 제공합니다.

#### 커스텀 추천 설정

자동 추천 설정 대신 사용자가 직접 다음 항목을 설정할 수 있습니다.

- 추천 문제 티어 범위
- 알고리즘 태그

자동 추천 설정으로 돌아가려면 **추천 설정 다시 불러오기** 버튼을 누릅니다.

### 단계별 힌트

정답을 바로 제공하는 대신 사용자가 스스로 문제를 해결할 수 있도록 총 4단계의 힌트를 제공합니다.

| 단계 | 구분 | 제공 내용 |
| :---: | --- | --- |
| 1 | 독립 풀이 | 힌트 없이 문제 풀이 시작 |
| 2 | 관찰 유도 | 핵심 관찰을 유도하는 질문 한 가지 |
| 3 | 접근 전략 | 핵심 관찰, 접근 방법, 구현 시작점, 경계 사례 |
| 4 | 상세 풀이 | 풀이 원리, 의사코드, 예제 추적, 시간 복잡도, 실수 점검 |

**문제별 힌트 자동 조절** 기능을 활성화하면 문제 난이도와 사용자의 풀이 기록에 따라 초기 힌트 단계가 결정됩니다.

처음부터 스스로 문제를 해결하고 싶다면 자동 조절 기능을 비활성화하고 1단계로 설정하세요.

### 코드 리뷰

다음 두 가지 방법으로 코드 리뷰를 받을 수 있습니다.

#### GitHub 연동을 통한 리뷰

**가장 최근 풀이 코드 리뷰** 버튼을 누르면 연동된 GitHub 저장소에서 최근 풀이 코드를 불러와 분석합니다.

#### 채팅을 통한 리뷰

채팅창에 작성한 코드와 질문을 함께 입력합니다.

질문 예시:

```text
이 코드에서 논리적으로 잘못된 부분만 찾아줘.

정답 코드는 제공하지 말고 반례만 알려줘.

시간 복잡도와 공간 복잡도를 분석해줘.

문법적으로 잘못된 부분만 설명해줘.

현재 접근 방식을 유지하면서 개선할 부분을 알려줘.
```

GitHub 계정을 연동하지 않아도 사용할 수 있습니다.

### 코딩 성향 리포트

**내 코딩 성향 리포트 보기** 버튼을 통해 누적된 코드 분석 결과를 확인할 수 있습니다.

한 번에 최대 500개의 파일을 분석합니다.

미분석 코드가 남아 있는 경우 **저장 · 풀이 새로고침 · 리포트 업데이트** 버튼을 다시 눌러 분석을 진행할 수 있습니다.

## 문제 해결

| 증상 | 해결 방법 |
| --- | --- |
| `python` 명령어를 찾을 수 없음 | Python을 PATH에 추가하고 새 터미널에서 `python --version` 실행 |
| 실행 파일 이름이 깨짐 | `python -m streamlit run app.py` 명령어로 직접 실행 |
| 브라우저가 자동으로 열리지 않음 | 실행 창에 표시된 Local URL로 직접 접속 |
| API 키 관련 경고 발생 | `config.json`의 Client ID 및 Client Secret 확인 후 재실행 |
| 문제 추천 시 힌트가 표시되지 않음 | 현재 힌트 단계 및 백준 문제 본문 조회 가능 여부 확인 |
| AI가 응답하지 않음 | Ollama 실행 여부 및 모델 설치 상태 확인 |
| 새로운 풀이 기록이 반영되지 않음 | 풀이 새로고침 및 리포트 업데이트 실행 |

### 수동 실행

실행 파일에 문제가 발생하면 `app.py`가 있는 폴더에서 다음 명령어를 실행합니다.

```bash
python -m streamlit run app.py
```

### Ollama 모델 확인

```bash
ollama list
```

`qwen2.5-coder:7b` 모델이 존재하지 않는다면 다음 명령어를 실행합니다.

```bash
ollama pull qwen2.5-coder:7b
```

## 데이터 저장 및 개인정보

### 외부 서비스 연결

| 서비스 | 사용 목적 |
| --- | --- |
| solved.ac | 사용자 풀이 기록 및 문제 정보 조회 |
| 백준 온라인 저지 | 문제 본문 조회 |
| GitHub | 사용자 풀이 코드 조회 |
| Ollama | 로컬 AI 추론 |

AI 요청은 로컬 Ollama 서버로 전송됩니다.

```text
http://localhost:11434
```

### 로컬 저장 파일

| 파일 | 저장 내용 |
| --- | --- |
| `config.json` | 계정 정보, API 키 및 사용자 설정 |
| `coding_profile.json` | 누적 코드 분석 및 코딩 성향 기록 |

> [!CAUTION]
> `config.json`의 API 인증 정보는 암호화되지 않은 평문으로 저장됩니다.
>
> 설정 파일과 백업 파일을 공개 GitHub 저장소에 업로드하거나 개인 설정이 완료된 프로그램 폴더를 다른 사람과 공유하지 마세요.

## 기술 스택

- **Language:** Python
- **Frontend:** Streamlit
- **AI Runtime:** Ollama
- **Default LLM:** Qwen2.5-Coder 7B
- **External Services:** solved.ac, BOJ, GitHub

## 프로젝트 링크

- [GitHub Repository](https://github.com/spatially021/boj_ai_coach)
- [Releases](https://github.com/spatially021/boj_ai_coach/releases)
- [Issues](https://github.com/spatially021/boj_ai_coach/issues)

---

**BOJ AI Coach** — 정답을 대신 작성하는 AI가 아닌, 스스로 문제를 해결하는 능력을 기르기 위한 AI 코치.
