# 브랜치(Branch)
> 1. master branch : 
> 배포(Release) 이력을 관리하기 위해 사용. 즉, 배포 가능한 상태만을 관리한다.
> 2. develop branch :
> 아래에서 설명할 feature 브랜치들을 병합하는 브랜치
> 3. feature branch :
> 새로운 기능 개발 및 버그 수정이 필요할 때마다 ‘develop’ 브랜치로부터 분기한다. feature 브랜치에서의 작업은 기본적으로 공유할 필요가 없기 때문에, 자신의 로컬 저장소에서 관리한다.
> 개발이 완료되면 ‘develop’ 브랜치로 병합(merge)하여 다른 사람들과 공유한다.

=> 더 자세한 내용 : [블로그 링크](https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)

***

# Feature Branch workflow

> 0. 개발해야 할 내용을 issue에 작성한다.
>
> 1. 로컬 저장소에서 develop 브랜치로 이동한다. 
> `$ git checkout develop`
> 2. origin(원격저장소)에 있는 코드를 가져온다.
> `$ git pull origin develop`

``` 
(pull은 fetch+merge) 
git fetch : 원격 저장소의 변경 사항(commit) 들을 로컬저장소로 가져온다. (commit 내역을 가져온다)
git merge   : 원격 저장소의 변경사항을 가져와 로컬에 병합한다.
``` 

> 3. feature 브랜치를 새로만든다.   
>` $ git checkout -b feature/#1`_`test `   

**> <<코드 작업 진행>>    **

> 4. 스테이징 영역에 파일 올리기 (꼭 변경한 파일을 하나하나 add하기! 충돌 방지를 위해서)   
`$ git add mainactivity.java`   
> 5. 작업한 코드를 remote repository에 저장한다.   
`$ git commit -m "테스트 작업을 했어요"`   
> 6. push한다.   
`$ git push -u origin feature/#1`_`test`   
(-u는 branch 첫 사용일때)   
> 7. git hub에서 pull request를 작성한다.   
```pull request에 개발한 내용을 자세히 적는다.   
GitHub 페이지에서 “Pull requests” 버튼을 누른 후, File changed 탭에서 변경 내용을 확인한다.   
코드가 적절하면 Conversation 탭으로 이동하여 “Confirm merge”를 하면 중앙 원격 코드 베이스에 병합(merge)된다. 
(꼭 Develop branch에 MERGE 해주세요!)
병합 후 브랜치를 지워도 됩니다!  
```

=> [참고 블로그](https://gmlwjd9405.github.io/2017/10/27/how-to-collaborate-on-GitHub-1.html)

# 특정 브랜치만 클론을 받고 싶다!
 `git clone -b {branch_name} --single-branch {저장소 URL} ` <br>
 ( ex - git clone -b develop --single-branch https://github.com/CBNU-DoReMiFa/stop_and_flight.git )
