# 명령어
~~~
git restore {file}
~~~
modified된 파일을 되돌릴 수 있다.

# 예시
~~~
$ git status
On branch issue-6
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   package-lock.json
        modified:   package.json
        modified:   src/pages/Client/index.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/components/Atom/profile-section/
        src/components/Molecule/profile-section/

no changes added to commit (use "git add" and/or "git commit -a")
~~~

package.json, package-lock.json이 실수로 훼손되었을 때 복구할 수 있다.

~~~
git restore package.json package-lock.json
~~~