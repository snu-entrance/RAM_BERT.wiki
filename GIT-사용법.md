아는거 있음 추가해주세요
@Aiden-Jeon @rninjeong

### 참고 자료
- https://nolboo.kim/blog/2013/10/06/github-for-beginner/
- http://rumblefish.tistory.com/65

### 1. branch 새로 만들기
- `git checkout -b ${new_branch_name}`

### 2. branch 이동하기
- `git checkout ${new_branch_name}`

### 3. 로컬 branch를 원격 branch에 push하기
- `git add ${변경 파일}`
- `git commit -m ${변경 내역}`
- `git push origin ${new_branch_name}`

### 4. 원격에 적용된 작업 내용 로컬에 반영하기
- `git pull`
- `git pull origin ${원격 브랜치 이름}`

### 5. gitignore 활용
- .gitignore를 만들어두면, 해당 파일들은 무시된다. ex) *.pyc, *.json ...