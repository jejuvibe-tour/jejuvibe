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
│   ├── tour-heritage-1..6.webp      # Signature · The Heritage of Jeju
│   ├── tbl-hike-1..2,4..9.webp      # Signature · Mt. Halla Private Hiking
│   ├── tbl-bite-1..5.webp           # Signature · A Bite of Jeju
│   ├── tbl-2day-1..8.webp           # Signature · 2-Day Jeju Vibe
│   └── tbl-3day-1..4,6.webp         # Signature · 3-Day Jeju Vibe   (파일명 접두사 `tbl-`는 기존 자산 이름 유지)
└── .nojekyll / CNAME(있으면 보존)
```

- **총 12개 투어**: `Exclusive Experiences` 3개 + `Private Signature Tours` 9개.
- **메인 페이지 섹션 순서** (2026-12-30 변경): Hero → Fact bar → 투어 소개(`#tours`, Exclusive Experiences 3개) → 가이드 소개(`#guides`, Meet Our Guides) → 일반 투어(`#signature`, Private Signature Tours 9개) → Why Book Direct(`#why`) → FAQ(`#faq`) → Footer.
  투어 섹션 상단의 칩(`All Tours 12` / `Exclusive Experiences 3` / `Private Signature Tours 9`)은 각각 `#tours` / `#group-exclusive` / `#group-signature`로 이동하는 앵커 링크입니다.
- **Private Signature Tours 9개** = 기존 5개(`Private Shore Excursion`, `Jeju Eco Tour`, `Colors of Jeju`, `Jeju’s Journey to Peace`, `The Heritage of Jeju`) + 2026-12-28에 ToursByLocals에서 그룹 안으로 옮겨 통합한 4개(`Mt. Halla Private Hiking`, `A Bite of Jeju`, `2-Day Jeju Vibe`, `3-Day Jeju Vibe`).
  모두 같은 Signature 배지·카드 버튼(`View Details` + `WhatsApp` +82 10 3485 8818)·모달 CTA(`WhatsApp inquiry` + `Email inquiry`)로 통일되어 있고, ToursByLocals 예약 링크·표기는 모두 제거되었습니다.
  가격은 **8시간 = USD 350 / group** 기준으로 전부 `/ group` 통일:
  - 기존 Signature 5개 — `From USD 350 / group`
  - `Mt. Halla Private Hiking` (9 hrs) — `From USD 420 / group` (8시간 $350 + 1시간 연장, 2026-12-28 US$400→US$420 조정). 2026-12-28 식사(흑돼지 BBQ·생선·막걸리 저녁)를 포함 목록에서 빼고 식사 미포함으로 수정, 코스는 백록담(성판악/관음사)·영실·어리목 중 체력·날씨에 맞춰 유연 선택(정상 필수 아님).
  - `A Bite of Jeju` (3 hrs, walking) — `From USD 150 / group`
  - `2-Day Jeju Vibe` (2 days) — `From USD 700 / group`
  - `3-Day Jeju Vibe` (3 days) — `From USD 1,000 / group`
  가격·소요시간·인원은 2026-12-28 조회 기준.
- 2026-12-28 중복 정리로 뺀 ToursByLocals 투어 3개(직접예약 버전 유지): `Jeju Onggi Masterclass`($627, TBL) → Exclusive `Jeju Onggi Masterclass`($550), `Vibes of Jeju – Private Shore Excursion`($428, TBL) → Signature `Private Shore Excursion: Jeju East Coast Wonders`($350), `Jeju History & Culture Tour`($439, TBL) → Signature `Jeju’s Journey to Peace`($350, 4.3·관덕정·성읍 등 역사/문화 코스). 해당 카드·모달·전용 이미지(`tbl-onggi-*` `tbl-shore-*` `tbl-history-*`)는 삭제됨. 같은 날 남은 ToursByLocals 4개도 Private Signature 안으로 통합되고 ToursByLocals 탭·그룹·배지·예약 링크는 제거됨(모달 id `#tour-tbl-*`는 기존 딥링크 호환을 위해 유지).
- 가이드 소개 사진 `guide-yolly.webp`는 800×1000 (4:5)으로, 2026-12-28에 사용자가 고른 산티아고 순례길(포도주 분수대) 사진 `downloads/tbl-profile-candidates/cand_03_camino_4x5_800x1000.jpg`를 WebP(품질 90)로 변환한 버전입니다.
- 일부 사진은 여러 투어 갤러리에서 같은 로컬 파일을 재사용합니다
  (예: `tour-shore-8.webp` = Hamdeok Beach, `tour-eco-4.webp` = Gotjawal 나무뿌리 등).
- 외부 의존성: Google Fonts(Playfair Display · Inter)만 사용. 인터넷이 없어도 시스템 폰트로 표시됨.
- 모든 내부 링크는 `#tours`, `#group-exclusive`, `#group-signature`, `#signature`, `#guides`, `#why`, `#faq`, `#contact` 앵커.
- WhatsApp 링크: 사이트 공통(헤더·히어로·Contact·Footer·플로팅, 5곳) + 투어 카드·모달 24곳(12개 투어 × 2) = 총 29곳. 12개 투어 모두 카드·모달 프리필 문구가 들어가고, Private Signature 9개 전부와 Exclusive Onggi 카드·모달(2곳)은 메인 번호 `821034858818`, Farm-to-Table 카드·모달(2곳)은 `821037205141`, Haenyeo 카드·모달(2곳)은 `821062165020`.
- 이메일: `mailto:admin@jejuvibetour.kr`
- eBook 링크(가이드 Yolly 소개 + 책 표지 카드): `https://litt.ly/livingforleaving_/sale/cdvsMq2`
- 인스타그램: `https://www.instagram.com/jejuvibe_tour/` (`@jejuvibe_tour`) — Footer 연락처 + 문의 카드에 표기
- Footer 사업자 정보: `JejuVibeTour (제주느낌여행)`, 601, 1192 Jungang-ro, Ilsandong-gu, Goyang-si, Gyeonggi-do 10414,
  Business Registration No. 638-23-02160
- 투어 상세는 해시 딥링크 지원: `#tour-haenyeo` `#tour-onggi` `#tour-farm` `#tour-shore` `#tour-eco` `#tour-colors` `#tour-peace` `#tour-heritage`
  `#tour-tbl-hike` `#tour-tbl-bite` `#tour-tbl-2day` `#tour-tbl-3day`

## 배포 방법 (예시)

- **Cloudflare Pages**: 폴더를 그대로 업로드하거나 GitHub 저장소와 연결(Build 설정 없음, output = `/`).
- **Netlify**: `jejuvibetour-site` 폴더를 drag & drop.
- **GitHub Pages**: 저장소에 이 폴더 내용을 올리고 Settings → Pages → Deploy from branch (root).

도메인(`jejuvibetour.kr`) 연결과 Tripcart 해지(2027-01-26 자동결제 전)는 별도 단계입니다.
배포 전에 이미지 lazy-loading·OG 절대 URL 등 가벼운 최적화를 함께 점검하면 좋습니다.
