![image](https://github.com/user-attachments/assets/f6dd45fa-84e6-4c67-a8d7-bf09abd09a77)
![image](https://github.com/user-attachments/assets/3f638712-2e05-457d-9daf-1b87ac199571)
![image](https://github.com/user-attachments/assets/5639a908-44ef-48fc-bb30-b4969204ad88)

# Updated Log
날짜 | 변경 사항 | 담당자
-- | -- | --
25.04.29 | source 테이블 fetched_at → published_at | @이화영
25.04.29 | source 테이블 description 추가 | @이화영
25.04.30 | keyword_source 관계형 테이블 추가(조회성능최적화) | @이화영
25.04.30 | keyword_metric_hourly에 post_id 추가 & keyword_post_hourly 테이블 삭제 | @이화영
25.04.30 | keyword_metric_hourly에 분석 지표(rank_delta, novelty_ratio, weighted_novelty, consecutive_hours, low_variation ) 추가 | @이화영
25.05.13 | comment에 report_count 추가, report_post, report_comment 테이블 추가, post에 delete_at 추가 | @이화영
25.05.13 | report_post, report_comment의 reason에 enum 추가 | @김하연
25.05.19 | comment_report 및 post_report애 etc_reason 추가 | @이하은

# Ver 1.0

<html>
<body>
<!--StartFragment--><ul>
<li>
<p>member : 사용자</p>
💡탈퇴 시 email, nickname 마스킹 처리


속성 | 타입 | 설명 | Unique Key | Nullable
-- | -- | -- | -- | --
PK id | uuid | 아이디 |   |  
email | varchar | 이메일 | ✅ |  
password_hash | varchar | 비밀번호 |   |  
nickname | varchar | 닉네임 | ✅ |  
birth_date | date | 생년월일 |   |  
role | varchar | 역할(USER, ADMIN, BLACK) |   |  
(Default: USER ) |   |   |   |  
email_verified | boolean | 이메일 인증 여부(default: F) |   |  
delete_at | datetime | 삭제 시각 |   | ✅
created_at | datetime | 생성시각(auto) |   |  
updated_at | datetime | 업데이트시각(auto) |   |  
</li>
<li>
<p>keyword: 키워드</p>

속성 | 타입 | 설명 | Unique Key
-- | -- | -- | --
PK id | bigint | id(auto-increment) |  
text | varchar | 키워드(한글 기준) | ✅
created_at | datetime | 생성시각(auto) |  
</li>

</body>
</html>
</body>
</html>