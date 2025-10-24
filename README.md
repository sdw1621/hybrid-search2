---
title: ChatPDF with RAG-Fusion
emoji: 📚
colorFrom: blue
colorTo: purple
sdk: gradio
sdk_version: 4.19.2
app_file: app_gradio.py
pinned: false
license: mit
---

# ChatPDF with Multiquery+HybridSearch+RagFusion

PDF 문서를 업로드하고 AI와 대화하며 내용을 분석할 수 있는 애플리케이션입니다.

## 주요 기능

- **Multi-query Generation**: 하나의 질문을 여러 관점으로 변환하여 검색 정확도 향상
- **Hybrid Search**: BM25(키워드 기반) + FAISS(벡터 기반) 검색의 조합
- **RAG-Fusion**: Reciprocal Rank Fusion을 통한 검색 결과 최적화
- **MMR (Maximal Marginal Relevance)**: 다양성을 고려한 문서 검색

## 사용 방법

1. OpenAI API 키를 입력하세요
2. PDF 파일을 업로드하세요
3. "PDF 처리하기" 버튼을 클릭하세요
4. 처리가 완료되면 질문을 입력하고 답변을 받으세요

## 필요한 설정

이 앱을 실행하려면 OpenAI API 키가 필요합니다.

### Hugging Face Spaces에서 설정하기

1. Spaces 설정에서 "Settings" 탭으로 이동
2. "Repository secrets" 섹션에서 다음을 추가:
   - Name: `OPENAI_API_KEY`
   - Value: 당신의 OpenAI API 키

API 키를 secrets에 설정하면 자동으로 로드됩니다. 또는 앱 실행 시 직접 입력할 수도 있습니다.

## 기술 스택

- **LangChain**: RAG 파이프라인 구축
- **Gradio**: 웹 인터페이스
- **FAISS**: 벡터 검색 엔진
- **OpenAI**: 임베딩 및 LLM
- **BM25**: 키워드 기반 검색

## 특징

### Gradio UI
- 직관적인 2단 레이아웃 (설정 | 질문)
- 실시간 처리 진행 상태 표시
- 접을 수 있는 문맥 정보 섹션
- 반응형 버튼 활성화/비활성화

### RAG-Fusion 워크플로우
1. PDF 업로드 및 처리
2. 문서를 청크로 분할
3. FAISS 벡터 인덱스 생성
4. BM25 키워드 인덱스 생성
5. 앙상블 리트리버로 결합
6. Multi-query로 질문 확장
7. RAG-Fusion으로 결과 융합
8. LLM으로 최종 답변 생성

## 로컬 실행

```bash
# 패키지 설치
pip install -r requirements_gradio.txt

# 환경 변수 설정 (선택사항)
export OPENAI_API_KEY="your-api-key"

# 앱 실행
python app_gradio.py
```

브라우저에서 `http://localhost:7860` 접속

## 배포

Hugging Face Spaces에 배포하려면:

1. 새 Space 생성 (SDK: Gradio)
2. 다음 파일들 업로드:
   - `app_gradio.py` (파일명을 `app.py`로 변경)
   - `requirements_gradio.txt` (파일명을 `requirements.txt`로 변경)
   - `README.md`
3. Settings에서 `OPENAI_API_KEY` 시크릿 추가
4. 자동 빌드 대기

## 라이선스

MIT License

## 기여

이슈와 PR을 환영합니다!

# Gradio 버전 Hugging Face Spaces 배포 가이드

이 가이드는 Gradio 기반 ChatPDF 애플리케이션을 Hugging Face Spaces에 배포하는 방법을 설명합니다.

## 📋 준비물

