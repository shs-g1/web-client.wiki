<문제 상황>
issue-4 branch에서 작업 중 git pull origin issue-5 명령어로 원격의 issue-5의 커밋을 로컬의 issue-4로 받아오는 실수를 했다.


***
<해결책>

1. git reflog 명령어를 통해 HEAD가 위치한 인덱스 파악한다.

2. git reset --hard HEAD@{N} (N은 인덱스)


***
<예시>
~~~
gyo ~/workspace/intern_shs/web-client [issue-4] $ git reflog

61ce074 (HEAD -> issue-4, origin/issue-5) HEAD@{0}: pull origin issue-5: Fast-forward
267c5ef (origin/issue-4) HEAD@{1}: rebase (finish): returning to refs/heads/issue-4
267c5ef (origin/issue-4) HEAD@{2}: rebase (continue): feat: issue-4-고객이 보는 페이지 구현
ac27f35 HEAD@{3}: pull --rebase (start): checkout ac27f35d6d11391eb7f1d5b8bd243298ab1d5bb7
ceedb6e HEAD@{4}: reset: moving to ceedb6edbd60f2ef184d12e4b8a38234c7944f90
ceedb6e HEAD@{5}: reset: moving to HEAD~1
0cf4cea HEAD@{6}: checkout: moving from ac27f35d6d11391eb7f1d5b8bd243298ab1d5bb7 to issue-4
ac27f35 HEAD@{7}: checkout: moving from issue-4 to ac27f35d6d11391eb7f1d5b8bd243298ab1
gyo ~/workspace/intern_shs/web-client [issue-4] $ git reset --hard HEAD@{1}
~~~