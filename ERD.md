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

<li>
<p>keyword_metric_hourly: 플랫폼·시간대별 검색량·점수 기록</p>
💡INDEX(<code>bucket_at</code>, <code>score</code>) - Top 10 추출에 효율적

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK bucket_at | datetime | 생성시각(1시간단위) |  
PK platform | varchar | 출처(GOOGLE_TREND,  NAVER_NEWS) |  
PK keyword_id FK | bigint | 키워드 Foreign Key |  
volume | int | 1시간 동안 검색량 총합(Default: 0) |  
score | int | Volume과 같은 값 |  
(default: 0) |   |   |  
FK post_id | bigint | 포스트 Foreign Key | ✅
rank_delta | double | 순위 변화량 (Default: 0) |  
novelty_ratio | double | 신규 소스 비율 (Default: -1) |  
weighted_novelty | double | 비율에 가중치 반영 (Default: -1) |  
no_post_streak | int | 연속 Post 생성 없음 (시간) (Default: -1) |  
low_variation | boolean | 최종 Post 생성 제외 여부(Default:False) |  
</li>

<li>
<p>post: 자체 포스트(AI 요약)</p>

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK id | bigint | id |  
title | varchar | 포스트 제목 |  
summary | text | 포스트 줄거리 |  
thumbnail_url | text | 썸네일 이미지 URL | ✅
bucket_at | datetime | 발행 시각(매시 정각) |  
report_count | int | 신고 수(Default: 0) |  
created_at | datetime | 생성시각(auto) |

</li>

<li>
<p>post_keyword: N:N 포스트-키워드 (키워드 검색용)</p>

속성 | 타입 | 설명
-- | -- | --
PK post_id FK | bigint | 포스트 Foreign Key
PK keyword_id FK | bigint | 키워드 Foreign Key
</li>

<li>
<p>post_metric_hourly: 포스트의 시계열 클릭·좋아요(시간축)</p>

속성 | 타입 | 설명
-- | -- | --
PK post_id FK | bigint | 포스트 Foreign Key
PK bucket_at | datetime | 1시간 단위 시각
click_count | int | 클릭 횟수(default:0)
like_count | int | 좋아요 수(Default: 0)
</li>

<li>
<p>source: 원본 출처 소스</p>
💡INDEX(<code>platform</code>, <code>fetched_at</code>)

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK fingerprint | binary(32) | 소스 링크(SHA-256(normalized_url)) |  
normalized_url | VARCHAR(500) | 소스 링크 - 사람이 읽을 때 필요 |  
title | varchar | 소스 제목 |  
description | text | 소스 설명 |  
thumbnail_url | text | 썸네일 이미지 URL | ✅
published_at | datetime | 발행 시각 |  
platform | varchar | 플랫폼 (NAVER_NEWS, YOUTUBE) |  
created_at | datetime | 생성시각(auto) |  

</li>

<li>
<p>post_source: N:N 포스트-소스</p>

속성 | 타입 | 설명
-- | -- | --
PK post_source_id | bigint | id
post_id FK | bigint | 포스트 Foreign Key
fingerprint FK | binary(32) | 소스 Foreign Key

</li>

<li>
<p>keyword_source: 소스-키워드</p>

속성 | 타입 | 설명
-- | -- | --
PK keyword_source_id | bigint | id
PK fingerprint FK | binary(32) | 소스 Foreign Key
PK keyword_id FK | bigint | 키워드 Foreign Key

</li>

<li>
<p>comment: 댓글</p>
💡주의: soft-delete

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK id | bigint | id |  
post_id FK | bigint | 포스트 Foreign Key |  
member_id FK | uuid | 사용자 Foreign Key |  
body | text | 댓글 내용 |  
like_count | int | 좋아요 수(Default: 0) |  
is_hidden | boolean | 관리자 조치(Default: F) |  
deleted_at | datetime | 사용자 삭제시각(soft-delete) | ✅
created_at | datetime | 생성시각(auto) |  
updated_at | datetime | 업데이트시각(auto) |  

</li>

<li>
<p>comment_like: 댓글 좋아요</p>

속성 | 타입 | 설명
-- | -- | --
PK comment_id FK | bigint | 댓글 Foreign Key
PK member_id FK | uuid | 사용자 Foreign Key
created_at | datetime | 생성시각(auto)

</li>

# (Current)Ver 2.0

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

