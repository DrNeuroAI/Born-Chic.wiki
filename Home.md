# Home
Born-Chic

## 팀 구성(역할 분담, Milestone)

#### 팀장
2016722079 김대현 (swslooser@naver.com) 
- 물품 등록/수정 페이지, 마이 페이지, 개인 정보 수정 페이지, 메인 페이지 기능, 영상 제작, 데이터베이스 구현, 보고서 작성

#### 팀원
2016722030 김병민 (byoungmin251@naver.com) 
- 물품 상세 페이지, 물품 관리 페이지, 물품 리스트 페이지, 회원 관리 페이지 기능, 영상 편집, 데이터베이스 구현, 보고서 작성

2016722091 최재혁 (cjaeh9770@naver.com) 
- 로그인/회원가입 페이지, 회원 관리 페이지, 메인 페이지 기능 및 UI 디자인 담당, 영상 편집, 데이터베이스 구현, 보고서 작성


***
## Environment
* Node.js express
* jquery 3.3.1
* Bootstrap 4.1.3
* MySQL

***
## 목표
### Git 공동작업 프로젝트
#### Git Milestone and Issue를 이용해 개발 진행
* 각각의 기능, 페이지별로 Milestone을 생성하고 해당 Milestone 내에 To-do를 Issue로 관리
* 공동 작업자들이 각 Issue에 대해 확인 댓글을 첨부하여 상호 검증
* Issue가 완료되면 close하여 Milestone의 진행 상황을 확인

#### 웹 기술을 활용해 인터넷 쇼핑몰 웹 애플리케이션을 개발
* Node.js express 환경에서 Intellij IDEA를 활용해 개발
* git에서 prototype 브랜치를 생성 후 git add, push, pull 을 이용해 공동 작업 효율 향상
* 마지막으로 master로 merge 후 pull request close

***
## 구현 기능
### <판매자와 관리자가 통합된 웹을 구현>
* 회원가입/로그인 (구매자, 판매자) 
* 회원정보 조회 (구매자, 판매자) 
* 회원 관리 (판매자) 
* 상품 추가/수정/삭제 (판매자) 
* 매출 통계 시각화 (판매자) 
* 상품 주문현황/판매내역 확인 (판매자) 
* 상품 조회/후기/평점시각화 (구매자) 
* 상품 구매/구매내역 확인 (구매자)

***
## 추가 기능
* Nodemailer 활용 이메일 인증 API (회원 가입 페이지, 회원 정보 수정 페이지) 
   https://nodemailer.com/about/

* Kakao 우편번호 API 서비스 (회원 가입 페이지, 회원 정보 수정 페이지) 
   https://postcode.map.daum.net/guide

* Iamport 이니시스 결제 시스템 API (장바구니 페이지, 물품 상세 페이지) 
   https://www.iamport.kr/?gclid=CjwKCAjwtdeFBhBAEiwAKOIy55F7B5p3iOHeaenBiTLB7-A51u234USOYC2XLlHcnN5AAgX4CpyuVhoC-30QAvD_BwE

* 장바구니 기능 (물품 상세 페이지, 마이 페이지)

* 검색 기능 (모든 페이지)

* 신상품, 인기상품 추천 기능 (메인 페이지)

* 배송 현황 표현 기능 (마이 페이지, 물품 관리 페이지)
