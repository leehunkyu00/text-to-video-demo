# Text-to-Video 생성 솔루션

로컬 환경에서 실행 가능한 텍스트 기반 자동 영상 생성 솔루션입니다. 텍스트 입력만으로 20초 길이의 영상을 자동으로 생성합니다.
개인적인 학습용으로 제작중입니다.

## 주요 기능

- 텍스트 입력을 통한 자동 영상 스크립트 생성
- AI 기반 장면별 이미지 자동 생성
- 자연스러운 음성 내레이션 합성 (한국어/영어 지원)
- 자동 자막 생성 및 오버레이
- 최대 20초 길이의 MP4 영상 출력

## 시스템 요구사항

- **하드웨어**
  - Mac Studio M1 Ultra (128GB RAM) 또는 동급 이상의 시스템
  - 충분한 저장 공간 (최소 50GB 권장)

- **소프트웨어**
  - Python 3.8+
  - Node.js 18+
  - FFMPEG
  - ComfyUI
  - CUDA 지원 (NVIDIA GPU 사용 시)

## 설치 방법

1. **저장소 클론**
   ```bash
   git clone https://github.com/yourusername/text-to-video-demo.git
   cd text-to-video-demo
   ```

2. **Python 의존성 설치**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Node.js 의존성 설치**
   ```bash
   cd frontend
   npm install
   ```

4. **FFMPEG 설치**
   ```bash
   # macOS
   brew install ffmpeg

   # Ubuntu
   sudo apt-get update
   sudo apt-get install ffmpeg
   ```

5. **ComfyUI 설정**
   - ComfyUI 저장소 클론 및 설치
   - 필요한 모델 다운로드
   - 환경 설정 파일 수정

## 사용 방법

1. 백엔드 서버 실행
   ```bash
   source venv/bin/activate
   python backend/main.py
   ```

2. 프론트엔드 개발 서버 실행
   ```bash
   cd frontend
   npm run dev
   ```

3. 웹 브라우저에서 접속
   - http://localhost:3000 으로 접속
   - 원하는 텍스트 입력
   - 스타일 및 음성 옵션 선택
   - '생성' 버튼 클릭

## 주요 기능 상세

### 1. 텍스트 입력 및 스크립트 생성
- LLM 기반 자동 씬 분할
- 3~5개의 씬으로 자동 구성
- 20초 제한에 맞는 최적화된 스크립트 생성

### 2. 이미지 생성
- Stable Diffusion / ComfyUI 기반
- 씬별 1~2장의 이미지 자동 생성
- 다양한 스타일 프리셋 지원 (실사/일러스트/미드저니풍)

### 3. 음성 내레이션
- 한국어/영어 이중 언어 지원
- 자연스러운 TTS 음성 합성
- 다양한 목소리 톤 선택 가능

### 4. 영상 합성
- FFMPEG 기반 전문적인 영상 편집
- 자동 장면 전환 효과
- 고품질 720p 출력

### 5. 자막 시스템
- 자동 자막 생성 및 싱크 맞춤
- 다양한 폰트 스타일 지원
- 가독성 높은 자막 디자인

## 개발 로드맵

### 1개월 목표 (MVP)
- [x] 기본 개발 환경 설정
- [ ] 텍스트 입력 → 스크립트 생성
- [ ] 기본 이미지 생성 파이프라인
- [ ] 간단한 TTS 구현
- [ ] 기본 영상 합성
- [ ] 자막 오버레이 구현

### 3개월 목표
- [ ] UI 개선 (웹/Electron)
- [ ] 다양한 영상 템플릿 추가
- [ ] 고급 스타일 옵션
- [ ] 다국어 지원 확장

### 6개월 목표
- [ ] AnimateDiff 통한 동적 씬 생성
- [ ] 1080p 이상 고해상도 지원
- [ ] 협업 기능 추가
- [ ] 클라우드 저장소 연동

## 기여 방법

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 라이선스

이 프로젝트는 Apache License 2.0 하에 있습니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 문의사항

프로젝트에 대한 문의사항이나 버그 리포트는 GitHub Issues를 통해 제출해 주세요.