# 우리 부모님 - 프리미엄 돌봄 플랫폼

실시간 건강 모니터링과 응급 알림 서비스

## 🚀 빠른 시작

### 1. 서버 시작 (자동)
```bash
start.bat
```

또는 수동으로:

```bash
# 터미널 1: 백엔드
cd backend
node server.js

# 터미널 2: 프론트엔드
npm run dev
```

### 2. 접속
- **프론트엔드**: http://localhost:3000
- **백엔드 API**: http://localhost:5000

### 3. 데모 로그인
- **이메일**: demo@example.com
- **비밀번호**: demo123

## ✨ 주요 기능

### 즉시 사용 가능 (센서 없이)
- ✅ 실시간 생체 신호 시뮬레이터
- ✅ WebSocket 실시간 통신
- ✅ 응급 알림 시스템
- ✅ 사용자 인증 (JWT)
- ✅ 다중 보호자 지원
- ✅ 이메일 알림
- ✅ PWA (설치 가능한 웹앱)
- ✅ 오프라인 모드

### 스마트폰 센서 지원
- 📱 가속도계 (낙상 감지)
- 📱 자이로스코프
- 📱 카메라 (모션 감지)
- 📱 마이크 (소리 감지)

### 향후 확장 가능
- 🔌 mmWave 레이더 센서
- 🔌 ESP32 기반 IoT 센서
- 🔌 기타 하드웨어 센서

## 📱 스마트폰 센서 사용법

1. 구형 스마트폰을 어르신 방에 설치
2. 웹 브라우저로 앱 접속
3. 설정 페이지에서 "스마트폰 센서 활성화"
4. 권한 허용
5. 자동으로 모니터링 시작!

## 🔧 시스템 구조

```
premium-care-platform/
├── backend/              # Node.js 백엔드 서버
│   ├── server.js        # 메인 서버
│   ├── routes/          # API 라우트
│   ├── services/        # 비즈니스 로직
│   └── config/          # 설정 파일
├── src/                 # React 프론트엔드
│   ├── pages/           # 페이지 컴포넌트
│   ├── components/      # 재사용 컴포넌트
│   ├── services/        # API 클라이언트
│   └── styles/          # CSS
└── public/              # 정적 파일
```

## 🔐 보안

- JWT 기반 인증
- 비밀번호 해싱 (bcrypt)
- CORS 설정
- 환경 변수로 민감 정보 관리

## 📊 데이터 흐름

```
센서/시뮬레이터 → WebSocket → 백엔드 → Firebase
                                    ↓
                              실시간 알림
                                    ↓
                            보호자 앱 (React)
```

## 🌐 배포 옵션

### Firebase (추천 - 무료)
```bash
npm install -g firebase-tools
firebase login
firebase init
firebase deploy
```

### Vercel (프론트엔드)
```bash
npm install -g vercel
vercel
```

### Heroku (백엔드)
```bash
heroku create
git push heroku main
```

## 📝 환경 설정

### Firebase 연동 (선택사항)
1. Firebase Console에서 프로젝트 생성
2. `backend/.env`에 Firebase 설정 추가
3. 서버 재시작

### 이메일 알림 (선택사항)
1. Gmail 앱 비밀번호 생성
2. `backend/.env`에 이메일 설정 추가

## 🎯 사용 시나리오

### 시나리오 1: 데모 모드
- Firebase 없이 즉시 테스트
- 시뮬레이터로 데이터 생성
- 로컬에서 완전 작동

### 시나리오 2: 스마트폰 모니터링
- 구형 폰을 센서로 활용
- 실제 낙상/모션 감지
- 비용 제로

### 시나리오 3: 전문 센서
- mmWave 센서 연결
- 정밀한 생체 신호 측정
- 의료급 정확도

## 🆘 문제 해결

### 백엔드 연결 실패
```bash
# 백엔드가 실행 중인지 확인
curl http://localhost:5000/health
```

### WebSocket 연결 안됨
- 방화벽 확인
- 포트 5000 사용 중인지 확인

### 푸시 알림 안옴
- 브라우저 알림 권한 확인
- HTTPS 필요 (로컬은 제외)

## 📞 지원

문제가 있으면 이슈를 등록해주세요!

## 📄 라이선스

MIT License

---

**만든 이**: Antigravity AI  
**버전**: 1.0.0  
**최종 업데이트**: 2025-12-18
