## Git Flow

- **main: 프로젝트 최종 브랜치. 삭제하지 않는다.**
- **hotfix: 긴급한 버그나 에러를 수정할 때 생성한다. 최신 main 브랜치에서 직접 만든다.**
- **develop: 최종 개발 브랜치. 프론트와 백의 코드를 통합하는 브랜치이다. 삭제하지 않는다.**
    - **develop-front: 프론트엔드의 코드가 병합되는 브랜치이다.**
    - **develop-backend: 백엔드의 코드가 병합되는 브랜치이다.**
    - **feature branches: Issue별 기능 단위로 생성되는 브랜치이다. 해당 기능 작성이 완료되면, 각각 분야에 맞는 develop-xxx 브랜치에 머지한다. 머지되면 삭제한다.**

<br>
    
![image](https://github.com/woowacourse-teams/2023-celuveat/assets/90550065/026dad1f-56ae-44e4-a5bd-2d1d2203298e)
