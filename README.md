# 백준 AI 코치

solved.ac 풀이 기록을 바탕으로 연습할 백준 문제를 한 번에 하나씩 추천합니다. 막히면 힌트를 한 단계씩 열어 보고, 풀이를 마친 뒤에는 채팅에 코드를 붙여 넣어 리뷰를 받을 수 있습니다. 화면은 Streamlit으로 열리고 AI는 내 PC의 Ollama에서 실행됩니다.

## 다운로드

[최신 릴리스 열기](https://github.com/spatially021/boj_ai_coach/releases/latest) → **Assets**에서 `boj_ai_coach-1.0.0.zip`을 받아 압축을 모두 푸세요. **Source code**와 **Code → Download ZIP**에는 실행 파일이 없습니다.

> 공개 배포본에 포함된 API 키는 사용하지 마세요. 문제 추천에는 본인의 solved.ac API 키를 사용하세요.

## Windows에서 시작하기

### 처음 한 번만

1. [Python 3.10 이상](https://www.python.org/downloads/windows/)을 설치하세요. 설치 화면에서 **Add Python to PATH**를 선택하세요.
2. 압축을 푼 폴더에서 `install.bat`을 실행하고 `Installation complete.`가 표시되는지 확인하세요.
3. [Ollama](https://ollama.com/download/windows)를 설치하고 실행한 다음 PowerShell에서 아래 명령으로 모델을 받으세요.

   ```powershell
   ollama pull qwen2.5-coder:7b
   ```

4. 앱을 실행하기 전에 `app.py`와 같은 폴더의 `config.json`을 메모장으로 여세요. 아래 두 항목의 값만 본인의 solved.ac v4 **Client ID**와 **Client Secret**으로 바꾸고 저장하세요. 키 없이 채팅이나 코드 리뷰만 사용하려면 두 값을 모두 빈 문자열(`""`)로 두세요.

   ```json
   {
     "solved_client_id": "본인의 Client ID",
     "solved_client_secret": "본인의 Client Secret"
   }
   ```

### 실행할 때마다

Ollama가 실행 중인 상태에서 **`백준AI.bat`**을 더블 클릭하세요. 브라우저가 자동으로 열리지 않으면 실행 창의 **Local URL**로 접속하세요. 기본 주소는 [http://localhost:8501](http://localhost:8501)입니다. 종료하려면 실행 창에서 `Ctrl+C`를 누르세요.

## 첫 문제 추천받기

1. 사이드바의 **계정 연동**에서 **solved.ac 아이디 (핸들)**를 입력하세요. 이미 푼 문제를 추천에서 제외하고 난이도와 알고리즘별 풀이 기록을 분석합니다.
2. 코드 분석도 원하면 **GitHub 백준허브 저장소 주소**에 공개 저장소를 `사용자명/저장소명` 형식으로 입력하세요.
3. **저장 · 풀이 새로고침 · 리포트 업데이트**를 누르세요. 새 풀이를 반영할 때도 같은 버튼을 사용합니다.
4. 추천 티어와 태그를 확인하고 **나에게 맞는 문제 1개 추천받기**를 누르세요.

**커스텀 설정**에서 티어 범위와 알고리즘 태그를 직접 고를 수 있습니다. 풀이 기록에 맞춘 설정으로 돌아가려면 **추천 설정 다시 불러오기**를 누르세요.

### 단계별 힌트

**문제별 힌트 자동 조절**을 켜면 문제 난이도와 풀이 기록에 따라 시작 단계가 달라집니다. 처음부터 혼자 풀려면 자동 조절을 끄고 1단계로 설정하세요. 추천 카드에서 다음 단계의 힌트를 요청할 수 있습니다.

| 단계 | 제공 내용 |
| --- | --- |
| 1단계 | 힌트 없이 시작 |
| 2단계 | 관찰할 점을 묻는 질문 한 가지 |
| 3단계 | 핵심 관찰, 접근 전략, 구현 시작점과 경계 사례 |
| 4단계 | 풀이 원리, 의사코드, 예제 추적, 복잡도와 실수 점검 |

### 코드 리뷰와 코딩 성향 리포트

- **가장 최근 풀이 코드 리뷰**를 누르면 연동한 GitHub 저장소에서 풀이를 불러옵니다.
- 특정 코드를 검토받으려면 채팅창에 코드와 질문을 함께 입력하세요. GitHub 연동 없이도 사용할 수 있습니다.
- **내 코딩 성향 리포트 보기**에서 누적 분석 결과를 확인하세요. 한 번에 최대 500개 파일을 분석하므로 미분석 코드가 남아 있으면 다시 갱신하세요.

## macOS와 Linux

Python 3.10 이상과 [Ollama](https://ollama.com/download)를 설치하세요. 위의 `config.json` 설정을 마치고 Ollama를 실행한 뒤, `app.py`가 있는 폴더에서 다음 명령을 실행하세요.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ollama pull qwen2.5-coder:7b
python -m streamlit run app.py
```

다음부터는 같은 폴더에서 `source .venv/bin/activate` 후 `python -m streamlit run app.py`를 실행하세요.

## 문제가 생기면

| 증상 | 확인할 내용 |
| --- | --- |
| `python` 명령을 찾을 수 없음 | Python을 PATH에 추가한 뒤 새 터미널에서 `python --version`으로 버전을 확인하세요. |
| 실행 파일 이름이 깨지거나 브라우저가 열리지 않음 | `app.py`가 있는 폴더에서 `python -m streamlit run app.py`를 실행하고 표시된 **Local URL**을 여세요. |
| 문제 추천 시 API 키 경고가 표시됨 | `config.json`의 두 키 값을 확인하고 앱을 다시 실행하세요. 사이드바에는 solved.ac 핸들만 입력합니다. |
| 추천 문제에 힌트가 표시되지 않음 | 1단계에서는 다음 힌트 버튼을 누르세요. 백준에서 문제 본문을 가져오지 못한 경우에는 힌트를 제공할 수 없습니다. |
| AI가 응답하지 않음 | Ollama 실행 여부와 `ollama list`에 `qwen2.5-coder:7b`가 있는지 확인하세요. |

## 데이터 저장과 개인 정보

문제와 풀이를 조회할 때 solved.ac, 백준, GitHub에 요청을 보냅니다. AI 요청은 로컬 Ollama(`localhost:11434`)로 전송됩니다.

실행 폴더의 `config.json`에는 계정 설정과 API 키가 **평문으로 저장**되고, `coding_profile.json`에는 코드 분석 기록이 저장됩니다. 이 파일과 백업 파일을 공개 저장소에 올리거나 설정이 끝난 폴더를 통째로 공유하지 마세요.
