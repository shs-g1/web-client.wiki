# 설명

## 1. 터미널에서 프로젝트 루트로 위치한다.
~~~
ls -al
~~~ 
<img width="908" alt="image" src="https://github.com/shs-g1/web-client/assets/104045973/77b63823-4c44-4937-addc-86d8e9fff43c">

## 2. .git 폴더로 이동한다. .git 폴더에서 hooks 폴더로 이동한다.
~~~
cd .git
cd hooks
~~~
<img width="872" alt="image" src="https://github.com/shs-g1/web-client/assets/104045973/61c78e0f-4c0c-49a4-8d7e-b0053b5a6f9d">
<img width="905" alt="image" src="https://github.com/shs-g1/web-client/assets/104045973/41e389ea-c74b-46e2-8efa-992b770ca9a1">

## 3.  파일을 수정한다.

~~~
vim post-update.sample
~~~

### 수정 전

~~~
#!/bin/sh
#
# An example hook script to prepare a packed repository for use over
# dumb transports.
#
# To enable this hook, rename this file to "post-update".

exec git update-server-info
~~~

### 수정 후
~~~

~~~



# 참고
https://git-scm.com/book/ko/v2/Git%EB%A7%9E%EC%B6%A4-Git-Hooks
https://hyperconnect.github.io/2021/06/14/auto-deployment.html
https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=loverman85&logNo=221271298638