# 백용길 AI 랜딩 페이지

> AI 활용이 막막한 직장인을 위한 실무 AI 협업 전문가, 백용길의 개인 브랜딩 모바일 랜딩 페이지

![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📱 개요

업무 생산성 극대화와 창의적인 일에 집중하는 즐거움을 제공하는 백용길의 포트폴리오 및 컨설팅 신청 페이지입니다.

**핵심 메시지:**
> AI 활용이 막막한 직장인에게 실무에 바로 적용 가능한 AI 협업 방법을 통해, 업무 생산성을 극대화하고 창의적인 일에 집중하는 즐거움을 제공합니다.

## ✨ 주요 기능

### 🎨 UI/UX
- **반응형 디자인**: 모바일 퍼스트 접근 방식
- **밝은 톤 디자인**: 신뢰감 있는 블루 계열 색상 (#2563EB)
- **부드러운 애니메이션**: 스크롤 fade-in, 버튼 ripple 효과
- **모던한 레이아웃**: 깔끔하고 직관적인 섹션 구성

### 📄 페이지 구성

1. **Hero 섹션**
   - 이름 및 포지셔닝 태그라인
   - 블루 그라디언트 배경
   - 스크롤 유도 애니메이션

2. **Profile 섹션**
   - 프로필 아바타 (이니셜 표시)
   - 포지셔닝 문구
   - 핵심 키워드 뱃지

3. **Value Proposition**
   - 메인 메시지 카드
   - 강조된 텍스트로 임팩트 극대화

4. **Topics 섹션**
   - 🚀 **AI 워크 스마트**: 실전 AI 활용법 & 성공 사례
   - ⚡ **AI 동료 만들기**: No-code/Low-code 업무 자동화
   - 📊 **AI로 데이터 인사이트 발견**: 데이터 분석 & 시각화
   - Hover 효과로 상호작용성 증대

5. **CTA 섹션**
   - "커피챗 신청하기" 버튼
   - Ripple 클릭 효과
   - Google Form 자동 연결

6. **Footer**
   - 저작권 정보

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 
  - Flexbox & Grid 레이아웃
  - 그라디언트 배경
  - 트랜지션 및 애니메이션
- **JavaScript (Vanilla)**:
  - IntersectionObserver API (스크롤 감지)
  - 동적 Ripple 효과 생성
  - 부드러운 스크롤 네비게이션
  - 접근성 고려 (prefers-reduced-motion)

## 🚀 빠른 시작

### 1. 로컬 웹 서버 실행

#### Python 이용 (권장)
```bash
cd c:\DATA\커서\pr
python -m http.server 8000
```

#### Node.js http-server 이용
```bash
npx http-server
```

### 2. 브라우저에서 접속

```
http://localhost:8000
```

## 📝 파일 구조

```
pr/
├── index.html          # 단일 HTML 파일 (CSS, JS 인라인 포함)
└── README.md          # 이 파일
```

## 🎨 디자인 시스템

### 색상 팔레트
| 용도 | 색상 | HEX |
|------|------|-----|
| 주색 (Primary) | 블루 | #2563EB |
| 배경 | 밝은 회색 | #F8FAFF |
| 카드 | 흰색 | #FFFFFF |
| 텍스트 | 진한 회색 | #1F2937 |
| 보조 텍스트 | 중간 회색 | #4B5563 |

### 타이포그래피
- **폰트**: Noto Sans KR (Google Fonts)
- **제목**: Font Weight 700
- **본문**: Font Weight 400, 500

### 컴포넌트
- **버튼**: 16px rounded, 박스 섀도우
- **카드**: 16px rounded, border-color #DBEAFE
- **아바타**: 원형, 120px 직경

## ⚙️ 커스터마이징

### Google Form URL 변경
`index.html` 파일을 텍스트 편집기로 열고, 다음 부분을 찾아 수정합니다:

```javascript
// Line 552
window.location.href = 'https://forms.gle/YOUR_FORM_ID';
```

### 아바타 이미지 변경
프로필 섹션에서 이니셜("백") 대신 프로필 이미지를 사용하려면:

```html
<!-- 기존 -->
<div class="profile-avatar">백</div>

<!-- 변경 -->
<img src="profile.jpg" alt="백용길" class="profile-avatar">
```

그리고 CSS에 다음을 추가합니다:
```css
.profile-avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  object-fit: cover;
}
```

## 🌐 브라우저 호환성

- ✅ Chrome/Chromium (최신)
- ✅ Firefox (최신)
- ✅ Safari (최신)
- ✅ Edge (최신)
- ✅ 모바일 브라우저

## 📱 모바일 최적화

- 뷰포트 메타 태그 설정
- 터치 친화적 버튼 크기 (최소 44px × 44px)
- 모바일 화면 크기에 맞춘 반응형 타이포그래피
- 네이티브 스크롤 동작 지원

## ♿ 접근성

- 시맨틱 HTML 구조
- 대비도 높은 색상 조합 (WCAG AA 표준)
- `prefers-reduced-motion` 미디어 쿼리 지원
- 자동 포커스 관리

## 🎯 성능 최적화

- 단일 HTML 파일로 HTTP 요청 최소화
- 인라인 CSS로 렌더링 블로킹 감소
- Vanilla JavaScript로 번들 사이즈 최소화
- IntersectionObserver로 효율적인 애니메이션 처리

## 📞 연락처 및 추가 정보

- **이름**: 백용길
- **포지션**: AI 워크 스마트 컨설턴트
- **커피챗 신청**: [Google Form](https://forms.gle/qaMbDcDCo5yY6YkbA)

## 📄 라이선스

개인 브랜딩 페이지입니다. 저작권 ⓒ 2026 백용길

---

**마지막 업데이트**: 2026년 3월 29일