1. **Hugging Face 계정** - [huggingface.co](https://huggingface.co)
2. **OpenAI API 키** - [platform.openai.com](https://platform.openai.com/api-keys)

## 🚀 빠른 배포 (3단계)

### 1단계: 새 Space 생성

1. Hugging Face 로그인
2. 우측 상단 프로필 → "New Space"
3. 설정:
   - **Name**: 원하는 이름 (예: chatpdf-gradio)
   - **SDK**: **Gradio** 선택 ⚠️
   - **Hardware**: CPU basic (무료)
   - **Visibility**: Public

### 2단계: 파일 업로드

**중요**: 파일명을 정확히 맞춰주세요!

```
your-space/
├── app.py                    # app_gradio.py를 이름 변경
├── requirements.txt          # requirements_gradio.txt를 이름 변경
└── README.md                 # README_gradio.md를 이름 변경
```

#### 웹 인터페이스로 업로드:

1. Space의 Files 탭
2. "Add file" → "Upload files"
3. 다음 파일들 업로드:
   - `app_gradio.py` → **`app.py`로 이름 변경해서 업로드**
   - `requirements_gradio.txt` → **`requirements.txt`로 이름 변경해서 업로드**
   - `README_gradio.md` → **`README.md`로 이름 변경해서 업로드**
4. Commit

#### Git으로 업로드:

```bash
# Space 클론
git clone https://huggingface.co/spaces/YOUR-USERNAME/YOUR-SPACE
cd YOUR-SPACE

# 파일 복사 및 이름 변경
cp app_gradio.py app.py
cp requirements_gradio.txt requirements.txt
cp README_gradio.md README.md

# 커밋 및 푸시
git add .
git commit -m "Add Gradio ChatPDF app"
git push
```

### 3단계: API 키 설정

1. Space Settings 탭
2. Repository secrets 섹션
3. New secret:
   - **Name**: `OPENAI_API_KEY`
   - **Value**: sk-로 시작하는 당신의 키
4. Add 클릭

완료! 🎉 약 2-3분 후 앱이 실행됩니다.

## 🎨 Gradio vs Streamlit 차이점

| 특징 | Gradio | Streamlit |
|------|--------|-----------|
| 인터페이스 | 컴포넌트 기반 | 스크립트 기반 |
| 레이아웃 | Blocks, Row, Column | Columns, Expander |
| 상태 관리 | 함수 파라미터 | Session state |
| 진행 표시 | gr.Progress() | st.spinner() |
| 파일 업로드 | gr.File() | st.file_uploader() |
| 버튼 | gr.Button().click() | st.button() |
| 배포 | 간단함 | 간단함 |

## 🔧 Gradio 주요 특징

### 1. 컴포넌트 기반 레이아웃

```python
with gr.Blocks() as demo:
    with gr.Row():
        with gr.Column(scale=1):
            # 왼쪽 컬럼
        with gr.Column(scale=2):
            # 오른쪽 컬럼 (2배 넓음)
```

### 2. 이벤트 핸들링

```python
button.click(
    fn=process_function,
    inputs=[input1, input2],
    outputs=[output1, output2]
)
```

### 3. 진행 상태 표시

```python
def process_pdf(pdf_file, progress=gr.Progress()):
    progress(0.2, desc="처리 중...")
    # 작업 수행
    progress(0.8, desc="거의 완료...")
    return result
```

### 4. 동적 컴포넌트 업데이트

```python
return gr.update(interactive=True)  # 버튼 활성화
return gr.update(visible=False)     # 컴포넌트 숨기기
```

## 📱 앱 사용 방법

### 처음 사용자

1. **왼쪽 설정 패널**:
   - OpenAI API 키 입력
   - 모델 선택 (기본: gpt-4o-mini)
   - PDF 파일 업로드

2. **PDF 처리하기 클릭**:
   - 처리 진행 상태 확인
   - 완료되면 "질문하기" 버튼 활성화

3. **오른쪽 질문 패널**:
   - 질문 입력
   - "질문하기" 클릭
   - 답변 확인

4. **추가 기능**:
   - "검색된 문맥 보기" 아코디언 확장
   - "문맥 정보 로드" 클릭
   - 어떤 문서가 검색되었는지 확인

## 🐛 문제 해결

### 앱이 시작되지 않음

**확인사항**:
1. README.md의 sdk가 `gradio`인지 확인
2. app_file이 `app.py`인지 확인 (app_gradio.py 아님!)
3. requirements.txt에 gradio가 있는지 확인

**해결**:
```bash
# README.md 헤더 확인
---
sdk: gradio
app_file: app.py
---
```

### "처리하기" 버튼 클릭 후 오류

**증상**: "❌ 오류 발생: ..."

**원인**:
1. API 키 없음 또는 잘못됨
2. PDF 파일 손상
3. 크레딧 부족

**해결**:
1. API 키 재확인
2. 다른 PDF로 테스트
3. OpenAI 대시보드에서 크레딧 확인

### 질문 버튼이 비활성화됨

**원인**: PDF 처리가 완료되지 않음

**해결**:
1. "처리 상태" 박스 확인
2. "✅ 모든 설정 완료!" 메시지 확인
3. 오류 메시지가 있다면 해결 후 재처리

### 느린 응답 속도

**원인**:
- 무료 CPU 하드웨어
- 큰 PDF 파일
- 많은 청크

**해결**:
1. 작은 PDF로 테스트
2. Settings에서 Hardware 업그레이드
3. 코드에서 chunk_size 조정

## ⚡ 성능 최적화

### 청크 크기 조정

```python
# app.py에서
text_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=300,  # 500 → 300 (더 빠름, 덜 정확)
    chunk_overlap=30  # 50 → 30
)
```

### 검색 결과 수 조정

```python
# BM25
bm25_retriever.k = 1  # 2 → 1 (더 빠름)

# FAISS
faiss_retriever = vectorstore.as_retriever(
    search_kwargs={'k': 1, 'fetch_k': 2}  # 더 적은 문서
)
```

### 모델 변경

```python
# 더 빠른 모델 사용
model_selector = gr.Dropdown(
    value='gpt-3.5-turbo',  # gpt-4o-mini보다 빠름
    ...
)
```

## 🎨 UI 커스터마이징

### 테마 변경

```python
with gr.Blocks(theme=gr.themes.Soft()) as demo:  # 기본
# 또는
with gr.Blocks(theme=gr.themes.Base()) as demo:
with gr.Blocks(theme=gr.themes.Default()) as demo:
with gr.Blocks(theme=gr.themes.Glass()) as demo:
```

### 커스텀 CSS

```python
with gr.Blocks(css="""
    .gradio-container {
        font-family: 'Arial', sans-serif;
    }
    .gr-button-primary {
        background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
    }
""") as demo:
    ...
```

### 레이아웃 변경

```python
# 3단 레이아웃
with gr.Row():
    with gr.Column(scale=1):
        # 설정
    with gr.Column(scale=2):
        # 질문/답변
    with gr.Column(scale=1):
        # 추가 정보
```

## 📊 모니터링

### Space 통계

1. Space 페이지에서 "Analytics" 탭
2. 방문자 수, 실행 수 확인

### API 사용량

1. OpenAI 대시보드
2. Usage 섹션
3. 일일/월간 사용량 확인

### 비용 관리

1. OpenAI에서 usage limits 설정
2. 월별 예산 설정
3. 알림 설정

## 🔒 보안

### DO ✅
- Secrets에 API 키 저장
- .gitignore에 민감한 파일 추가
- Public space에서 API 키 노출 방지

### DON'T ❌
- 코드에 API 키 하드코딩
- API 키를 로그에 출력
- .env 파일 커밋

## 📚 추가 기능 아이디어

### 1. 채팅 히스토리

```python
chat_history = gr.Chatbot(label="대화 기록")

def chat(message, history):
    history = history or []
    response = answer_question(message)
    history.append((message, response))
    return history, history
```

### 2. 다중 PDF 지원

```python
pdf_input = gr.File(
    file_count="multiple",
    file_types=[".pdf"]
)
```

### 3. 음성 입력

```python
audio_input = gr.Audio(
    source="microphone",
    type="filepath"
)
```

### 4. 결과 다운로드

```python
download_button = gr.File(
    label="답변 다운로드",
    value="answer.txt"
)
```

## 🆘 도움말

### 공식 문서
- [Gradio 문서](https://www.gradio.app/docs)
- [Hugging Face Spaces 가이드](https://huggingface.co/docs/hub/spaces)
- [LangChain 문서](https://python.langchain.com)

### 커뮤니티
- [Gradio Discord](https://discord.gg/gradio)
- [Hugging Face Forum](https://discuss.huggingface.co)

### 예제
- [Gradio 예제 갤러리](https://www.gradio.app/demos)
- [HF Spaces 예제](https://huggingface.co/spaces)

## 🎯 체크리스트

배포 전 확인:
- [ ] app_gradio.py → app.py로 이름 변경
- [ ] requirements_gradio.txt → requirements.txt로 이름 변경
- [ ] README에 sdk: gradio 설정
- [ ] OPENAI_API_KEY 시크릿 추가
- [ ] 로컬에서 테스트 완료
- [ ] PDF 샘플로 테스트
- [ ] 오류 처리 확인

배포 후 확인:
- [ ] 빌드 성공 (Running 상태)
- [ ] UI 정상 표시
- [ ] PDF 업로드 작동
- [ ] 질문/답변 작동
- [ ] 에러 없음

## 💡 팁

1. **개발 시**: 로컬에서 먼저 테스트
   ```bash
   python app_gradio.py
   ```

2. **디버깅**: Space 로그 확인
   - Space 페이지에서 "Logs" 탭

3. **빠른 재시작**: Settings → "Restart this Space"

4. **버전 관리**: Git 사용으로 변경 이력 관리

5. **비용 절감**: gpt-4o-mini 사용 (gpt-4보다 저렴)

성공적인 배포를 기원합니다! 🚀