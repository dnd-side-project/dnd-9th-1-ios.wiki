## Commit Message
**1. Commit Message Structure**
- 기본적인 커밋 메시지 구조 (각 파트는 빈줄로 구분)
```
제목 ([Type] #Issue Subject)
(한줄 띄어 분리)
본문 (Body)
```
- **제목은 `[Type] #Issue Subject` 구조를 따른다.**

**2. Commit Type**
|Tag Name|Description|
|---|---|
|Feat|새로운 기능 추가|
|Fix|버그 해결|
|Docs|리드미 작성, 문서화 (Wiki)|
|Style|코드 format 변경 (변수명 변경)|
|Refactor|코드 개선, 리팩토링|
|Test|테스트 추가, 테스트 코드 리팩토링|
|Chore|github action으로 인한 yml 수정, project file 수정, gitignore 추가, 폴더 혹은 파일 삭제, asset 추가 등의 잡일|  

**3. Subject**
- 제목은 50글자 이내로 작성한다.
- 마침표 및 특수기호는 사용하지 않는다.
- 간결하고 요점적으로 즉, 개조식 구문으로 작성한다.

**4. Body**
- 72글자 이내로 작성한다.
최대한 상세히 작성한다. (코드 변경의 이유를 명확히 작성할수록 좋다)
어떻게 변경했는지보다 무엇을, 왜 변경했는지 작성한다.

**5. Example**
```
[Feat] #1 회원 가입 기능 구현

SMS, 이메일 중복확인 API 개발
```
참고자료: https://velog.io/@archivvonjang/Git-Commit-Message-Convention