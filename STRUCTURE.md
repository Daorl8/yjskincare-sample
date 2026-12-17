# STRUCTURE — yjskincare-sample (v0.1.0)

배포: https://yjskincare-sample.lgt3232.workers.dev/ (wrangler name yjskincare-sample)

## 파일
| 파일 | 내용 | 공개 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) | ✅ |
| yj-pretendard.woff2 | Pretendard 300–700 서브셋(화면 한글) | ✅ |
| yj-marcellus.woff2 | Marcellus(라틴 · 로고 · 영문 라벨) | ✅ |
| yj-hero.webp | 히어로 1000² ← img/652407014_…(YJ skincare 로고 벽 · 연두 커튼 · 진열대) | ✅ |
| yj-wall.webp | About 1000×750 ← 669447251_…(입체 로고 벽) | ✅ |
| yj-device.webp | 장비 1000×750 ← 654014885_…(장비 화면 앞 앰플) | ✅ |
| yj-store.webp | 오시는 길 900² ← 657568385_… 왼쪽(간판 · 유리문 · 오른쪽 배너 잘라냄) | ✅ |
| og-yj.jpg · favicon-yj.png | 공유 1200×630(로고 벽) · 「YJ」 세이지 180² | ✅ |
| wrangler.toml · .assetsignore | 배포 설정 | ❌ |
| img/ · CHANGELOG · STRUCTURE | 원본 사진 · _원문.md · 문서 | ❌ |

## 페이지 순서
헤더(sticky 흰 · YJ skincare 유진스킨케어 · 메뉴 4 + N예약 / 900 미만 섹션 링크 4 · 높이 480 이하 숨김) → 히어로(연민트 → 흰 · 상호 · 소개 · 첫방문 카드 · N예약 · 카톡 | 사진, 모바일은 글 → 사진) → #about(사진 | 전문 6줄 체크) → #care(민트 판 · 카드 8 · 1/2/4열) → #price(4줄) → #equip(민트 판 · 사진 | 보유 기기 5 · 보유 제품 5) → #reserve(세이지 판 · 예약 문자 안내 · N예약 · 카톡 · 문자) → #visit(주소 · 자차 · 버스 · 영업시간 · 휴무일 · 전화 | 외관 사진 + 지도 주소 검색) → 푸터 → 모바일 하단 바

## 토큰
--paper #FFF · --mint #F3F6EF · --line #E3E7DF · --ink #1F2421 · --body #3B413C · --mute #5D655E · --sage #4F6E33 · --sage-fill #56763A · --leaf #8DB33A · --r 6px · --head 72(900 미만 117 · 높이 480 이하 72)
