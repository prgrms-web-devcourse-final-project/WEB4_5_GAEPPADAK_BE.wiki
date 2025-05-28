<html>
<body>
<!--StartFragment--><h1>Git Commit Message Convention</h1>
<h2>🖤 커밋 메시지 컨벤션</h2>
<p>&lt;aside&gt;
👍</p>
<h3>1. 커밋 유형 지정</h3>
<ul>
<li>
<p>Commit 유형</p>

커밋 유형 | 의미
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
refactor | 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우


</li>
</ul>
<h3>2. 제목과 본문을 빈행으로 분리</h3>
<ul>
<li>커밋 유형 이후 제목과 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것</li>
<li>본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 &amp; 왜를 설명)</li>
</ul>
<h3>3. 제목 첫 글자는 대문자로, 끝에는 <code>.</code> 금지</h3>
<h3>4. 제목은 최대한 간결하고 직관적으로 작성</h3>
<h3>5. 자신의 코드가 직관적으로 바로 파악할 수 있다고 생각하지 말자</h3>
<h3>6. 여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기</h3>
<pre><code>- 변경 내용 1
- 변경 내용 2
- 변경 내용 3
</code></pre>
<p>&lt;/aside&gt;</p>
<h3>✅ 유의 사항</h3>
<ul>
<li>커밋 전 <code>CTRL + ALT + L</code> 적용 (코드 포맷팅 정리)</li>
<li>브랜치에서 변경 사항을 커밋으로 저장</li>
<li>명령어: <code>git add .</code> → <code>git commit -m &quot;내용&quot;</code></li>
<li>실수로 인한 Commit이 발생하지 않도록 유의</li>
</ul>
<h3>🖤 규칙에 맞는 좋은 커밋메시지를 작성해야 하는 이유</h3>
<ul>
<li>팀원과의 소통</li>
<li>편리하게 과거 추적 가능</li>
<li>나중에 실무에서 익숙해지기 위해</li>
</ul>
<h3>진행 전 팀원들과 읽어보세요!</h3>
<ul>
<li><a href="https://gggimmin-development-technology.tistory.com/18">https://gggimmin-development-technology.tistory.com/18</a></li>
</ul>
<!-- notionvc: 9ae2c728-6db6-470e-a81e-340249d8a023 --><!--EndFragment-->
</body>
</html>