<li>
<p>keyword_metric_hourly: 플랫폼·시간대별 검색량·점수 기록</p>
💡INDEX(<code>bucket_at</code>, <code>score</code>) - Top 10 추출에 효율적

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK bucket_at | datetime | 생성시각(1시간단위) |  
PK platform | varchar | 출처(GOOGLE_TREND,  NAVER_NEWS) |  
PK keyword_id FK | bigint | 키워드 Foreign Key |  
volume | int | 1시간 동안 검색량 총합(Default: 0) |  
score | int | Volume과 같은 값 |  
(default: 0) |   |   |  
FK post_id | bigint | 포스트 Foreign Key | ✅
rank_delta | double | 순위 변화량 (Default: 0) |  
novelty_ratio | double | 신규 소스 비율 (Default: -1) |  
weighted_novelty | double | 비율에 가중치 반영 (Default: -1) |  
no_post_streak | int | 연속 Post 생성 없음 (시간) (Default: -1) |  
low_variation | boolean | 최종 Post 생성 제외 여부(Default:False) |  

</li>

<li>
<p>post: 자체 포스트(AI 요약)</p>
💡주의: soft-delete

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK id | bigint | id |  
title | varchar | 포스트 제목 |  
summary | text | 포스트 줄거리 |  
thumbnail_url | text | 썸네일 이미지 URL | ✅
bucket_at | datetime | 발행 시각(매시 정각) |  
deleted_at | datetime | 사용자 삭제시각(soft-delete) | ✅
report_count | int | 신고 수(Default: 0) |  
created_at | datetime | 생성시각(auto) |  

</li>

<li>
<p>post_keyword: N:N 포스트-키워드 (키워드 검색용)</p>

속성 | 타입 | 설명
-- | -- | --
PK post_id FK | bigint | 포스트 Foreign Key
PK keyword_id FK | bigint | 키워드 Foreign Key

</li>

<li>
<p>post_metric_hourly: 포스트의 시계열 클릭·좋아요(시간축)</p>

속성 | 타입 | 설명
-- | -- | --
PK post_id FK | bigint | 포스트 Foreign Key
PK bucket_at | datetime | 1시간 단위 시각
click_count | int | 클릭 횟수(default:0)
like_count | int | 좋아요 수(Default: 0)

</li>

<li>
<p>source: 원본 출처 소스</p>
💡INDEX(<code>platform</code>, <code>fetched_at</code>)

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK fingerprint | binary(32) | 소스 링크(SHA-256(normalized_url)) |  
normalized_url | VARCHAR(500) | 소스 링크 - 사람이 읽을 때 필요 |  
title | varchar | 소스 제목 |  
description | text | 소스 설명 |  
thumbnail_url | text | 썸네일 이미지 URL | ✅
published_at | datetime | 발행 시각 |  
platform | varchar | 플랫폼 (NAVER_NEWS, YOUTUBE) |  
created_at | datetime | 생성시각(auto) |  

</li>

<li>
<p>post_source: N:N 포스트-소스</p>

속성 | 타입 | 설명
-- | -- | --
PK post_source_id | bigint | id
post_id FK | bigint | 포스트 Foreign Key
fingerprint FK | binary(32) | 소스 Foreign Key

</li>

<li>
<p>keyword_source: 소스-키워드</p>

속성 | 타입 | 설명
-- | -- | --
PK keyword_source_id | bigint | id
PK fingerprint FK | binary(32) | 소스 Foreign Key
PK keyword_id FK | bigint | 키워드 Foreign Key

</li>

<li>
<p>comment: 댓글</p>
💡주의: soft-delete

속성 | 타입 | 설명 | Nullable
-- | -- | -- | --
PK id | bigint | id |  
post_id FK | bigint | 포스트 Foreign Key |  
member_id FK | uuid | 사용자 Foreign Key |  
body | text | 댓글 내용 |  
like_count | int | 좋아요 수(Default: 0) |  
is_hidden | boolean | 관리자 조치(Default: F) |  
deleted_at | datetime | 사용자 삭제시각(soft-delete) | ✅
created_at | datetime | 생성시각(auto) |  
updated_at | datetime | 업데이트시각(auto) |  
report_count | int | 신고 수(Default: 0) |  

</li>

<li>
<p>comment_like: 댓글 좋아요</p>

