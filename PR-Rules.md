<h2>PR (Pull Request) 규칙</h2>
<ol>
<li><strong>PR 제목과 설명</strong>:
<ul>
<li>제목: 간결하게 변경 사항을 설명 (e.g., <code>Feat: &quot;로그인 기능 구현&quot;</code>)</li>
<li>본문: 어떤 이유로 어떤 변경을 했는지 상세히 작성, 관련 이슈나 참고 자료 첨부</li>
</ul>
</li>
<li><strong>PR 사이즈</strong>:
<ul>
<li>작은 단위의 PR을 권장. 하나의 기능이나 버그 수정에 집중.</li>
</ul>
</li>
<li><strong>리뷰어 지정</strong>:
<ul>
<li>PR 후 디스코드에 멘션해 리뷰 요청</li>
<li>~ 12/22(일) 리뷰어 2명 → 12/23(월) 리뷰어 1명</li>
<li>리뷰 후 승인을 받아야 머지 가능</li>
</ul>
</li>
<li><strong>Merge Policy</strong>:
<ul>
<li>승인 받은 PR은 담당자가 머지</li>
<li>merge 방식은 기본 설정대로</li>
</ul>
</li>
</ol>
<p><a href="https://velog.io/@ye-ji/Git-PR-%EC%9E%98-%EC%93%B0%EB%8A%94-%EB%B0%A9%EB%B2%95">https://velog.io/@ye-ji/Git-PR-잘-쓰는-방법</a></p>
<h3>Commit Rules</h3>
<p>&lt;aside&gt;
💡</p>

Feat | 새로운 기능을 추가할 경우
-- | --
Style | CSS 등 사용자 UI 디자인 변경
Fix | 버그를 고친 경우
Refactor | 프로덕션 코드 리팩토링
Test | 테스트 추가, 테스트 리팩토링 (프로덕션 코드 변경 X)
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
Comment | 필요한 주석 추가 및 변경
Docs | 문서를 수정한 경우
Chore | 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우 (프로덕션 코드 변경 X)
</aside> |  


<ul>
<li>
<p>참고 자료</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/8ee57d60-f126-434c-a163-dd24140a6077/image.png" alt="image.png"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/549c7fc3-265d-4c08-8372-0f9382a3232e/image.png" alt="image.png"></p>
<p><a href="https://github.com/codeit-bootcamp-frontend/11-Sprint-Mission/pull/319#issuecomment-2513413227">https://github.com/codeit-bootcamp-frontend/11-Sprint-Mission/pull/319#issuecomment-2513413227</a></p>
<p><a href="https://github.com/gyoogle/tech-interview-for-developer/blob/master/ETC/Git%20Commit%20Message%20Convention.md">https://github.com/gyoogle/tech-interview-for-developer/blob/master/ETC/Git Commit Message Convention.md</a></p>
</li>
</ul>
<!-- notionvc: dbde801c-9a6e-4988-869b-5d7cd9348e01 -->