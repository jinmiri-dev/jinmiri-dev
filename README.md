<p align="center">
  <img src="assets/banner.svg" width="100%" alt="진미리 배너" />
</p>

<h3 align="center">우사기처럼 즐겁게 협업하는 Product Engineer</h3>

<p align="center">
  화면부터 서버·AI·인프라까지, 직접 만든 서비스를 코드 단위로 이해하려는 SSAFY 15기 진미리입니다.
</p>

<p align="center">
  <b>프로젝트 수상 4회</b> &nbsp;·&nbsp; <b>앱 스토어 출시</b> &nbsp;·&nbsp; <b>프론트·백엔드·AI·인프라</b>
</p>

<p align="center">
  <a href="https://jinmiri-dev.github.io/portfolio/"><img src="https://img.shields.io/badge/포트폴리오-웹으로_보기-B8892E?style=for-the-badge" alt="포트폴리오 웹으로 보기" /></a>
  <a href="https://velog.io/@bara0121"><img src="https://img.shields.io/badge/velog-프로젝트_기록-20C997?style=for-the-badge&logo=velog&logoColor=white" alt="velog" /></a>
  <a href="https://www.linkedin.com/in/%EB%AF%B8%EB%A6%AC-%EC%A7%84/"><img src="https://img.shields.io/badge/LinkedIn-진미리-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center">
  포트폴리오 주소 &nbsp;<a href="https://jinmiri-dev.github.io/portfolio/">jinmiri-dev.github.io/portfolio</a>
</p>

---

## 소개

- 네 번의 SSAFY 프로젝트에서 **프론트엔드 · 백엔드 · AI · 인프라**를 차례로 맡았어요. SSAFY는 1년 동안 관통(1학기) → 공통 → 특화 → 자율(2학기) 순서로 팀 프로젝트를 해요.
- 문제를 만나면 선택지를 나란히 놓고 **왜 그 길을 골랐는지** 기록해요. 아래 프로젝트마다 문제 해결 사례를 하나씩 적었어요.
- 팀 프로젝트 코드는 SSAFY GitLab에서 작업했어요. 이 GitHub는 프로젝트를 모아 둔 **기록용**이라 잔디가 적어요.

## 프로젝트

### Pick & Go · 관통 프로젝트 최우수상

<table>
  <tr>
    <td width="36%" valign="middle"><img src="assets/pickandgo.svg" width="100%" alt="Pick &amp; Go" /></td>
    <td valign="top">
      AI 영화 추천 웹 서비스 · 2인 팀 · 5일 (2026.06)<br /><br />
      <img src="https://img.shields.io/badge/Team_Lead-B8892E?style=for-the-badge" alt="Team Lead" height="22" /> <img src="https://img.shields.io/badge/Frontend-4A6A9C?style=for-the-badge" alt="Frontend" height="22" /> <img src="https://img.shields.io/badge/Backend-4E8060?style=for-the-badge" alt="Backend" height="22" /><br /><br />
      <b>맡은 일</b>&nbsp; 팀을 이끌며 기능 범위·일정 결정, Vue 화면과 Django API 개발, 발표 뒤 직접 무료 배포<br /><br />
      <b>문제</b>&nbsp; 영화 수백 편의 AI 점수를 화면 열 때마다 물으면 느리고, AI가 멈추면 화면도 멈춤<br />
      <b>해결</b>&nbsp; 사용자별이 아니라 MVTI 유형 16개 단위로 미리 계산(배치)<br />
      <b>결과</b>&nbsp; <b>화면은 DB 조회 한 번, AI가 멈춰도 추천은 그대로</b>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="right"><a href="https://github.com/jinmiri-dev/jinmiri-dev/tree/main/1학기_픽앤고_영화추천사이트"><img src="https://img.shields.io/badge/프로젝트_자료-30363D?style=flat-square" alt="프로젝트 자료" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/1학기_픽앤고_영화추천사이트/내가_한_일.md"><img src="https://img.shields.io/badge/내가_한_일-30363D?style=flat-square" alt="내가 한 일" height="28" /></a> <a href="https://velog.io/@bara0121/series/%EA%B4%80%ED%86%B5-AI-%EC%98%81%ED%99%94-%EC%B6%94%EC%B2%9C-%EC%84%9C%EB%B9%84%EC%8A%A4"><img src="https://img.shields.io/badge/블로그-30363D?style=flat-square" alt="블로그" height="28" /></a> <a href="https://pick-and-go-2z6d.onrender.com"><img src="https://img.shields.io/badge/서비스_열기-B8892E?style=flat-square" alt="서비스 열기" height="28" /></a></td>
  </tr>
