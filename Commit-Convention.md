<h1>Commit Message Convention</h1>
커밋 메세지는 아래와 같이 제목 / 본문으로 구성한다.

```swift
type #이슈번호: subject 
	
body
```

```swift
ex1)
💄 #27: 메인 화면 구현 

ex2)
🐛 #28: xx문제 해결

- xx로 인한 xx문제 xxx로 해결
```

<h2>1️⃣ Commit Type - Gitmoji 사용</h2>
<p><a href="https://gitmoji.dev/">gitmoji</a></p>
<p>깃모지 공식 홈페이지</p>


✨ | feat | 새로운 기능을 추가
-- | -- | --
💄 | design | UI 같은 스타일 내용을 추가하거나 업데이트
🐛 | fix | 버그 수정
📝 | docs | 문서(README나 Wiki)를 추가하거나 업데이트
🎨 | style | 코드구조 혹은 코드형식 개선합니다. (코드의 변화가 생산적인 것이 아닌 경우)
♻️ | refactor | 코드 리팩토링 (내부 로직은 변경 하지 않고 기존의 코드 개선하는 리팩토링, 줄바꿈 포함)
✅ | test | 테스트 추가, 업데이트
⚡️ | perf | 성능 향상


<ul>
<li>회의
<ol>
<li>
<p>chore로 통일사용 vs  깃모지 홈페이지에 따라 나눠서 사용</p>
<p>(제작) 🛠 chore - 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트 등 Code 변경 없는경우</p>
<p>(깃모지홈페이지) 👷 build - CI 빌드 시스템을 추가하거나 업데이트</p>
<p>(깃모지홈페이지) 📦️ package - 컴파일된 파일 또는 패키지를 추가, 업데이트</p>
</li>
<li>
<p>이외 추가하고싶은 것</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a1edf211-f338-4050-af69-61d5f66aa50a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-04-19_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.51.19.png" alt="스크린샷 2023-04-19 오후 3.51.19.png"></p>
</li>
</ol>
</li>
</ul>
<h2>2️⃣ Subject</h2>
<ul>
<li>제목은 50자를 넘기지않고, 마침표를 붙이지 않는다.</li>
<li>과거시제 사용하지 않고 명령어, 현재형을 사용한다.</li>
<li>회의
<ul>
<li>한글사용 vs 영어사용(영어사용이면 첫 글자 대문자사용)</li>
</ul>
</li>
</ul>
<h2>3️⃣ Body</h2>
<ul>
<li>선택사항이다. (모든 커밋에 body를 작성할 필요 없다.)</li>
<li>부연설명이 필요하거나 커밋 이유를 설명할 때 작성한다</li>
<li>72자를 넘기지 않고 제목과 구분되기 위해 한 칸 띄워 작성한다.</li>
<li>내용은 <strong>어떻게</strong> 변경했는지 ****보다 <strong>무엇을</strong> 변경했는지 또는 <strong>왜</strong> 변경했는지를 설명합니다.</li>
</ul>

