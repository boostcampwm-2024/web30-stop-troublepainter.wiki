<div align=center>
  <img width="1000" alt="헤더 (1)" src="https://github.com/user-attachments/assets/03d61582-d3ad-477a-8301-bce895306d8a">
</div>

<br>

<div align=center>

<p align=center>
  <a href="https://inquisitive-beret-c36.notion.site/12855cd93d4f800b91bccc3ccf9d1444?pvs=74">팀 노션</a>
  &nbsp; | &nbsp; 
  <a href="https://github.com/orgs/boostcampwm-2024/projects/212">프로젝트</a>
  &nbsp; | &nbsp;
  <a href="https://www.figma.com/design/Gl1naj84mDIWkG7IHZoVpo/%EC%9B%A8%EB%B2%A0%EB%B2%B1-UI-%EB%94%94%EC%9E%90%EC%9D%B8?node-id=71-124&t=acRqurOAstA2WU8J-1">피그마</a>
  &nbsp; | &nbsp; 
  <a href="https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki">위키</a>
  <br>
  <a href="https://www.troublepainter.site/">배포 링크</a>
  &nbsp; | &nbsp; 
  <a href="https://boostcampwm-2024.github.io/web30-stop-troublepainter/">TypeDoc</a>
  &nbsp; | &nbsp; 
  <a href="https://boostcampwm-2024.github.io/web30-stop-troublepainter/storybook-develop/?path=/docs/">Storybook</a>
</p>

<div align=center>
  <a href="https://hits.seeyoufarm.com">
    <img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fboostcampwm-2024%2Fweb30-stop-troublepainter&count_bg=%231264A3&title_bg=%23323845&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false"/>
  </a>
</div>
</div>


## 📍 기술적 도전

### 📡 실시간 통신과 인프라 및 CI/CD 실습

FE가 다섯명이라고? 좌충우돌 서버 구현기
인스턴스 생성부터 시작해, Docker와 GitHub Actions를 활용한 CI/CD 파이프라인 구축까지. 
서버 부담을 줄이고 실시간 통신을 지원하기 위해 WebSocket 기반의 소켓 서버를 구현하기 위한 고민과 도전 과정을 담았습니다.

[🔗 실시간 통신](https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki/2.-%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%86%B5%EC%8B%A0)

[🔗 인프라 및 CI/CD 실습](https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki/3.-%EC%9D%B8%ED%94%84%EB%9D%BC-%EB%B0%8F-CI-CD)

<br/>

### 🎨 서드파티 라이브러리 없이 캔버스 구현

서드파티 라이브러리 없이 Canvas API를 활용하여 `색상 선택`, `스트로크 조절`, `Undo/Redo`와 같은 **드로잉 툴의 핵심 기능을 제공**하고 있습니다. 
이 과정에서 Canvas API의 기본 원리부터 `보간법` 적용, `커서 보정`까지 심도 있게 학습했으며, `페인트 툴` 구현과 같은 고급 기능도 구현할 수 있었습니다.

[🔗 자세히 보기](https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki/4.-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%97%86%EC%9D%B4-Canvas-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)

<br/>

### ✍️ 실시간 캔버스 동기화

`소켓 통신`과 `LWW(Last-Write-Wins) 기반 CRDT 알고리즘`을 통해 실시간 동기화를 보장하며 모든 사용자가 **동일한 캔버스 상태**를 안정적으로 공유할 수 있도록 했습니다. 
이를 위해 Playwright를 활용한 CRDT 테스트까지 체계적으로 접근했습니다.

[🔗 자세히 보기](https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki/5.-%EC%BA%94%EB%B2%84%EC%8A%A4-%EB%8F%99%EA%B8%B0%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%88%98%EC%A0%9C-CRDT-%EA%B5%AC%ED%98%84%EA%B8%B0) 

<br/>

### 🏛️ 효율적인 FE 설계 

저희 팀은 재사용성, 유연성, 일관된 디자인을 핵심 가치로, UI와 로직을 분리하는 `Headless Pattern`과 Tailwind CSS의 최적화 도구들을 도입했습니다. 
특히 조건부 스타일링을 위한 `clsx`, 클래스 충돌 해결을 위한 `tailwind-merge`, 타입 안전한 컴포넌트 변형 관리를 위한 `class-variance-authority(cva)`를 활용하여 **견고한 컴포넌트 아키텍처를 구축**했습니다.

