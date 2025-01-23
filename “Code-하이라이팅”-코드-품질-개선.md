<html>
<body>
<!--StartFragment--><h2>🍀 왜 개선하나요?</h2>
<p>처음에는 코드 하이라이팅 관련 코드가 복잡하고 가독성이 떨어져, 오랜 시간이 지나면 저조차도 코드의 의도를 파악하기 어려웠습니다. 이를 해결하기 위해 명확한 코드 품질 기준을 정립하고, 누구나 쉽게 이해할 수 있는 구조로 개선하여 유지보수성을 높이고자 했습니다.</p>
<p>품질 개선은 CS 원리와도 밀접한 연관이 있습니다. 예를 들어, 중복 코드를 제거하거나 매직 넘버를 상수로 대체하는 작업은 소프트웨어 엔지니어링 원칙(SOLID) 중 단일 책임 원칙(SRP)을 준수하는 것이며, 데이터 구조와 알고리즘의 적절한 선택은 성능 최적화와 직결됩니다.</p>
<p>결과적으로, 코드 품질 개선은 단순히 규칙을 따르는 것을 넘어, CS의 기본 원리를 실천하며 협업을 용이하게 하고 코드의 확장성과 안정성을 높이는 과정입니다.</p>

<br/>

<h2>🍀 코드 품질 측정 기준</h2>
<p>여러가지 SonarCloud, Code Climate, DeepSource 등등 여러 도구가 있지만, 설정하고 연동을 해야한다.</p>
<p>하지만, 계속 무언가를 추가하기 싫었다.</p>
<p>그래서 나만의 기준을 만들고 이를 기반으로 개선 정도를 점수로 수치화하려고 한다.</p>
<p>해당 글을 참고해서 기준을 정하였습니다. 밑의 말이 참 와닿았습니다.</p>
<ul>
<li><a href="https://frontend-fundamentals.com/code/">좋은 코드의 기준</a></li>
</ul>
<pre><code>**&quot;좋은 프론트엔드 코드는 변경하기 쉬운 코드&quot;**
</code></pre>

<br/>

<h3>✏️ 최씨의 기준표</h3>
<blockquote>
<p><strong>중복 및 불필요한 코드</strong></p>
<ul>
<li>3번 이상 반복되는 로직: 10점</li>
<li>불필요한 조건문: 10점</li>
<li>안 쓰이는 코드: 10점</li>
</ul>
<p><strong>파일 구조 및 명명</strong></p>
<ul>
<li>파일 구조 명확성: 10점</li>
<li>이름 명명의 직관성: 10점</li>
</ul>
<p><strong>유지보수성</strong></p>
<ul>
<li>매직 넘버/문자 제거: 10점</li>
<li>단일 책임 원칙 준수: 10점</li>
</ul>
<p><strong>가독성</strong></p>
<ul>
<li>맥락 줄이기 (5점)</li>
<li>구현 상세 추상화 (5점)</li>
<li>코드 스타일 일관성 (5점)</li>
</ul>
<p><strong>성능 및 안정성</strong></p>
<ul>
<li>비동기 처리: 10점</li>
<li>메모리 누수 방지: 5점</li>
</ul>
</blockquote>

<br/>

