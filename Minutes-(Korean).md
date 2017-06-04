***

이 페이지는 한국어로 작성된 페이지입니다. <p>
세종대학교 2017 오픈소스SW개론 4조의 진행 상황을 적고 있습니다. <br>
기본적으로 회의는 매 강의 시간 전과 후에 짧게 이루어졌으며, <br>
긴 회의가 필요한 경우 스터디룸을 예약하여 회의를 하였습니다. <br>
그 외에도 카카오톡을 통해 의견을 물으며 결정된 사항도 포함되어 있습니다. <p>
Github 업데이트 사항은 팀원들에 의해 작성된 Issues와 최종적으로 master에 Merge된 Pull requests를 기반으로 작성하였습니다. <p> 

<a href="https://cloud.githubusercontent.com/assets/26589915/26750616/6b8606b0-4862-11e7-981b-a0d7fc26cb27.PNG">
 <p align="center">
  <img src="https://cloud.githubusercontent.com/assets/26589915/26750616/6b8606b0-4862-11e7-981b-a0d7fc26cb27.PNG"></img> </a>

***

## DATES
* [2017.05.01](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-01)<br>
* [2017.05.02](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-02)<br>
* [2017.05.02 ~ 2017.05.07](https://github.com/ekdud014/OSS_pacman/wiki/Minutes#2017-05-02--2017-05-07)<br>
* [2017.05.08](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-08)<br>
* [2017.05.09](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-09)<br>
* [2017.05.18](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-18)<br>
* [2017.05.19](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-19)<br>
* [2017.05.20](https://github.com/ekdud014/OSS_pacman/wiki/Minutes#2017-05-20)<br>
* [2017.05.21](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-21)<br>
* [2017.05.22](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-22)<br>
* [2017.05.24](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-24)<br>
* [2017.05.25](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-25)<br>
* [2017.05.26](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-26)<br>
* [2017.05.28](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-28)<br>
* [2017.05.29](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-29)<br>
* [2017.05.30](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-05-30)<br>
* [2017.06.01](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-06-01)<br>
* [2017.06.02](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-06-02)<br>
* [2017.06.03](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-06-03)<br>
* [2017.06.04](https://github.com/ekdud014/OSS_pacman/wiki/Minutes-(Korean)#2017-06-04)<br>

## 2017. 05. 01.
기반이 되는 프로젝트 최종 확정 https://github.com/patriciateroltolsa/Pacman <br>
기존의 주제는 유지하되, 기반 프로젝트를 변경하여 확정함. <br>
기반 프로젝트의 빌드 문제 (Visual Studio 2010에서 컴파일 오류) <br>
프로젝트에 사용된 벡터 일괄 초기화 기능 (C++11 컴파일러 이상일 때 가능) <br>
→ C++ 컴파일러 이상의 IDE (Integrated Development Environment) 사용 <br>
팀장 박다영 학생의 Issues 작성 ‘[License](https://github.com/patriciateroltolsa/Pacman/issues/2)’ → GPL 3.0을 사용한다는 답변을 받음. </p>

## 2017. 05. 02
> 나예지 : updateMonster, keyPressed, display, keyUp <br>
이소정 : reshape, resetGame, resultsDisplay, drawpacman <br>
이승연 : drawFood, gameOver, init, drawLaberynth <br>
박다영 : keyOperations, foodEaten, drawMonster, welcomeScreen <p>

소스 코드 분석. 각자 함수를 맡아서 코드 분석. <br>
main 함수 공통 분석 / 변수와 헤더는 각자 필요한 경우 분석하기로 결정. <br>
기능 추가할 사항 논의 : 고스트의 속도 문제, 고스트의 알고리즘 문제, 사운드 추가, 벽 충돌 처리 기능, 게임 종료 문제, 게임 레벨 추가. <p>
**학술정보원 7층 7번 스터디룸 16 : 25 ~ 18 : 14 <p>**

## 2017. 05. 02 ~ 2017. 05. 07
개인별 분담 소스 코드 분석. <p>

## 2017. 05. 08
Github 프로젝트 생성 (현재 TEST 페이지). 팀장 박다영 학생이 팀원 전원 초대 <br>
https://github.com/ekdud014/OSS_4 <p>

## 2017. 05. 09
### 회의 주제
문서화 작업 / 코드 수정(주석, 변수명 등) 분야를 나누어 할 사항 정리. <br>
각자 기능 구현할 것 결정. <p>

### 회의 결정 사항
일반적 Github 개요. ([bootstrap](https://github.com/twbs/bootstrap) 참고) <br>
해결할 문제 : 벽을 통과하는 문제, 통로를 지나는데 도트를 먹지 않는 문제. <br>
기능 추가 및 변경 사항 : 1인칭 구현. Monster → Ghost, Food → dot로 이름 변경. 사운드 추가. <br>
헤더 관련 : OpenGL 함수들 관련은 main에 남겨둘 것. 중복 사용 헤더로 빼기. <br>
문서화 작업 관련 : 주석 오타 수정 및 삭제. 머리 주석 추가. 게임 조작법. 게임 설명. 환경 설정. <br>
README 관련 : SW를 어떻게 설치하는지, 자동화된 테스트를 어떻게 실행하는지, 코드를 어떻게 사용하는지, 프로젝트를 어떻게 기여할 수 있는지에 대한 사항 추가. <p>
**학술정보원 7층 11번 스터디룸 11:52 ~ 13:15 <p>**

## 2017. 05. 18
팀 저장소 재 생성 (기존 프로젝트에서 Fork한 형태로 수정하여 재 생성) 
https://github.com/ekdud014/OSS_pacman <p>

### Github 업데이트 사항
> 헤더 나누기 (branch_seungyeon1) <p>
맵 3D 화 (branch_dayoung1, branch_sojeong1) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/1  <p>

### 프로젝트 기여 결정 사항
* 문서화 작업 (README 작성) <br>
* 바닥 만들기 (map클래스에 넣기) <br>
* 조명 넣기 <br>
* 팩맨 & 몬스터 3D 구현 <br>
* 점수 보여주도록 넣기 <br>
* 배경음악 / 효과음 추가 <br>
* 레벨 추가 (기존 레벨보다 쉬운 버전) <p>

## 2017. 05. 19
### 팀 브랜치 규칙
* 개인의 마스터 브랜치 (merge되기 전까지 수정할 것) <br>
branch_name1, branch_name2, branch_name3 … <br>
* 기능 추가 <br>
    * 처음 만든 기능 (EX. sound) <br>
    new_sound1_name <br>
    * 기능에 추가되는 경우 <br>
    add_sound2_name, add_sound3_name… <br>
* 개인의 마스터 브랜치에 합치기 전에 테스트 <br>
test_name1, test_name2, test_name3… <br>
* 버그 수정 (EX. draw 관련 버그) <br>
bug_draw_name1, bug_draw_name2, bug_draw_name3… <p>

### Github 업데이트 사항
> README 추가 (add_README1_Yeji) <br>
https://github.com/ekdud014/OSS_pacman/pull/7 <p>
사운드 기능 추가 (new_sound1_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/8 <p>

## 2017. 05. 20
브랜치에 버전 추가 논의 <br>
SDL 라이브러리 사용 논의. 사운드 재 시작 오류 발견 및 수정. <br>
README 수정 사항 논의 : 라이브러리 추가(OpenGL & SDL) 및 실행 환경 설명 추가. <p>

### Github 업데이트 사항
> 3D 바닥 추가 (new_floor1_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/13 <p>
README 추가 (add_README2_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/15 <p>

## 2017. 05. 21
### 브랜치 규칙 변경 사항 <br>
개인의 마스터 브랜치는 Git에서 작업할 수 있으므로 <br>
Github의 개인의 마스터 브랜치를 따로 사용하지 않기로 결정. <br>
→ https://github.com/ekdud014/OSS_pacman/pull/18 <p>

### Github 업데이트 사항
> Issues 추가. Issues의 라벨 추가. Project 추가 <p>
2D 및 3D 화면 분할 (new_screen2_sojeong) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/14 <p>
주석 수정 (add_comment1_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/17 <p>
사운드 버그 수정 (add_sound2_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/22 <p>
Pacman 입 움직이기 기능 추가 (new_pacman_sojeong) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/23 <p>

## 2017. 05. 22 (PACMAN DAY)
카테고리 브랜치 및 브랜치 작명 규칙 논의 <br>
→ https://github.com/ekdud014/OSS_pacman/issues/30 <p>

### Github 업데이트 사항
> 포인트 누적 오류 수정 (bug_point1_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/25 <p>
대문자 및 소문자 구별 없이 이동 가능하도록 수정 및 종료 기능 추가 (add_keyfunc1_yeji) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/28 <p>
게임 재시작 오류 수정 (bug_restart1_yeji) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/26 <p>

## 2017. 05. 24
3D 시점 수정 작업 <p>

## 2017. 05. 25
### Github 업데이트 사항
> 팩맨 3D 시점 추가 (add_viewpoint3_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/31 <p>

### 앞으로 할 일 <br>
* 2D 화면 내의 고스트 되살리기 <br>
* 3D 화면 카메라 회전 <br>
* 3D 화면 위로 2D 맵 올리기 <p>

## 2017. 05. 26
Version 1.0 추가. <br>
점수 표시 및 목숨 추가 논의. <br>

### Github 업데이트 사항
> 팩맨 레벨 추가 (add_map2_sojeong) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/34 <p>

## 2017. 05. 28
### Github 업데이트 사항
> Pacman 충돌 처리 (add_hitwall1_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/35 <p>

## 2017. 05. 29
게임 승리 및 레벨 업 사운드 추가 논의. <br>

**앞으로 할 일** <br>
게임 기회 3번 이후의 기능 논의 <br>
조명 추가. README 추가 (사운드 출처). 주석 수정.<p>

## 2017. 05. 30
### Github 업데이트 사항
> 점수 표시 및 목숨 추가 (add_life1_yeji) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/37 <p>
3D 화면 위로 2D 화면 (맵) 이동 (add_map3_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/39 <p>
README (게임 방법 및 실행 환경 설명) 추가 (add_README3_yeji) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/38 <p>

## 2017. 05. 31
### Github 업데이트 사항
> 게임 승리 및 레벨 업 사운드 추가 (add_sound3_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/40 <p>
3D 화면의 팩맨 이동 방법 변경 (add_viewpoint4_sojeong) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/41  <p>

## 2017. 06. 01
Version 2.0 추가. <br>

### Github 업데이트 사항
> 맵의 색상 변경 (add_color1_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/44  <p>
3D 화면의 팩맨 이동 방법 변경에 따른 카메라 시점 변경 (add_viewpoint5_dayoung)  <br>
→ https://github.com/ekdud014/OSS_pacman/pull/42  <p>
3D 화면 내의 2D 화면 보더 길이 수정 (add_map4_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/45 <p>

## 2017. 06. 02
주석 추가 사항 및 코드 작성 시 줄바꿈 규칙 논의. <br>
Github Wiki 추가 사항 논의. <p>

### Github 업데이트 사항
> 3D 화면 조명 추가 (add_color2_sojeong) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/46 <p>
3D 화면 조명 추가 보완 (add_color3_seungyeon) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/47 <p>
주석 추가 및 코드 작성 통일 (Comment) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/55 <p>

**학술정보원 7층 1번 스터디룸 14 : 00 ~ 17 : 55 <br>**
**학술정보원 7층 12번 스터디룸 20 : 15 ~ 21 : 55 <p>**

## 2017. 06. 03
Github Wiki의 Simulation과 Minutes 항목 추가. <p>

### Github 업데이트 사항
> README 업데이트 (add_README4_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/58 <p>

## 2017. 06. 04
프로젝트 최종 제출.

### Github 업데이트 사항
> README 업데이트 (출처추가, README) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/65 <p>
버그 수정 (Bug) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/59 <p>
프로젝트 홈페이지 추가 (add_page1_dayoung) <br>
→ https://github.com/ekdud014/OSS_pacman/pull/62 <p>