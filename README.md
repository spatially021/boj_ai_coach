# 백준 AI 코치

백준 풀이 기록을 바탕으로 다음에 풀 문제를 추천하고, 막힌 부분에 단계별 힌트를 제공합니다. 공개 GitHub 저장소를 연결하면 최근 풀이 코드도 리뷰할 수 있습니다. AI 모델은 내 PC에서 Ollama로 실행됩니다.

**[최신 버전 다운로드 · boj-ai-coach.zip](https://github.com/spatially021/boj_ai_coach/releases/latest/download/boj-ai-coach.zip)** · [모든 릴리스 보기](https://github.com/spatially021/boj_ai_coach/releases)

이 저장소에는 사용 안내만 있습니다. 릴리스의 **Assets**에서 `boj-ai-coach.zip`을 선택하세요. GitHub가 자동 생성하는 `Source code`와 `Code → Download ZIP`에는 프로그램이 들어 있지 않습니다.

## Windows에서 시작하기

1. [Python 3.12](https://www.python.org/downloads/windows/)를 설치할 때 **Add Python to PATH**를 선택하세요. [Ollama](https://ollama.com/download/windows)도 설치하고 실행하세요.
2. 다운로드한 ZIP의 압축을 모두 풀고 `boj-ai-coach` 폴더 안의 `start.bat`을 실행하세요.
3. 첫 실행 시 라이브러리 설치 질문에 `Y`를 입력하세요. AI 힌트와 채팅을 사용하려면 `qwen2.5-coder:7b` 다운로드 질문에도 `y`를 입력하세요. 모델 용량은 약 4.7GB입니다.
4. 서버가 시작되면 같은 PC의 브라우저에서 **[백준 AI 코치 열기](http://127.0.0.1:18761/)** 링크를 클릭하세요.

접속 주소는 항상 `http://127.0.0.1:18761/`입니다. 즐겨찾기에 추가해 두면 다음에도 같은 주소로 접속할 수 있습니다. 각자 자신의 PC에서 프로그램을 실행해야 합니다.

사용하는 동안 실행 창을 열어 두세요. 창을 닫으면 서버가 종료됩니다.

> v1.0.0 사용자는 최신 ZIP을 새 폴더에 풀고 기존 실행 창을 닫은 뒤 새 버전을 실행하세요. 이전에 저장한 주소는 위 주소로 변경하세요.

## 처음 사용할 때

- **문제 추천** — 사이드바의 계정 연동에서 solved.ac 아이디와 개인 Client ID, Client Secret을 입력하세요. **저장 · 풀이 새로고침 · 리포트 업데이트**를 누른 뒤 **나에게 맞는 문제 1개 추천받기**를 선택하세요.
- **단계별 힌트** — 추천 문제를 먼저 풀어 보고 막히는 단계에서 다음 힌트를 열어 보세요.
- **코드 리뷰** — 백준 풀이가 있는 공개 GitHub 저장소를 `사용자명/저장소명` 형식으로 등록하고 저장한 뒤 **가장 최근 풀이 코드 리뷰**를 선택하세요.

## macOS와 Linux

Python 3.12와 [Ollama](https://ollama.com/download)를 설치하고 Ollama를 실행하세요. 압축을 푼 뒤 `connector.py`가 있는 폴더에서 터미널을 열고 다음 명령을 실행하세요.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python connector.py
```

서버가 시작되면 [백준 AI 코치](http://127.0.0.1:18761/)를 여세요. 다음 실행부터는 같은 폴더에서 `source .venv/bin/activate` 후 `python connector.py`를 실행하세요.

## 문제가 생기면

| 증상 | 확인할 내용 |
| --- | --- |
| 포트 18761 사용 중 | 이미 실행 중이면 [코치 열기](http://127.0.0.1:18761/)를 클릭하세요. 다시 시작하려면 기존 창을 먼저 닫으세요. |
| 브라우저에서 연결되지 않음 | 실행 창이 열려 있는지 확인하고 설치가 끝난 뒤 로컬 주소를 다시 여세요. |
| AI가 응답하지 않음 | Ollama가 실행 중인지 확인하세요. 모델 설치를 건너뛰었다면 터미널에서 `ollama pull qwen2.5-coder:7b`를 실행하세요. |

## 개인 정보와 설정

문제와 풀이를 조회할 때는 PC에서 solved.ac, 백준, GitHub에 요청을 보냅니다. solved.ac 키는 로컬 코치에만 입력하세요. 키는 `config.json`에 **평문으로 저장**됩니다. 이 파일을 공유하지 마세요.

설정과 분석 기록은 Windows의 `%LOCALAPPDATA%\BOJ-AI-Coach`, macOS와 Linux의 `~/BOJ-AI-Coach`에 저장됩니다. 프로그램 폴더에 기존 `config.json`이 있으면 해당 폴더를 사용합니다.
