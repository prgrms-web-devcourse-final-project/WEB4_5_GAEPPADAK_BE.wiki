Key | Type | 사용 목적 | 비고 | TTL | Version | 담당자 | Status
-- | -- | -- | -- | -- | -- | -- | --
EMAIL_AUTH:{email} | String | 이메일 검증 → 5분이내 미검증시 삭제 | 이메일 검증을 위한 인증번호가 저장되어 있어. 검증시 비교 | 5m | 1 | 김경래 | Done
POST_CARD:{postId} | {"id": 123,"title": "실시간 트렌드 요약","summary": "실시간으로 요약된 인기 키워드 관련 뉴스","thumbnailUrl": "https://example.com/image.png","keyword": "인기검색어","bucketAt": "2025-05-02T14:00:00","reportCount": 0} | 실시간/최근 조회 시 응답 속도 향상을 위한 PostCard 프리뷰 캐싱 | Post 생성 시 캐시 처리 | 24 h | 1 | 이화영 | Done
SIGNUP_UNVERIFIED:{email} | String | 이메일 인증→ 5분이내로 미인증시 회원 가입 취소 | 5분이내로 메일 인증이 되지 않은 회원정보 삭제를 위한 데이터 | 5m | 1 | 김경래 | Done
refreshToken:{email} | String(Refresh Token) | 로그인, 재발급 | 로그인 시 Redis에 저장, Access Token 재발급 시 검증을 위해 사용, 로그아웃시 삭제 | 7d | 1 | 김경래 | Done
blackList:{accessToken} | String(”logout”) | 로그아웃 | 로그아웃 시 사용자의 Access Token을 블랙리스트 처리, 재사용 방지를 위해 만료 시간 동안 Redis 유지 | 10m | 1 | 김경래 | Done
EMAIL_VERIFIED:{email} | Boolean | 이메일 인증 상태를 Redis에 저장 | 비밀번호 초기화 시, 이메일 인증 상태를 저장하여 인증된 상태인지에 대한 여부를 검증한다. | 5m | 2 | 김경래 | Done