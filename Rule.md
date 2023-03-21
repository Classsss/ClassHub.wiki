# Branch List 🔀
### 👑 master
팀장만 Push 또는 Merge 할 수 있는 Branch 입니다.<br/>
이 Branch는 현재 배포 중인 웹페이지(및 호스팅 서버)의 기준이 됩니다.<br/>

### 🧰 hotfix
'master' Branch에서 발생한 오류를 고치기 위한 Branch 입니다.<br/>
평소엔 존재하지 않습니다.

### ✔️ release
Merge 하기 위해서는 PR이 필요한 Branch 입니다.<br/>
여러 기능들이 개발된 뒤 통합되는 Branch 이며, 배포('master' Branch에 Merge) 전 테스트가 이루어집니다.<br/>

### ➕ issue-00-이슈제목
작업이 할당되면 자동으로 생성되는 Branch 입니다. (a.k.a 작업 Branch)<br/>
기능 개발은 모두 이 Branch에서 이루어지기 때문에 가장 많이 사용하게 되는 종류의 Branch 입니다.<br/>
ex) 'issue-1-버튼추가'

# Work Flow 🌊
### 1. ⛑️ 작업 할당
팀장이 Issue Tracker를 통해서 작업자에게 작업을 할당하면 해당 작업자에게 알림이 가고<br/>
자동으로 'issue-00-이슈명' Branch와 '이슈명' PR이 생성됩니다.

### 2. 🛸 Checkout
Fetch를 수행하면 새롭게 생성된 작업 Branch에서 발생한 Commit 내역을 확인 가능합니다.<br/>
해당 Branch로 Checkout 해주세요.

### 3. 🔨 기능 개발
할당 받은 작업(기능 개발, 수정, 디버깅)을 Checkout한 작업 Branch에서 수행 해주세요.<br/>
⭐ Commit은 가능한 짧은 간격으로 수행 해주세요.<br/>
⭐ Commit Message는 작업 내역을 최대한 상세하게 써주세요. (길어도 OK, but 가능한 짧게)<br/>
⭐ 수시로 Fetch 하고 'release'가 다른 팀원에 의해 업데이트 되면 Pull & Merge 해주세요.<br/>
자세한 부분은 Commit 규칙을 참고

### 4. 🌉 'release' Branch와 Merge
할당 받은 작업을 모두 끝마쳤다면 작업 Branch를 'release' Branch와 Merge 합니다.<br/>
'release' Branch는 원칙 상 직접 Merge를 하는 것이 불가능 하지만 Local 환경에서는 자유롭게 Merge가 가능합니다.<br/>
만약 Conflict가 발생한다면 Conflict 규칙을 참고

### 5. 🧪 기능 테스트
'release' Branch는 다른 팀원들이 최근에 작업한 모든 기능들과 내가 방금 개발한 기능이 함께 Merge 되어 있는 상태입니다.<br/>
따라서, 자신이 개발한 기능이 예상과는 다르게 동작하거나 오류가 발생할 수 있습니다. 정상 작동 여부를 테스트 해주세요.