</table>

### 주차바로 · 공통 프로젝트 우수상

<table>
  <tr>
    <td width="36%" valign="middle"><img src="assets/jucha-baro.svg" width="100%" alt="주차바로" /></td>
    <td valign="top">
      AIoT 주차 관리 서비스 · 7인 팀 · 6주 (2026.07 ~ 08)<br /><br />
      <img src="https://img.shields.io/badge/AI-74679E?style=for-the-badge" alt="AI" height="22" /><br /><br />
      <b>맡은 일</b>&nbsp; 천장 카메라 차량 추적, 이중주차·전기차 등 위반 판정 규칙, 백엔드 연동<br /><br />
      <b>문제</b>&nbsp; 장애인·전기차 구역 자격 정보가 아직 연결되지 않은 차량<br />
      <b>해결</b>&nbsp; 위반으로 신고하지 않고 "후보"로 보류<br />
      <b>결과</b>&nbsp; <b>정상 차량을 잘못 신고하지 않고, 정보가 채워지면 정상 판정</b>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="right"><a href="https://github.com/jinmiri-dev/jinmiri-dev/tree/main/2학기_주차바로_AIoT"><img src="https://img.shields.io/badge/프로젝트_자료-30363D?style=flat-square" alt="프로젝트 자료" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_주차바로_AIoT/내가_한_일.md"><img src="https://img.shields.io/badge/내가_한_일-30363D?style=flat-square" alt="내가 한 일" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_주차바로_AIoT/Jira_작업_목록.md"><img src="https://img.shields.io/badge/Jira-30363D?style=flat-square" alt="Jira" height="28" /></a> <a href="https://velog.io/@bara0121/series/%EC%98%81%EC%83%81-AI-%EC%8B%A4%EC%A0%84-%EB%85%B8%ED%8A%B8"><img src="https://img.shields.io/badge/블로그-30363D?style=flat-square" alt="블로그" height="28" /></a></td>
  </tr>
</table>

### GABOLLE(가볼래) · 특화 프로젝트 우수상

<table>
  <tr>
    <td width="36%" valign="middle"><img src="assets/gabolle.svg" width="100%" alt="GABOLLE(가볼래)" /></td>
    <td valign="top">
      부산 초개인화 여행 추천 앱 · 6인 팀 · 7주 (2026.08 ~ 09) · 앱 스토어 출시<br /><br />
      <img src="https://img.shields.io/badge/Frontend-4A6A9C?style=for-the-badge" alt="Frontend" height="22" /> <img src="https://img.shields.io/badge/Backend-4E8060?style=for-the-badge" alt="Backend" height="22" /><br /><br />
      <b>맡은 일</b>&nbsp; React Native(Expo) 한 코드로 앱·웹 화면, 5개 언어, 스토어 출시, 화면용 API 일부<br /><br />
      <b>문제</b>&nbsp; 숫자가 낀 문구 208곳이 일본어·중국어 화면에서 영어로 나옴<br />
      <b>해결</b>&nbsp; 호출부 208곳 대신 번역을 찾는 함수 하나만 "숫자 뺀 모양"으로 수정<br />
      <b>결과</b>&nbsp; <b>208곳 한 번에 해결, 번역 누락은 CI 검사로 재발 방지</b>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="right"><a href="https://github.com/jinmiri-dev/jinmiri-dev/tree/main/2학기_가볼래_빅데이터_분산"><img src="https://img.shields.io/badge/프로젝트_자료-30363D?style=flat-square" alt="프로젝트 자료" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_가볼래_빅데이터_분산/내가_한_일.md"><img src="https://img.shields.io/badge/내가_한_일-30363D?style=flat-square" alt="내가 한 일" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_가볼래_빅데이터_분산/Jira_작업_목록.md"><img src="https://img.shields.io/badge/Jira-30363D?style=flat-square" alt="Jira" height="28" /></a> <a href="https://velog.io/@bara0121/series/%ED%8A%B9%ED%99%94-%EB%B6%80%EC%82%B0-%EC%97%AC%ED%96%89-%EC%B6%94%EC%B2%9C-%EC%95%B1"><img src="https://img.shields.io/badge/블로그-30363D?style=flat-square" alt="블로그" height="28" /></a> <a href="https://play.google.com/store/apps/details?id=com.gabolle.app"><img src="https://img.shields.io/badge/Google_Play-B8892E?style=flat-square" alt="Google Play" height="28" /></a> <a href="https://apps.apple.com/kr/app/%EA%B0%80%EB%B3%BC%EB%9E%98-gabolle/id6811252919"><img src="https://img.shields.io/badge/App_Store-B8892E?style=flat-square" alt="App Store" height="28" /></a></td>
  </tr>
