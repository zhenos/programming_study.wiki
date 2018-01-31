### git submodule
공통적으로 쓰는 라이브러리를 별도의 레포지토리로 만들어 둔 것에 링크를 걸어서, project에 합치는 것. 

### submodule을 포함한 git clone 
git clone --recursive 해당_저장소_주소

### git에 미처 branch새로 못따고 master에 작업했을 때
git fetch --all
git reset --hard origin/master

### squash
git commit squash // 최종 커밋할 때 해당 명령을 하면 불필요한 커밋은 제거된 채로 날라감 

### fix
git fix // 같은 수정에 대해서 여러번 하지 말고 한번에 처리하도록 

### 커밋을 합치고 싶으면
git rebase -i HEAD~10 // 현재 헤드로부터 과거 10개까지 합침

## 이미 푸쉬한 파일이나 디렉토리를 gitignore 설정하기
 git rm -r --cached 해당 디렉토리먕

 git add .

 git commit -m 'Removed all files that are in the .gitignore' 

 git push origin master