또한, 클라이언트에서 웹소켓을 사용하는 건 애로사항이 많습니다.

- 컴포넌트와 소켓의 생명주기 불일치
- 전역 상태 관리의 복잡성
- 실시간 이벤트로 인한 성능 이슈

이를 해결하기 위해 Zustand 기반의 중앙화된 소켓 관리와 Custom Hook을 통한 추상화를 도입했습니다.
특히 게임, 드로잉, 채팅 각각의 소켓을 독립적으로 관리하고, 확장성 있게 설계했습니다.

[🔗 자세히 보기](https://github.com/boostcampwm-2024/web30-stop-troublepainter/wiki/6.-%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8-FE-%EC%84%A4%EA%B3%84)

---
<br/>

## 📍 웨베벱 컨퍼런스: 기술 공유와 성장의 장

매주 금요일마다 **일주일 동안 학습한 내용과 경험한 트러블 슈팅을 공유하는 시간**을 가졌습니다. 
이 컨퍼런스는 단순한 지식 공유를 넘어 프로젝트의 기술적 완성도를 높이는 핵심 동력이 되었습니다.

### 1-2주차: 핵심 기술 기반 다지기

- CRDT의 이해와 구현 전략 (스트로크 단위 관리)
- WebRTC 실시간 통신 구현 (1:1 및 1:N Mesh 방식 분석)
- Canvas API 마스터클래스
- 헤드리스 패턴과 Tailwind CSS를 활용한 효율적인 UI 구현 

### 3주차: 기술 고도화

- Playwright를 활용한 CRDT 테스트 자동화
- Storybook 도입을 통한 컴포넌트 문서화
- 반응형 레이아웃 전략 수립 및 구현
- 보간법 적용 및 커서 보정으로 드로잉 품질 개선

### 4주차: 인프라 및 아키텍처 적용 

- 단계별 인프라 구축 및 Docker 기반 CI/CD 파이프라인 구현
- Redis를 활용한 실시간 데이터 처리
- 싱글레포에서 모노레포로의 전환
- 효율적인 웹소켓 연결 아키텍처 

### 5주차: 프로젝트 완성도를 높이기 위한 기술

- 효율적 사운드 객체 & 새로고침 방지 및 리다이렉트 구현
- Canvas  커스터마이징 커서 & 패턴 제작 

이러한 지속적인 기술 공유와 학습을 통해 프로젝트의 기술적 완성도를 높일 수 있었으며, 팀원 모두의 성장을 이끌어낼 수 있었습니다. 특히 각자의 전문 분야에서 얻은 인사이트를 공유함으로써 프로젝트 전반의 품질을 향상시킬 수 있었습니다.

<br/>

## 📍 웨베베베벱 팀 소개

5명의 못말리는 FE 개발자들이 모인 팀이에요! 

<table align="center">
  <tr>
    <th><a href="https://github.com/kwaksj329">곽수정</a></th>
    <th><a href="https://github.com/rhino-ty">윤태연</a></th>
    <th><a href="https://github.com/sweetyr928">유미라</a></th>
    <th><a href="https://github.com/aeujoung">정다솔</a></th>
    <th><a href="https://github.com/choiseona">최선아</a></th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/51fab285-bd79-420e-8626-c0ed8ee495e4" width="120" height="120"></td>
    <td><img src="https://github.com/user-attachments/assets/7859d594-9d43-439a-a035-af040d1b368b" width="120" height="120"></td>
    <td><img src="https://github.com/user-attachments/assets/c1abc9ca-780d-4677-825b-c18eed526fa1" width="120" height="120"></td>
    <td><img src="https://github.com/user-attachments/assets/4c45e9b6-eb90-4257-bdfb-faf5b3eacde0" width="120" height="120"></td>
    <td><img src="https://github.com/user-attachments/assets/b435b634-f676-407a-8fba-18c9bc1ace40" width="120" height="120"></td>
  </tr>
  <tr align="center">
    <td>👑 팀장</td>
    <td>부팀장</td>
    <td>BE 팀장</td>
    <td>시간 지킴이</td>
    <td>FE 팀장</td>
  </tr>
</table>


<br />