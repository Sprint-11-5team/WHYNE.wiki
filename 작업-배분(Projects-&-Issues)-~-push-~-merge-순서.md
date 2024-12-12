1. [[Projects](https://github.com/part3-5/WHYNE/projects?query=is%3Aopen)](https://github.com/part3-5/WHYNE/projects?query=is%3Aopen) 에서 작업 보드 생성 → Issues 생성 → 개개인 할당
    - 참고 사진
![image](https://github.com/user-attachments/assets/179b2d0a-d7b9-4106-94d0-f38a174f9e0a)
![image](https://github.com/user-attachments/assets/8ce268ea-6800-4cf9-be40-c6989529a821)
![image](https://github.com/user-attachments/assets/9ac1bbf2-7b63-4b05-990b-dd2048a5aa27)
        
2. Create a branch → Branch name 생성
    - `feature/이슈번호-이슈이름`
    - 참고 사진
![image](https://github.com/user-attachments/assets/1040e163-f274-4e14-843b-21e8b215b650)
![image](https://github.com/user-attachments/assets/a19411e1-70a6-4622-8599-686aa9ff77a7)

        
3. `git fetch origin` → `git checkout feature/이슈번호-이슈이름`
![image](https://github.com/user-attachments/assets/5957a2ec-89a6-48af-960e-3bd6c83b289e)

    
4. `git add .`  → `git commit -m “Feat: 신기능 추가”` → `git push` / `git push origin feature/이슈번호-이슈이름`
    - git push 라고만 쳐도 되는 건, branch 가 그대로였을 때 기준임!
        - 헷갈린다 다른 branch 아닌가 싶다면 `git branch`
            - 현재 branch 가 `feature/이슈번호-이슈이름` 이어야 함
    - feature 다음 / 표시는 폴더구조 의미 x. 그냥 구분자임.
5. 아래 사진처럼 `base: develop` 로 PR
![image](https://github.com/user-attachments/assets/f93a5af0-8e61-4300-82fb-bc44fbe94e70)
    
6. 코드 리뷰 → PR 승인 → PR 올린 담당자가 develop 브랜치에 Merge
    - 12/22(일)까지는 리뷰어 2명 → 이후 1명

**Commit Rules 까먹었다면 👉🏻 [[여기](https://github.com/Sprint-11-5team/WHYNE/wiki)](https://github.com/Sprint-11-5team/WHYNE/wiki)**