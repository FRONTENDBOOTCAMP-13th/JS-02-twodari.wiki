# Twodari

- 팀 투다리 프로젝트의 wiki페이지에 오신 것을 환영합니다! 

- README에서는 다루지 않은, 다음과 같은 요소들이 기록되어 있습니다.

  - 팀 스크럼 회의록
  - 상세 개발 일정
  - 팀 규칙
  - 컨벤션

<br>
<br>

# 프로젝트 멤버

<div align="center">

|                                       **최동환**<br>스크럼 마스터                                       |                                           **정유진**<br>팀원                                            |                                           **김지연**<br>팀원                                            |                                           **남상호**<br>팀원                                            |
| :-----------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| <img src="https://github.com/user-attachments/assets/e3ecc70d-c8ff-40d2-a21d-a166366a9fd8" width="120"> | <img src="https://github.com/user-attachments/assets/ebbf00c6-2d5e-4a55-a503-2affac66f0e6" width="120"> | <img src="https://github.com/user-attachments/assets/acbd8500-a5bc-4c86-b4bc-e7feaed19c87" width="120"> | <img src="https://github.com/user-attachments/assets/095b73b0-e945-401d-a51a-daa948d1165f" width="120"> |
|                                 [@dong-fa](https://github.com/dong-fa)                                  |                               [@Yujin0528](https://github.com/Yujin0528)                                |                                [@ji-yeoni](https://github.com/ji-yeoni)                                 |                            [@Estacionales](https://github.com/Estacionales)                             |
|                                          UI & East Room                                           |                                          UI & West Room                                           |                                            Start & South Room                                            |                                         Start & End & North Room                                          |

</div>

<br>
<br>

# 컨벤션

---

## 1. Git Commit

**`커밋 메세지 : 설명 #이슈 번호`**

**ex ) `remove : 로그인 페이지 파일 삭제 #1`**

| **커밋메시지** | **이슈 설명** |
| --- | --- |
| init : | 초기 프로젝트 설정 |
| feat : | 기능 추가 및 기존 기능 변경 |
| remove : | 파일 또는 코드 삭제 |
| fix : | 버그 및 오류 수정 |
| docs : | 문서 관련 수정 (예: [README.md](http://readme.md/), json 파일), 라이브러리 설치 (코드 수정 없음) |
| style :  | CSS 등 사용자 UI 디자인 변경 |
| refactor : | 코드 리팩토링 (기능 변화 없음) |
| test :  | 테스트 코드 추가, 삭제, 변경 (제품 코드 수정 없음) |
| ci :  | npm 모듈 설치 등 CI 관련 작업 |
| chore : | 빌드 수정, 패키지 매니저 설정 등 운영 코드 변경 없음 |
| src : | 이미지, 아이콘 등 소스파일 추가 및 수정 |
| rename : | 파일 혹은 폴더명 수정 또는 이동 |
| comment : | 필요한 주석 추가 및 변경 |

<br>
<br>

## 2. Git Branch

**`feature/이슈번호-기능/ 해당 개발자 이름`**

**ex ) `feature/2-login/jiyeon`**

- main: 배포 가능한 안정적인 코드.
- dev: 최신 개발 상태를 유지하는 브랜치.
- feature: 새로운 기능 개발을 위한 브랜치.
- release: 배포 준비 중인 브랜치.
- hotfix: 긴급 수정이 필요한 버그를 처리하는 브랜치.

<br>
<br>

## 3. Git PR

```markdown
## PR 유형
- [] 새로운 기능 추가
- [] 버그 수정
- [] CSS 등 사용자 UI 디자인 변경
- [] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [] 코드 리팩토링
- [] 주석 추가 및 수정
- [] 문서 수정
- [] 테스트 추가, 테스트 리팩토링
- [] 빌드 부분 혹은 패키지 매니저 수정
- [] 파일 혹은 폴더명 수정
- [] 파일 혹은 폴더 삭제

## PR 체크리스트
<!-- PR이 다음 요구 사항을 충족하는지 확인하세요. -->
- [] 커밋 메시지 컨벤션에 맞게 작성했습니다.
- [] 변경 사항에 대한 테스트를 했습니다.(버그 수정/기능에 대한 테스트).

### PR 상세

## 이슈
<!-- 이슈 키워드와 함께 #을 입력한 후 이슈 번호를 선택해주세요. -->
<!-- 에시 : resolves #1 -->
resolves #
```



<br>
<br>


## 4. Code


**`code 변수명 명명방식`**

| 코드 컨벤션 | 컨벤션 설명 | 예시 |
| --- | --- | --- |
| 변수 / 함수 | 카멜 케이스 (camelCase) | `userName`, `calculateTotal` |
| 클래스 | 파스칼 케이스 (PascalCase) | `UserAccount`, `PaymentProcessor` |
| 이벤트 함수 | on + 이벤트 명 | `onClick`, `onSubmit`, `onButtonClick` |
| 인터페이스 | I + 이름 | `interface IComponent { }` |
| 타입 별칭 | T + 이름 | `type TUserInfo = { }` |

<br>

**`code 작성방식 : 화살표 함수 사용`**

```jsx
if (a == 100) return true;

if (a == 100) {
  return true;
}

const App = function () {. -> 기본 funtioin 사용 ❌
  return <h1>Hello</h1>;
}; 

const App = () => <h1>Hello</h1>;  -> 화살표 함수 사용 ✅
```


<br>
<br>

## 5. File Naming

파일 네이밍은 `snake_case` 로 작성 

**ex ) `main_banner_xl_01.webp`**

<br>
<br>
