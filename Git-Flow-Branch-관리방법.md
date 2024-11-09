## Branch 구조
```txt
main   # 배포용 브랜치. 최종 안정화된 코드만 포함.
└── develop     # 개발용 브랜치. 모든 작업 브랜치가 이곳으로 통합됨.
          ├── AL/이름     # 알고리즘 개발 개별 작업 브랜치 (예: AL/sehyeon, AL/gutae)
          │
          └── CR/이름     # 크롤링 개발 개별 작업 브랜치 (예: CR/yunseong)
          │
          └── UI/이름     # 앱 UI/UX 개발 개별 작업 브랜치 (예: UI/~)
```

## Github 협업 순서
```shell
# 처음 작업 (한번만 수행)
1. git clone 을 통해 현재 repository를 개인 pc로 불러옴
2. git checkout -b (작업 파트)/(이름) # (예: AL/sehyeon), -b : 브랜치 생성 옵션
# 브랜치를 생성하더라도 push를 안해주면 repo에 반영이 안되기 때문에 아무런 파일 이나 생성해서 push 해주기
 
# 이후 작업 (중요!! 특정 작업 이전에 pull 이 최우선 되어야 함)
1. git checkout develop
2. git pull origin develop # develop 의 내용을 pull 해와서 다른 팀원들의 변경사항 최신화 하기

3. git checkout (개인 작업 브랜치) # 최신화된 develop 브랜치를 작업 브랜치에 병합해 충돌이 있는지 확인
4. git merge develop

# 기타 개인 작업 이후
2-1. git add . # 개인이 작업한 파일의 변경 사항 모두를 반영 (단, 삭제 한 파일은 반영 X)
2-2. git add -A # 개인이 작업한 파일의 변경 사항 모두를 반영 (삭제 한 파일도 반영)

3. git commit -m "(코멘트)"
4. git push origin (개인 작업 브랜치) # (예: git push origin AL/sehyeon)

# Github 에서 Pull Request (PR) 생성
- GitHub 리포지토리의 Pull requests 탭에서 New pull request를 클릭
- base 브랜치는 develop, compare 브랜치는 작업 브랜치로 설정하고 PR을 생성
- PR 제목과 설명을 작성하고, 필요한 경우 팀원들에게 코드 리뷰 요청 가능

# 이후 최종 병합

```