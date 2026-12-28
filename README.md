# JejuVibeTour — 자체 영문 홈페이지 (정적 사이트)

Tripcart 구독(월 $39) 없이 무료 정적 호스팅(GitHub Pages / Cloudflare Pages / Netlify)에
그대로 올릴 수 있도록 만든 단일 페이지 영문 사이트입니다.

## 폴더 구조

```
jejuvibetour-site/
├── index.html            # 단일 페이지 (HTML + CSS + 최소 JS 인라인)
├── assets/               # 모든 이미지 (로컬 상대 경로)
│   ├── logo.webp / favicon.png / hero.webp
│   ├── guide-yolly.webp / guide-jessica.webp / guide-han.webp
│   ├── book-cover.jpg    # 《떠나기 위한 삶》 / Living for Leaving 앞표지
│   ├── tour-haenyeo-1..8.webp        # Exclusive · Haenyeo for a Day
│   ├── tour-onggi-1..6.webp         # Exclusive · Jeju Onggi Masterclass
│   ├── tour-farm-1..8.webp          # Exclusive · Jeju Farm-to-Table
│   ├── tour-shore-1..8.webp         # Signature · Private Shore Excursion
│   ├── tour-eco-1..6.webp           # Signature · Jeju Eco Tour (Oreum & Gotjawal)
│   ├── tour-colors-1..7.webp        # Signature · Colors of Jeju
│   ├── tour-peace-1..3.webp         # Signature · Jeju's Journey to Peace
│   └── tour-heritage-1..6.webp      # Signature · The Heritage of Jeju
├── preview_desktop.png   # 1440px 전체 페이지 캡처
└── preview_mobile.png    # 390px 전체 페이지 캡처
```

- **총 8개 투어**: `Exclusive Experiences` 3개 + `Private Signature Tours` 5개.
  투어 섹션 상단의 필터(`All Tours 8` / `Exclusive Experiences 3` / `Private Signature Tours 5`)로
  그룹을 골라 볼 수 있고, 기본(All)에서는 두 그룹이 제목과 함께 순서대로 모두 보입니다.
- 일부 사진은 여러 투어 갤러리에서 같은 로컬 파일을 재사용합니다
  (예: `tour-shore-8.webp` = Hamdeok Beach, `tour-eco-4.webp` = Gotjawal 나무뿌리 등).
- 외부 의존성: Google Fonts(Playfair Display · Inter)만 사용. 인터넷이 없어도 시스템 폰트로 표시됨.
- 모든 내부 링크는 `#tours`, `#guides`, `#why`, `#faq`, `#contact` 앵커.
- WhatsApp 링크: 총 21곳. 사이트 공통(헤더·히어로·Contact·Footer·플로팅, 5곳)과 투어 카드·모달 중 Onggi·Private Shore·Eco·Colors·Peace·Heritage(각 2곳)는 메인 대표 번호 `821034858818`, Farm-to-Table 카드·모달(2곳)은 `821037205141`, Haenyeo 카드·모달(2곳)은 `821062165020` (+ 투어별 프리필 문구).
- 이메일: `mailto:admin@jejuvibetour.kr`
- eBook 링크(가이드 Yolly 소개 + 책 표지 카드): `https://litt.ly/livingforleaving_/sale/cdvsMq2`
- 인스타그램: `https://www.instagram.com/jejuvibe_tour/` (`@jejuvibe_tour`) — Footer 연락처 + 문의 카드에 표기
- Footer 사업자 정보: `JejuVibeTour (제주느낌여행)`, 601, 1192 Jungang-ro, Ilsandong-gu, Goyang-si, Gyeonggi-do 10414,
  Business Registration No. 638-23-02160
- 투어 상세는 해시 딥링크 지원: `#tour-haenyeo` `#tour-onggi` `#tour-farm` `#tour-shore` `#tour-eco` `#tour-colors` `#tour-peace` `#tour-heritage`

## 배포 방법 (예시)

- **Cloudflare Pages**: 폴더를 그대로 업로드하거나 GitHub 저장소와 연결(Build 설정 없음, output = `/`).
- **Netlify**: `jejuvibetour-site` 폴더를 drag & drop.
- **GitHub Pages**: 저장소에 이 폴더 내용을 올리고 Settings → Pages → Deploy from branch (root).

도메인(`jejuvibetour.kr`) 연결과 Tripcart 해지(2027-01-26 자동결제 전)는 별도 단계입니다.
배포 전에 이미지 lazy-loading·OG 절대 URL 등 가벼운 최적화를 함께 점검하면 좋습니다.