<h2>🍀 기존 “Code 하이라이팅” 코드 품질 수치화.</h2>
<p>위에서 정한 기준으로 AI에게 내 코드에 점수를 매겨달라고 했다.</p>
<p>🤖 <strong>AI 코드 품질 평가</strong></p>
<p><strong>1. 중복 및 불필요한 코드</strong></p>
<ul>
<li><strong>3번 이상 반복되는 로직 (10점)</strong>:
<ul>
<li><code>selectedBlockStartLine</code>, <code>selectedBlockLength</code>, <code>selectedBlockType</code>와 관련된 로직이 <code>CodeContent.tsx</code>와 <code>CodeViewer.tsx</code>에서 반복적으로 사용되고 있음. 이를 유틸 함수로 분리할 수 있음. <strong>점수</strong>: 6/10</li>
</ul>
</li>
<li><strong>불필요한 조건문 (10점)</strong>:
<ul>
<li>조건문이 단순하지 않거나 중복으로 사용된 부분 없음. 다만, <code>CodeContent.tsx</code>에서 <code>selectedBlockType</code> 관련 조건문이 더 간결하게 리팩토링될 수 있음. <strong>점수</strong>: 8/10</li>
</ul>
</li>
<li><strong>안 쓰이는 코드 (10점)</strong>:
<ul>
<li>사용되지 않는 변수나 함수는 없으며, 불필요한 import도 보이지 않습니다. <strong>점수</strong>: 10/10</li>
</ul>
</li>
</ul>
<hr>
<p><strong>2. 파일 구조 및 명명</strong></p>
<ul>
<li><strong>파일 구조 명확성 (10점)</strong>:
<ul>
<li>기능별로 컴포넌트와 유틸, 스타일 파일이 명확히 나뉘어 있음. <code>utils</code>와 같은 폴더 구조가 잘 활용됨. <strong>점수</strong>: 10/10</li>
</ul>
</li>
<li><strong>이름 명명의 직관성 (10점)</strong>:
<ul>
<li>함수, 변수, 컴포넌트의 이름이 기능과 목적을 명확히 나타냄.<strong>점수</strong>: 10/10</li>
</ul>
</li>
</ul>
<hr>
<p><strong>3. 유지보수성</strong></p>
<ul>
<li><strong>매직 넘버/문자 제거 (10점)</strong>:
<ul>
<li>CSS에서 색상 코드, 컴포넌트에서 <code>1000ms</code>와 같은 값들이 하드코딩되어 있음. 이를 상수로 관리하면 유지보수성이 향상될 것. <strong>점수</strong>: 7/10</li>
</ul>
</li>
<li><strong>단일 책임 원칙 준수 (10점)</strong>:
<ul>
<li>대부분의 컴포넌트가 단일 역할을 수행하고 있으나, <code>CodeViewer.tsx</code>에서 렌더링 로직과 비즈니스 로직(parseHighlight 관련)이 결합되어 있습니다. 분리 가능성이 있음. <strong>점수</strong>: 8/10</li>
</ul>
</li>
</ul>
<hr>
<p><strong>4. 가독성</strong></p>
<ul>
<li><strong>맥락 줄이기 (5점)</strong>:
<ul>
<li>코드 내 맥락을 줄이기 위해 로직 분리가 필요한 부분이 있으며, 복잡한 조건문이나 계산식을 함수로 추출하면 가독성이 개선될 여지가 있습니다. <strong>점수</strong>: 4/5</li>
</ul>
</li>
<li><strong>구현 상세 추상화 (5점)</strong>:
<ul>
<li>세부 구현 로직을 별도 함수로 분리한 부분이 많지만, <code>CodeViewer.tsx</code>의 <code>parseHighlight</code> 관련 로직을 더욱 추상화할 여지가 있습니다. <strong>점수</strong>: 4/5</li>
</ul>
</li>
<li><strong>코드 스타일 일관성 (5점)</strong>:
<ul>
<li>Prettier와 ESLint 규칙이 적용된 것으로 보이며, 스타일 일관성이 유지됩니다. <strong>점수</strong>: 5/5</li>
</ul>
</li>
</ul>
<hr>
<p><strong>5. 성능 및 안정성</strong></p>
<ul>
<li><strong>비동기 처리 (10점)</strong>:
<ul>
<li>비동기 처리 로직이 많이 포함되어 있지는 않음. 다만, 타이머(<code>setTimeout</code>)가 적절히 정리되고 있어 문제가 없음.<strong>점수</strong>: 10/10</li>
</ul>
</li>
<li><strong>메모리 누수 방지 (5점)</strong>:
<ul>
<li>모든 비동기 작업 및 이벤트 리스너가 적절히 정리되고 있음. 메모리 누수 가능성 없음.<strong>점수</strong>: 5/5</li>
</ul>
</li>
</ul>
<hr>
<p><strong>최종 점수</strong></p>

평가 항목 | 점수
-- | --
중복 및 불필요한 코드 | 24/30
파일 구조 및 명명 | 20/20
유지보수성 | 15/20
가독성 | 13/15
성능 및 안정성 | 15/15
합계 | 87/100


<p>개선 목표 점수 = 100점</p>
<p>100점이라고 해서 완벽하다는 것은 아니고, 최소한의 품질이 100점이라고 생각한다.</p>

<br/>

<h2>🍀 개선 과정</h2>
<h3>✏️ <strong>Props Drilling 지우기</strong></h3>
<p>처음 코드를 짤때는  CodeViewer 컴포넌트를 상단에 두고 밑의 하위 2개의 컴포넌트(LineNumbers, CodeContent)를 불러오는 구조를 이뤘다.</p>
<p>하지만, <code>CodeViewer</code> → <code>CodeContent</code> 이렇게 <strong>Props Drilling</strong> 이 되는 문제가 있었다.</p>
<p>기존 <code>CodeViewer.tsx</code></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/d476fc86-ea16-4f28-a41e-e6800e35e149/image.png" alt="image.png"></p>
<ul>
<li>위 사진을 보면 selectedBlockLength, selectedBlockStartLine, selectedBlockType 이 3개 속성을 <code>CodeContent</code> 컴포넌트로 보낸다.</li>
</ul>
<p>기존 <code>CodeContent.tsx</code></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/bf2ffbfa-ca14-4933-9644-712830ee7e58/image.png" alt="image.png"></p>
<ul>
<li>위에서 받아온 3개 속성이 getClassNames 함수 변수로 그대로 다시 들어간다.</li>
<li>Props Drilling이다. 이는 부모 컴포넌트와 자식 컴포넌트 사이에 결합도가 생겼다는 표시이다.\</li>
<li>그래서 이걸 굳이 2개의 컴포넌트로 나누지 않고 CodeContent 부분을 부모 컴포넌트로 올려서 Props Drilling을 없앴다.</li>
</ul>
<p><strong>Props Drilling을 지운 <code>CodeContent.tsx</code></strong></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/4fc284b2-41da-4d4e-afc6-d3d9ceb3a481/image.png" alt="image.png"></p>
<ul>
<li><code>CodeContent</code> 컴포넌트를 없애고 <code>CodeViewer</code> 컴포넌트로 합쳐졌다.</li>
</ul>

