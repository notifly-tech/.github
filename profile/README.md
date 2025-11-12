<p align="center">
  <a href="https://notifly.tech/contact-sales">
    <img src="/assets/notifly-github-banner.png" alt="Notifly" width="100%" />
  </a>
</p>

<h1 align="center">Notifly</h1>
<p align="center">
  유저 행동에 딱 맞춘 마케팅 자동화 플랫폼
</p>
<p align="center">
  한 곳에서 보내고, 분석하고, 관리하세요
</p>

<p align="center">
  <a href="https://notifly.tech/">웹사이트</a> •
  <a href="https://docs.notifly.tech/">문서</a> •
  <a href="https://blog.notifly.tech/">블로그</a> •
  <a href="https://youtube.com/@notifly-tech">YouTube</a> •
  <a href="https://www.linkedin.com/company/notifly-greybox">LinkedIn</a> •
  <a href="https://notifly.tech/terms-of-use">약관</a>
</p>

---

## Notifly란?

Notifly는 여러 채널을 통해 사용자에게 메시지를 전달하는 통합 마케팅 자동화 플랫폼입니다.
사용자 행동 기반으로 개인화된 메시지를 자동으로 발송하고, 실시간으로 성과를 분석하여 마케팅 효율을 극대화하세요.

기술, 커머스, 엔터테인먼트, 금융 등 다양한 산업의 **50개 이상 기업**이 Notifly를 사용하고 있습니다.

## 왜 Notifly인가?

- **빠른 캠페인 생성** — 5분 만에 캠페인 설정 완료
- **실시간 성과 대시보드** — 전송부터 전환까지 모든 지표를 한눈에 확인
- **사용자 행동 기반 메시징** — 속성 및 이벤트 기반 자동화된 사용자 여정
- **개발자 친화적** — 간편한 SDK 통합과 강력한 API (초당 5,000건 처리)
- **무료 푸시 발송** — 앱/웹 푸시는 추가 비용 없이 무제한 발송

### 주요 기능

- **다채널 메시징** — 앱 푸시, 웹 푸시, 이메일, SMS, 인앱 팝업, 카카오톡 지원
- **사용자 여정 관리** — 고급 캠페인 및 사용자 여정 자동화
- **실시간 분석** — 발송 → 수신 → 오픈까지 전 과정 추적
- **타겟팅 및 세그먼트** — 정교한 사용자 세분화 및 맞춤형 메시지 전송
- **A/B 테스팅** — 메시지 성과 최적화
- **데이터 통합** — Amplitude, Mixpanel 등 주요 분석 플랫폼 연동
- **고성능 API** — 초당 5,000건의 요청 처리

## 시작하기

### 1. 계정 생성
[Notifly 웹사이트](https://notifly.tech/)에서 무료로 계정을 생성하세요.

### 2. SDK 설치
프로젝트에 맞는 SDK를 선택하여 설치하세요.

| 플랫폼 | 저장소 | 설치 방법 |
|--------|--------|----------|
| **iOS** | [notifly-ios-sdk](https://github.com/team-michael/notifly-ios-sdk) | CocoaPods, SPM |
| **Android** | [notifly-android-sdk](https://github.com/team-michael/notifly-android-sdk) | Gradle |
| **React Native** | [notifly-react-native-sdk](https://github.com/team-michael/notifly-react-native-sdk) | npm, yarn |
| **Flutter** | [notifly_flutter](https://github.com/team-michael/notifly_flutter) | pub.dev |
| **Web** | [notifly-js-sdk](https://github.com/team-michael/notifly-js-sdk) | npm, CDN |

### 3. 사용자 등록 및 이벤트 전송
```javascript
// 예시: Web SDK
import Notifly from '@notifly/sdk';

// SDK 초기화
Notifly.init('YOUR_PROJECT_ID');

// 사용자 등록
Notifly.setUserId('user_123');
Notifly.setUserProperties({
  name: '홍길동',
  email: 'user@example.com'
});

// 이벤트 전송
Notifly.trackEvent('purchase_complete', {
  product_id: 'item_001',
  amount: 50000
});
```

> 각 SDK의 상세한 설치 및 사용법은 해당 저장소의 README를 참고하세요. 전체 설정 가이드는 [문서](https://docs.notifly.tech/)를 확인해주세요.

## 메시징 채널

Notifly는 다양한 채널을 통한 메시지 발송을 하나의 플랫폼에서 관리할 수 있습니다.

### 푸시 알림
- **앱 푸시** — iOS, Android 네이티브 푸시
- **웹 푸시** — 브라우저 푸시 알림

### 인앱 메시징
- **인앱 팝업** — 앱 내 맞춤형 팝업 메시지
- **웹 팝업** — 웹사이트 팝업 및 배너

### 외부 채널
- **이메일** — 트랜잭션 및 마케팅 이메일
- **SMS** — 문자 메시지 발송
- **카카오 알림톡** — 정보성 메시지
- **카카오 친구톡** — 마케팅 메시지

## 주요 통합

- **Firebase Cloud Messaging** — FCM을 통한 푸시 발송
- **Google Tag Manager** — 웹 태그 관리
- **Amplitude** — 사용자 행동 분석 연동
- **Mixpanel** — 코호트 동기화
- **Webhook** — 이벤트 기반 자동화
- **Cafe24** — 전자상거래 플랫폼 연동

## 사용 사례

Notifly는 다양한 산업과 시나리오에서 활용됩니다.

### 커머스
- 장바구니 이탈 방지 자동 메시지
- 주문 완료 및 배송 알림
- 맞춤형 상품 추천

### 테크 & SaaS
- 온보딩 자동화
- 기능 업데이트 공지
- 사용자 리텐션 캠페인

### 엔터테인먼트 & 미디어
- 콘텐츠 추천 알림
- 라이브 이벤트 알림
- 구독 갱신 리마인더

### 금융 & 핀테크
- 거래 완료 알림
- 보안 알림
- 프로모션 및 혜택 안내

## 문서

- **빠른 시작 및 가이드:** https://docs.notifly.tech/
- **푸시 알림 문제 해결:** 일반적인 원인, 디바이스 토큰 확인, 전송 검증 방법
- **API 레퍼런스 및 예제:** 발송, 타겟팅, 스케줄링
- **고급 설정:** 플랫폼별 상세 설정 가이드

## 지원 및 커뮤니티

### 기술 지원
- **SDK 이슈:** 명확한 재현 단계와 로그를 포함하여 관련 SDK 저장소에 이슈를 등록해주세요
- **문서:** 계정 또는 콘솔 관련 질문은 먼저 [문서](https://docs.notifly.tech/)를 확인해주세요
- **Pro/Enterprise 고객:** 전담 지원 채널을 통해 우선 지원을 받으실 수 있습니다

### 소셜 미디어
- [YouTube](https://youtube.com/@notifly-tech) — 튜토리얼 및 활용 팁
- [LinkedIn](https://www.linkedin.com/company/notifly-greybox) — 회사 소식 및 업데이트
- [블로그](https://blog.notifly.tech/) — 마케팅 인사이트 및 사례 연구

## 기여하기

이슈와 풀 리퀘스트를 환영합니다.
변경 사항은 작고 명확한 범위로 제한하고, 필요한 경우 테스트를 포함해주세요.

## 보안

보안 이슈를 발견하신 경우, 이슈 템플릿을 통해 비공개 보고서를 작성하거나 웹사이트를 통해 연락해주세요.

---

<p align="center">Notifly 팀이 만듭니다. Build. Ship. Notify.</p>
