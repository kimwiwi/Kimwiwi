# 근무기록 웹앱 배포 기록

- 라이브 주소: https://kimwiwi.github.io/Kimwiwi/
- 저장소: https://github.com/kimwiwi/Kimwiwi (public, 기본 브랜치 main)
- GitHub Pages 소스: `gh-pages` 브랜치 `/` (API로 자동 활성화됨, build_type legacy)
- 검증: 2026-12-01 02:44 KST, HTTP 200 / `text/html; charset=utf-8` / 33,336 bytes / 로컬 `work-log/index.html`과 md5 동일(f5a67e6360b0cd37398b2337264e72b)
- 검증(최신): 2026-12-01 08:26 KST, 모바일 모달 가로 넘침 수정 + 퇴근 10분 올림(ceil10) 배포 후 HTTP 200 / 33,926 bytes / sha256 `b31ea88e340a2e28f0641cd556540a859837bfa1211166bc3e0e6e9600e6e89b` 로컬 `work-log/index.html`과 동일 (커밋 1c44a25, main·gh-pages 동일)
  - 390px(레이아웃 375px)·320px(레이아웃 305px) 모바일 폭에서 모달 날짜/시간 입력이 모달 안에 들어오고 가로 스크롤 없음 확인 (좌우 여백 18px, 2열 칸 164.5+10+164.5 / 129.5+10+129.5)
  - `ceil10` 18:01→18:10, 18:11→18:20, 23:55→00:00, 09:05→09:10 동작 확인, 저장·미리보기·지금 퇴근 모두 적용
  - iOS Safari 전용 -webkit-appearance 문제라 이 환경(Chrome)에서는 수정 전 상태 재현은 불가
- 검증(최신): 2026-12-01 08:30 KST, 요약 카드 위치 이동(달력~상세 사이) + 식대 횟수 집계 배포 후 HTTP 200 / `text/html; charset=utf-8` / 35,593 bytes / sha256 `1ff3bb1db96fa66609c68620495bc4486fa4f8e05dd10d9b24535fc702eaa22c` 로컬 `work-log/index.html`과 동일 (커밋 a4ef196, main·gh-pages 동일, 푸시 후 약 40초 만에 라이브 반영)
  - 390px(레이아웃 375px)·320px(레이아웃 305px)에서 카드 순서 = 오늘/출퇴근 → 달력 → 📊 이번 달 요약 → 📋 이번 달 상세 기록
  - 기록 없는 달(2027년 1월)에서 `🍱 식대 0회` 표시 확인, 기록 있는 12월은 근무 기록 1건 → `1회`
  - 모달 식대 기본값: 오전·오후·특근 1, 휴무 0 / 모달 입력 좌우 여백 18px, 가로 넘침 없음(390px 164.5+10+164.5, 320px 129.5+10+129.5)

- 검증(최신): 2026-12-01 08:41 KST, 출근 후 근무조 변경 확인 팝업 배포 후 HTTP 200 / `text/html; charset=utf-8` / 36,107 bytes / sha256 `cae4ec35388aad679eb1fdbd803e63a9c37bcb37aa01ebc8c549c08a9a2d3f99` 로컬 `work-log/index.html`과 동일 (커밋 5842f60, main·gh-pages 동일, 푸시 후 약 40초 만에 라이브 반영)
  - `selectTodayShift`: 오늘 기록에 `inTime`이 있고 다른 근무조 칩을 누르면 `confirm("이미 출근 기록이 있어요. {근무조}로 변경할까요?")` 표시 (오전조 클릭 시 "이미 출근 기록이 있어요. 오전조로 변경할까요?" 확인)
  - 취소: 기록 그대로 유지 (`shift:'afternoon', inTime:'13:00', breakMins:0, meals:1`, 상태 문구 `[오후조] 13:00 출근 · 근무 중`, 오후조 칩 `active-afternoon` 유지)
  - 확인: 오전조로 변경되어 `09:00`·휴게 60분으로 갱신, 다시 오후조 확인 시 `13:00`·휴게 0으로 복원
  - 이미 같은 근무조를 다시 누르면 팝업 없이 그대로 (변경 없음)
- 검증(이전): 2026-12-01 08:37 KST, 식대 집계 규칙(평일 12~13시·18~19시 근무 시 1회/초과근무 포함 상한 1회, 주말 출퇴근 시 1회, 휴무 0) 배포 후 HTTP 200 / `text/html; charset=utf-8` / 35,865 bytes / sha256 `1147288ebb7e8b56847c6ff6e1e8b7ea3e56d708b884806168dab836147c05a5` 로컬 `work-log/index.html`과 동일 (커밋 4395a63, main·gh-pages 동일)
  - 라이브 페이지 카드 순서 = 오늘/출퇴근 → 달력 → 📊 이번 달 요약 → 📋 이번 달 상세 기록, 요약 카드에 `🍱 식대 0회` 표시 확인
  - 라이브 페이지의 `calcRecord` 직접 호출 결과: 오전 09:00~11:30 → 0 / 09:00~18:00 → 1 / 09:00~20:00 → 1 / 오후 13:00~17:00 → 0 / 13:00~21:00 → 1 / 주말 14:30~16:00 → 1 / 출근만 하고 퇴근 없음 → 0 / 휴무 → 0

## 앱 수정 후 다시 올리는 법

Pages가 `gh-pages` 브랜치를 바라보므로 두 브랜치를 모두 갱신한다.

    cd /workspace/work-log-deploy
    cp ../work-log/index.html index.html
    git add index.html && git commit -m "수정 내용"
    git push origin main
    git checkout gh-pages && git merge --ff-only main && git push origin gh-pages
    git checkout main

30~60초 뒤 https://kimwiwi.github.io/Kimwiwi/ 가 갱신된다.

## GitHub 연결 권한의 한계 (2026-12-01 확인)

연결된 GitHub 앱(@kimwiwi 사용자 토큰)으로는 아래가 403 `Resource not accessible by integration` 이다.

- 저장소 생성: `POST /user/repos`, `gh repo create`
- 저장소 이름 변경: `PATCH /repos/{owner}/{repo}`
- GitHub Pages 켜기/끄기: `POST /repos/{owner}/{repo}/pages`

되는 것: 콘텐츠 push(`git push`, contents write), 이슈/PR, 공개 저장소 읽기.

Pages는 API로 못 켜지만 **`gh-pages` 브랜치를 push하면 자동으로 켜진다** (2026-12-01 실제 확인).
따라서 새 앱을 배포할 때도 사용자가 저장소만 하나 만들면 나머지는 자동화할 수 있다.
