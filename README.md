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

5. **비용 절감**: gpt-4o-mini 사용 (gpt-4보다 저렴)


성공적인 배포를 기원합니다! 🚀
