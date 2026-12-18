# 2027학년도 대곡초 맞춤형교실 전자동의서·서약서

서울대곡초등학교 초1·2학년 맞춤형교실 신청을 위한 5종 서류 통합 전자문서 웹앱입니다.

- 학부모용: https://hyunheejangedu.github.io/daegok-consent-2027/
- 관리자용: https://hyunheejangedu.github.io/daegok-consent-2027/?admin=1
- 응답 시트: https://docs.google.com/spreadsheets/d/1LS8Mu_XvaMG3ZKVT62ve0uxzR5xHTtS67UlEPvgXnLA/edit
  (`응답` · `시간표설정` · `설정` 탭)
- 백엔드: Google Apps Script 웹앱 `2027 대곡초 맞춤형교실 전자동의서 API`
  (실행 계정 hyunheejangedu@gmail.com · 액세스 모든 사용자)

## 서류 5종
1. 참여 희망 확인서 (A/B/C반 시간표 + 요일별 참여 체크)
2. 맞춤형 교실 이용자 안전지도 준수사항
3. 초1, 2 맞춤형 교실 귀가 및 이용 서약서 + 개인정보 수집·이용 동의
4. 위임장 (대리인 동행 · 학원차 이용 요일이 있을 때)
5. 응급처치 동의서 및 비상연락처

## 설정
- `시간표설정` 탭의 `학기제목`·`시간1~3`·`안내문1~3`·`확인표1~3`·`[시간표]` 블록을 고치면
  웹앱 첫 화면과 서류에 바로 반영됩니다.
- 관리자 PIN은 `설정` 탭 B3(`관리자PIN`, 기본 `0000`)에서 바꿀 수 있습니다.
- 시트를 읽지 못하면 `index.html` 안의 기본값(2026학년도 2학기 시간표)으로 표시됩니다.