</table>

### 쿠킹테이블 · 자율 프로젝트(기업연계) 우수상

<table>
  <tr>
    <td width="36%" valign="middle"><img src="assets/cookingtable.svg" width="100%" alt="쿠킹테이블" /></td>
    <td valign="top">
      요리 영상 레시피 AI 서비스 · 조리 로봇 기업연계 · 6인 팀 · 6주 (2026.10 ~ 11)<br /><br />
      <img src="https://img.shields.io/badge/Infra-B5754A?style=for-the-badge" alt="Infra" height="22" /> <img src="https://img.shields.io/badge/Backend-4E8060?style=for-the-badge" alt="Backend" height="22" /> <img src="https://img.shields.io/badge/Frontend-4A6A9C?style=for-the-badge" alt="Frontend" height="22" /><br /><br />
      <b>맡은 일</b>&nbsp; 팀 서버 Nginx·HTTPS, 카카오·네이버·구글 로그인 서비스, 보안 점검, 암호화 백업, 앱 화면<br /><br />
      <b>문제</b>&nbsp; 12MB 영상 업로드가 서버 문 앞(Nginx)에서 413으로 막힘<br />
      <b>해결</b>&nbsp; API 전체 한도를 올리지 않고 업로드 경로만 34MB로 따로 열기<br />
      <b>결과</b>&nbsp; <b>업로드는 통과, 다른 API는 10MB 그대로 보호</b>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="right"><a href="https://github.com/jinmiri-dev/jinmiri-dev/tree/main/2학기_쿠킹테이블__기업연계"><img src="https://img.shields.io/badge/프로젝트_자료-30363D?style=flat-square" alt="프로젝트 자료" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_쿠킹테이블__기업연계/내가_한_일.md"><img src="https://img.shields.io/badge/내가_한_일-30363D?style=flat-square" alt="내가 한 일" height="28" /></a> <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_쿠킹테이블__기업연계/Jira_작업_목록.md"><img src="https://img.shields.io/badge/Jira-30363D?style=flat-square" alt="Jira" height="28" /></a> <a href="https://velog.io/@bara0121/series/%EC%9E%90%EC%9C%A8-%EC%9A%94%EB%A6%AC-%EC%98%81%EC%83%81-%EB%A0%88%EC%8B%9C%ED%94%BC-%EC%84%9C%EB%B9%84%EC%8A%A4"><img src="https://img.shields.io/badge/블로그-30363D?style=flat-square" alt="블로그" height="28" /></a></td>
  </tr>
</table>

## 해 본 일과 기술

<table>
  <tr><th width="90">영역</th><th>해 본 일</th><th width="230">주로 쓴 기술</th></tr>
  <tr><td align="center"><b>Frontend</b></td><td>Vue 3 웹, React Native(Expo) 앱·웹 화면, 5개 언어, 앱 스토어 출시<br />근거&nbsp; <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_가볼래_빅데이터_분산/내가_한_일.md">208곳 번역 한 번에(가볼래)</a>, <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_가볼래_빅데이터_분산/내가_한_일.md">동시 401 갱신(가볼래)</a></td><td><img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React Native" /> <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" /></td></tr>
  <tr><td align="center"><b>Backend</b></td><td>Django API·배치, Spring Boot 로그인 서비스(OAuth·JWT), 화면에 필요한 API<br />근거&nbsp; <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_쿠킹테이블__기업연계/내가_한_일.md">로그인 서비스 설계(쿠킹테이블)</a>, <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/1학기_픽앤고_영화추천사이트/내가_한_일.md">AI 점수 배치·N+1(픽앤고)</a></td><td><img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /></td></tr>
  <tr><td align="center"><b>AI</b></td><td>차량 추적·주차 위반 판정 규칙, LLM 추천·검열, 요리 영상 단계 판독 실험<br />근거&nbsp; <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_주차바로_AIoT/내가_한_일.md">추적·위반 판정(주차바로)</a>, <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/1학기_픽앤고_영화추천사이트/내가_한_일.md">AI 실패 시 처리(픽앤고)</a></td><td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=yolo&logoColor=white" alt="YOLOv8" /> <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" /></td></tr>
  <tr><td align="center"><b>Infra</b></td><td>무료 배포(Render·Neon), 팀 서버 Nginx·HTTPS·방화벽·SSH 보안·암호화 백업<br />근거&nbsp; <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/2학기_쿠킹테이블__기업연계/내가_한_일.md">Nginx·SSH·백업(쿠킹테이블)</a>, <a href="https://github.com/jinmiri-dev/jinmiri-dev/blob/main/1학기_픽앤고_영화추천사이트/내가_한_일.md">무료 배포(픽앤고)</a></td><td><img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" /> <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu" /> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" /></td></tr>
  <tr><td align="center"><b>협업</b></td><td>Jira 이슈 단위 작업, GitLab MR, 디자인 시안<br />AI 에이전트 여럿이 한 저장소에서 일할 때, 팀원이 만든 오픈소스 <a href="https://www.npmjs.com/package/axmap-cli">axMap</a>으로 작업 범위를 먼저 잡고 맥락을 쪽지로 남기며 협업</td><td><img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab" /> <img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira" /> <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma" /></td></tr>