### 6. ✔️ PR에 Reviewers 할당 및 Ready
기능 테스트를 정상적으로 마쳤다면 [GitHub Repository의 PR 페이지](https://github.com/Classsss/ClassHub/pulls)로 접속하세요.<br/>
자신의 작업과 연결된 PR을 확인하고 접속한 뒤 Reviewers를 할당 해주세요. (팀장 또는 관련 인원)<br/>
그리고 Ready 버튼을 눌러 주세요.

### 7. 👌 Approval!
Reviewers는 내가 작업한 코드를 확인하고 승인 여부를 결정합니다.<br/>
코드 리뷰는 가능한 회의 시간에 이루어질 예정입니다. <br/>
만약, Reviewers에 의해 Merge 되면 자동으로 Issue가 닫히고 작업 Branch가 삭제됩니다.<br/>
다음 작업이 할당되기를 기다리세요!

# Commit Rule 🏴
### Commit만 하지 말고 한 번씩 Fetch & Pull & Merge 합시다.
'release' Branch는 팀원들이 개발한 기능들이 수시로 합쳐지는 공간입니다.<br/>
가능하면 자주 Fetch 해서 'release'의 업데이트를 확인하고 Pull 한 뒤 자신이 개발하고 있는 Branch와 Merge 해주세요.<br/><br/>
만약, 내 Commit만 주구장창 하다가 최종적으로 기능을 다 개발한 다음 Merge 하면 어떤 일이 발생할까요?<br/>
Merge를 하게 되면 Conflict가 빈번하게 발생합니다. 그런데 한 번도 중간에 'release'와 Merge하지 않으면<br/>
Conflict의 규모가 겉잡을 수 없이 커지는 수가 있습니다. 이건 팀장의 경험에 기반합니다.<br/>
팀장한테 욕먹으면서 몇 시간 동안 Conflict만 해결하기 싫으면 중간 중간 'release'와 Merge 꼭 하세요.<br/><br/>

### Commit은 한 문장으로 모두 설명할 수 있을 만큼 짧은 간격으로 실시합시다.
하나의 Commit에 너무 많은 수정이 이루어지면 코드 리뷰나 디버깅이 힘들어집니다.<br/>
가능한 1~2개의 파일을 수정한 뒤 Commit 하는 것을 목표로 해봅시다.<br/><br/>
예시1) Monaco Editor 라이브러리 파일 import 및 Razor Component 생성 👎<br/>
-> "및, 그리고, 와, 또한" 등 접속어?를 써야 하는 Commit은 지양합시다.<br/><br/>
예시2) 👍<br/>
1. Monaco Editor 라이브러리 파일 import<br/>
2. Monaco Editor를 출력하는 Razor Component 생성<br/>
3. Index 페이지에 Monaco Editor 배치<br/>

-> 최대한 편집 코드 파일 가짓수를 줄이기 위함입니다. 이렇게 적어 놓고 막상 이것저것 만져 놓으면 안되겠죠?<br/><br/>

예외) 팡훈이의 코골이를 멈추게 하는 버튼을 병대집 컴포넌트에 추가<br/>
-> 버튼을 컴포넌트에 추가하는 작업과 버튼을 클릭하면 실행될 코드를 작성하는 작업으로 나눌 수 있지만 매우 자연스럽고 하나의 파일만 수정 👌
### Commit Message는 가능한 상세하게 작성합시다.<br/>
Commit Message만 보고도 정확히 어떤 작업을 어떤 의도로 한 건지 알 수 있어야 합니다.<br/><br/>
예시1) 버튼 추가 👎<br/>
예시2) 진호를 집에 안 가도록 하는 버튼을 숡 컴포넌트에 추가 👍👍👍👍<br/>

# Conflict Rule ❌
Conflict가 발생하면 아래 상황에 맞춰 행동 해주세요.
### 나는 Conflict를 고칠 줄 모른다
팀장에게 문의하세요.<br/>
### 뭔가 어마무시하게 큰 규모의 Conflict가 발생했다
무조건 무조건 팀장에게 문의하세요.<br/>
### 나는 Conflict를 고칠 줄 알지만 이 코드가 누구와 연관 된 건지 모른다
팀장이나 팀원들에게 문의하세요.<br/>
### Conflict가 발생한 부분이 누구와 연관 있는지 안다
연관된 팀원과 협의 후 Conflict 해결
### 내가 작성한 코드와 Conflict가 발생했다
이런 일은 쉽게 발생하지 않으므로 잘못 본 것일 확률이 높습니다.<br/>
팀장 및 팀원과 확인 해보세요.

# Coding Conventions
## Naming (네이밍)
### 변수, 함수, 클래스, Flag, ...

## Comment (주석)

## Bracket (괄호)

## Constant (상수)