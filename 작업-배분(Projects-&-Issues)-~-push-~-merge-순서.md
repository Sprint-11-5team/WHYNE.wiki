1. [[Projects](https://github.com/part3-5/WHYNE/projects?query=is%3Aopen)](https://github.com/part3-5/WHYNE/projects?query=is%3Aopen) 에서 작업 보드 생성 → Issues 생성 → 개개인 할당
    - 참고 사진
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/87bb0eba-6de8-468b-aeac-ea4c2d62a380/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/85594898-75ed-4cee-9158-eef70fb0aa63/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/80255348-7b31-4fc4-bb92-c4f022f545ca/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/d40426f6-5101-4c76-9e4e-71a30865f235/image.png)
        
2. Create a branch → Branch name 생성
    - `feature/이슈번호-이슈이름`
    - 참고 사진
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/3b16c9ab-e0bf-4024-bb62-6193d03731b9/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/116f40b4-56ce-48d9-b181-c125a68ddf54/image.png)
        
3. `git fetch origin` → `git checkout feature/이슈번호-이슈이름`
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/22bb6e82-85e2-40c6-992c-1e3d91536d41/image.png)
    
4. `git add .`  → `git commit -m “Feat: 신기능 추가”` → `git push` / `git push origin feature/이슈번호-이슈이름`
    - git push 라고만 쳐도 되는 건, branch 가 그대로였을 때 기준임!
        - 헷갈린다 다른 branch 아닌가 싶다면 `git branch`
            - 현재 branch 가 `feature/이슈번호-이슈이름` 이어야 함
    - feature 다음 / 표시는 폴더구조 의미 x. 그냥 구분자임.
5. 아래 사진처럼 `base: develop` 로 PR
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/194a974c-d9c5-40bc-b2fa-1b0866ac7952/bb0ca212-413d-42c6-90a6-655132e3b719/image.png)
    
6. 코드 리뷰 → PR 승인 → PR 올린 담당자가 develop 브랜치에 Merge
    - 12/22(일)까지는 리뷰어 2명 → 이후 1명

**Commit Rules 까먹었다면 👉🏻 [[여기](https://github.com/Sprint-11-5team/WHYNE/wiki)](https://github.com/Sprint-11-5team/WHYNE/wiki)**