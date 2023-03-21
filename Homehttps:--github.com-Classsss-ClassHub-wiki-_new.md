Welcome to the ClassHub wiki!

# Branches
**'master'**: 기본 Branch. 이 Branch를 기준으로 홈페이지가 배포 됩니다. 팀장만 Push할 수 있습니다.<br />
**'release'**: 홈페이지 배포 전 테스트를 위한 Branch<br />
**'hotfix'**: 현재 배포 중인 홈페이지('master')에서 발생한 오류를 해결하기 위한 Branch<br />
**'issue0-작업명'**: 기능을 개발하는 Branch 입니다. 기능 개발 완료 시 'release' Branch로 Merge 합니다.

# Work Flow
1. Issue를 통해 작업을 할당 받으면 새로운 Branch와 DraftPR이 생성 됩니다.
2. 작업자는 Git 상에서 Pull 한 뒤 해당 Branch로 Checkout 하고 작업을 시작합니다.
3. 작업을 완수한 후 해당 Branch를 'release' Branch와 merge 하여 정상 작동하는지 확인합니다.
4. 정상 작동이 확인되었으면 해당 DraftPR에 Reviewrs를 할당하고 (팀장 혹은 관련인) Ready 상태로 전환합니다.
5. Reviewers가 승인(approve) 후 'release' Branch에 Merge하게 되면 작업이 종료됩니다.