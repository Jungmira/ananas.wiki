#github 연동 전에

* [github](https://github.com/)가입,프로젝트만들기
* git commit --global user.email "사용하는 e메일"  
* git commit --global user.name "사용하는 이름"
* git add all *
* git commit -m " "

##github 저장소 연동

* 프로젝트만들면 제일 먼저 뜨는 창 부분복사
* 엔터 누르면 아이디,비밀번호 쓰는 창이 뜬다
* 맞게 쓰고 홈페이지 새로 고침
* git clone쓰고 옆에 주소 복사 후 붙여넣기 엔터
```
 …or create a new repository on the command line
 echo "# ex1111" >> README.md
 git init
 git add README.md
 git commit -m "first commit"

 git remote add origin https://github.com/github아이디/프로젝터이름.git
 git push -u origin master
```

참고
* [ github 사이트로 데이터 연동(업로드)](http://uiandwe.tistory.com/803)
* [git - 간편 안내서](https://rogerdudler.github.io/git-guide/index.ko.html)
* [Git 서버 - 서버에 Git 설치하기](https://git-scm.com/book/ko/v2/Git-%EC%84%9C%EB%B2%84-%EC%84%9C%EB%B2%84%EC%97%90-Git-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0#_git_on_the_server)
* [생활코딩](https://opentutorials.org/course/1492/8039)

### 오류나는 경우

도움되는 사이트
* [ fatal: remote origin is already exists
[출처] [github] 로컬 프로젝트 github 프로젝트로 등록하기|작성자 고민덩어리](#  Wep Study  ****  ##  git 명령어 * [[저장소생성]] * [[버전만들기]] * [[ATOME]])
* [Permission denied (publickey). git push error  출처: http://uiandwe.tistory.com/992 [조아하는모든것]](http://uiandwe.tistory.com/992)
* [[Git] fatal: Could not read from remote repository. Please make sure you have the correct access rights and the repository exists](http://sukill.tistory.com/10)
* [Permission denied (publickey). git push error [출처] Permission denied (publickey). git push error|작성자 Junee01](http://blog.naver.com/potter777777/220739498177)
* [Permission denied (publickey)](Permission denied (publickey).)[Permission denied (publickey).](http://acet.pe.kr/500)