속성 | 타입 | 설명
-- | -- | --
PK comment_id FK | bigint | 댓글 Foreign Key
PK member_id FK | uuid | 사용자 Foreign Key
created_at | datetime | 생성시각(auto)

</li>

<li>
<p>post_report: 포스트 신고</p>
💡UNIQUE: <code>post_id</code>, <code>report_id</code>

속성 | 타입 | 설명
-- | -- | --
PK post_report_id | bigint | id
post_id FK | bigint | 포스트 Foreign Key
reporter_id FK | uuid | 사용자 Foreign Key
reason | varchar | 이유(BAD_CONTENT
(Default: BAD_CONTENT) |   |  
etc_reason | text | 기타(ETC) 사유
status | varchar | 상태(PENDING
(Default: PENDING) |   |  
created_at | datetime | 생성시각(auto)
updated_at | datetime | 업데이트시각(auto)

</li>

<li>
<p>comment_report: 댓글 신고</p>
💡UNIQUE: <code>comment_id</code>, <code>report_id</code>

속성 | 타입 | 설명
-- | -- | --
PK comment_report_id | bigint | id
comment_id FK | bigint | 댓글 Foreign Key
reporter_id FK | uuid | 사용자 Foreign Key
reason | varchar | 이유(BAD_CONTENT
(Default: BAD_CONTENT) |   |  
etc_reason | text | 기타(ETC) 사유
status | varchar | 상태(PENDING
(Default: PENDING) |   |  
created_at | datetime | 생성시각(auto)
updated_at | datetime | 업데이트시각(auto)

</li>

# Backlog

<li>
<p>bookmark: 키워드 북마크</p>

속성 | 타입 | 설명
-- | -- | --
PK member_id FK | uuid | 사용자 Foreign Key
PK keyword_id FK | bigint | 키워드 Foreign Key
push_enabled | boolean | 푸시 알림 설정 (Default: F)
created_at | datetime | 생성시각(auto)

</li>

<li>
<p>sentiment: 키워드 감성분석</p>
💡UNIQUE (<code>keyword_id</code>, <code>analysis_date</code>) : 하루 1개만 생성

속성 | 타입 | 설명
-- | -- | --
PK sentiment_id | bigint | id
keyword_id FK | bigint | 키워드 Foreign Key
analysis_date | date | 분석날짜
pos_score | decimal | 긍정 감성 지수
neg_score | decimal | 부정 감성 지수
neu_score | decimal | 중립 감성 지수

</li>

<li>
<p>keyword_alias: 동의어 키워드</p>
💡Usecase: 현재 TOP10 키워드가 <code>alias_id</code> 인 경우 <code>JOIN keyword_alias</code> 로 canonical을 찾고, 최종 집계는 canonical 기준으로 묶어 계산

속성 | 타입 | 설명 | CASCADE
-- | -- | -- | --
PK canonical_id FK | bigint | 대표 키워드 |  
키워드 Foreign Key | ON DELETE CASCADE |
| <code>PK</code> alias_id <code>FK</code> | bigint | 대표에 묶이는 변형 단어</li>
키워드 Foreign Key | ON DELETE CASCADE |
| reason | varchar | <code>LOWERCASE</code> , <code>ABBREV</code>, <code>TRANSLITERATION</code>, <code>MANUAL</code> |  |
| created_at | datetime | 생성시각(auto) |  |
</li>

<li>
<p>topic: 주제</p>

속성 | 타입 | 설명
-- | -- | --
PK code | varchar | 주제 (POPULAR
title | varchar | 한글 제목
created_at | datetime | 생성시각(auto)

</li>

<li>
<p>topic_subscription: 주제 구독</p>

속성 | 타입 | 설명
-- | -- | --
PK member_id FK | uuid | 사용자 Foreign Key
PK topic FK | varchar | 주제 Foreign Key
created_at | datetime | 생성시각(auto)

</li>

<li>
<p>weekly_report: 주간 리포트</p>
💡INDEX: <code>member_id</code>, <code>topic</code>, <code>created_at</code>

속성 | 타입 | 설명
-- | -- | --
PK weekly_report_id | bigint | id
member_id FK | uuid | 사용자 Foreign Key
topic FK | varchar | 주제 Foreign Key
file_path | varchar | 파일 위치(S3 key 등)
created_at | datetime | 생성시각(auto)

</li>
</body>
</html>