<br/>

<h3>✏️ <strong>매직 넘버/문자 제거 (7/10점)</strong></h3>
<ul>
<li>애니메이션 지속  시간 상수화</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/50fca821-f829-4dce-9d4e-a9033c2f8bc5/6ea7dfee-206b-49b0-8369-ab41c0a63db9.png" alt="image.png"></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/47224a3c-375c-4602-b29c-325496338781/image.png" alt="image.png"></p>

<br/>

<h3>✏️ <strong>customhook, 유틸함수, 타입분리 등 기능별로 분리.</strong></h3>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/1efbabca-4c17-4ee7-82e4-545c187cb215/406055037-8f693dcf-1dec-49ca-b82e-01c6889d4798.png" alt="406055037-8f693dcf-1dec-49ca-b82e-01c6889d4798.png"></p>
<p>• 기존에는 components, styles, utils로만 이루어져 있었던 것을 폴더 구조를 더 나누고 추가하였다. utils에 함수들도 더 추가되었다.</p>
<p>커스텀훅: <code>useDiffCodeAnimate.ts</code></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/7918abbf-020c-4b14-87f3-78dcab5f66b6/image.png" alt="image.png"></p>
<p>계산 로직: <code>getParsedCodeLineList.ts</code></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/5cd9fc7c-5757-46d6-9de0-a87fd5e8ae30/image.png" alt="image.png"></p>
<p>타입: <code>types/index.ts</code></p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/09eb5f25-425f-42b5-8637-1a242d0a9794/image.png" alt="image.png"></p>

<br/>

<h3>✏️ <strong>구현 상세 추상화하기(선언형)</strong></h3>
<ul>
<li>기존에는 &quot;UI 렌더링 로직&quot;, &quot;계산 로직&quot;, &quot;데이터 처리 로직&quot; 이 3가지가 한 파일 안에서 다 처리가 됐었다.</li>
<li>코드 양이 엄청 길지도 않았고, 구현 데드라인을 지키기 위해서 급급히 짜다보니 생긴 문제다.</li>
<li>다시 보니, 파싱하는 코드 처리이다보니 길이는 짧아도 조건문이 복잡해서 어떤 방식으로 돌아가는지 바로 이해가 되지 않았다. 그래서 조건문 계산 로직들을 다 함수로 분리하고, 데이터 처리하는 것도 커스텀 훅으로 관리하여 해당 3가지를 다 기능별로 분리하였다. 이후 선언형으로 해당 함수들을 불러오기만 하고 처리하게 하여서, 좀 더 코드의 의미가 명확해지고 가독성이 좋아졌다.</li>
</ul>

<br/>

<h3>✏️ <strong>index.ts로 export를 관리. import 경로를 줄여 가독성 향상 + 추상화</strong></h3>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/fda57956-20a0-4fe5-81ba-5246551b203e/406062051-672d1b11-c727-4bd3-9ccb-67f13c31bceb.png" alt="406062051-672d1b11-c727-4bd3-9ccb-67f13c31bceb.png"></p>

<br/>

<h2>🍀 결과</h2>
<p>분리된 최종 구조.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/c5327149-68f0-435c-836c-a7bd6fb090ed/image.png" alt="image.png"></p>
<ul>
<li>추상화, 중복 코드 제거, 파일 구조 정리, 유지보수성 향상, 가독성 개선</li>
<li>코드 품질 점수 100점으로 향상</li>
<li>유지보수성, 가독성 향상으로 “변경하기 쉬운 코드”로  개선.</li>
</ul>

<br/>

<p><strong>🌐 참고 링크</strong></p>
<ul>
<li><a href="https://frontend-fundamentals.com/code/">https://frontend-fundamentals.com/code/</a></li>
</ul>
<!-- notionvc: e01f1c16-ee8e-46fd-a7ae-9ba7d055c83b --><!--EndFragment-->
</body>
</html>