![UniScope - Architecture](https://github.com/user-attachments/assets/42bfba67-dbe3-4374-8460-9a35e04bdf12)

사용자는 gabia에서 구매한 도메인을 통해 Vercel Edge Network로 접속.<br>
프론트엔드 서버에서 발생하는 모든 API 요청은 AWS에 구축된 API 서버로 전달됨.<br>
<br>
백엔드 서버는 API 서버와 크롤러 서버로 구성됨.<br>
API 서버는 Blue/Green 무중단 배포 환경으로 구성되어 NGINX를 통해 트래픽 분산.<br>
데이터 크롤링 시 robots.txt를 준수.
 