</table>

## 수상 · 활동

<table>
  <tr><th width="110">구분</th><th width="420">내용</th><th width="300">역할</th></tr>
  <tr><td align="center"><b>최우수상</b></td><td><b>관통 프로젝트</b> · AI 영화 추천 서비스 Pick & Go</td><td>팀장</td></tr>
  <tr><td align="center"><b>우수상</b></td><td><b>공통 프로젝트</b> · AIoT 주차 관리 서비스 주차바로</td><td>AI 담당</td></tr>
  <tr><td align="center"><b>우수상</b></td><td><b>특화 프로젝트</b> · 부산 여행 추천 서비스 GABOLLE(가볼래)</td><td>프론트엔드 담당</td></tr>
  <tr><td align="center"><b>우수상</b></td><td><b>자율 프로젝트(기업연계)</b> · 요리 영상 레시피 서비스 쿠킹테이블</td><td>인프라 담당</td></tr>
  <tr><td align="center"><b>최우수상</b></td><td><b>광주 캠퍼스 SSAFY MeetUp! 쇼미더아이디어</b> · 상금 30만원</td><td>개발 언어 선택을 주제로 한 콩트 형식 발표 (5인 1팀)</td></tr>
  <tr><td align="center"><b>활동</b></td><td><b>SSAFY 부울경 1반 CA</b> (Class Ambassador)</td><td>자치회 활동</td></tr>
</table>

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/certificates/cert_pickandgo.jpg" width="250" alt="관통 프로젝트 최우수상 상장" /><br />
      <b>관통 프로젝트 최우수상</b><br />Pick & Go
    </td>
    <td align="center" width="33%">
      <img src="assets/certificates/cert_juchabaro.jpg" width="250" alt="공통 프로젝트 우수상 상장" /><br />
      <b>공통 프로젝트 우수상</b><br />주차바로
    </td>
    <td align="center" width="33%">
      <img src="assets/certificates/cert_gabolle.jpg" width="250" alt="특화 프로젝트 우수상 상장" /><br />
      <b>특화 프로젝트 우수상</b><br />GABOLLE
    </td>
  </tr>
</table>

상장 이미지를 누르면 원본 크기로 볼 수 있어요.

## 미니 프로젝트

SSAFY 프로젝트와 별개로 개인적으로 만들어 배포한 작은 서비스예요. 셋 다 가입 없이 브라우저에서 바로 열려요.

<table>
  <tr><th width="130">이름</th><th>무엇인지</th><th width="230">만든 방식</th><th width="80">링크</th></tr>
  <tr><td><b>자막핑</b></td><td>유튜브 영상을 한 줄 듣고 한 줄 따라 치며 외국어를 익히는 사이트 · 49개 언어</td><td>React · TypeScript · Vite<br />Cloudflare Workers · GitHub Pages</td><td><a href="https://jinmiri-dev.github.io/jamakping/">열기</a><br /><a href="https://github.com/jinmiri-dev/jamakping">코드</a></td></tr>
  <tr><td><b>무료달력</b></td><td>은행·우체국·공공기관이 무료로 나눠 주는 새해 달력 소식을 한 달력에 모으는 사이트 · 두 시간마다 자동 수집</td><td>JavaScript · GitHub Actions<br />GitHub Pages</td><td><a href="https://jinmiri-dev.github.io/free-calendar/">열기</a><br /><a href="https://github.com/jinmiri-dev/free-calendar">코드</a></td></tr>
  <tr><td><b>교실 롤링페이퍼</b></td><td>링크 하나로 반 친구들이 3D 교실에 모여 칠판에 한마디씩 남기는 롤링페이퍼 · 한 교실 40명</td><td>Three.js · WebSocket<br />Cloudflare Workers(Durable Objects)</td><td><a href="https://gyosil.jinmiri-dev.workers.dev">열기</a><br /><a href="https://github.com/jinmiri-dev/classroom-rolling-paper">코드</a></td></tr>
</table>
