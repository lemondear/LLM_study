# 의약품 정보 Multi-Agent RAG 시스템

Docker Ollama + gemma3:4b 모델을 사용한 고급 의약품 정보 검색 시스템

## 🚀 실행 방법

### 🎯 올인원 실행 (가장 간단!)
```bash
# 이 파일 하나만 실행하면 모든 과정이 자동으로 실행됩니다
python run_all.py
```

### 방법 2: 단계별 자동 실행
```bash
# 전체 과정 자동 실행 (단계별 확인 가능)
python run_demo.py
```

### 방법 3: 수동 실행
```bash
# 1. 라이브러리 설치
pip install -r requirements.txt

# 2. Docker 서비스 시작
docker-compose up -d

# 3. Ollama 모델 설정
python setup_docker_ollama.py

# 4. 데이터 로딩
python load_csv_data.py

# 5. 시스템 실행
python test_multi_agent.py
```

### 📋 상세 실행 순서
자세한 실행 순서와 문제 해결 방법은 `RUN_ORDER.md` 파일을 참조하세요.

## 🤖 시스템 구성

### Multi-Agent 시스템
- **SymptomAnalysisAgent**: 증상 분석 및 의약품 추천
- **DosageAgent**: 용법/용량 정보 제공
- **SafetyAgent**: 안전성 및 주의사항 분석
- **DrugInteractionAgent**: 약물 상호작용 분석

### 기술 스택
- **임베딩**: E5-large-instruct (1024차원)
- **벡터DB**: PostgreSQL + pgvector
- **LLM**: Docker Ollama + gemma3:4b
- **언어**: 한국어 최적화

## 📁 핵심 파일

```
├── src/                        # 핵심 시스템
│   ├── database.py             # 벡터 데이터베이스
│   ├── embeddings.py           # 임베딩 생성
│   ├── rag_system.py           # 기본 RAG
│   └── multi_agent_system.py   # Multi-Agent 시스템
├── run_all.py                  # 🎯 올인원 실행 파일
├── docker-compose.yml          # Docker 설정
├── setup_docker_ollama.py      # Ollama 설정
├── load_csv_data.py           # 데이터 로딩
├── test_multi_agent.py        # 메인 시스템
└── data_set.csv               # 의약품 데이터
```

## 💡 사용 예제

```python
# Multi-Agent + LLM 시스템
from test_multi_agent import EnhancedMultiAgentRAG

# 시스템 초기화
rag = EnhancedMultiAgentRAG()

# 질문하기
result = rag.query_with_llm_synthesis("두통에 좋은 약이 있나요?")
print(result["final_answer"])

# 대화형 모드
rag.interactive_mode()
```