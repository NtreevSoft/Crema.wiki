## 준비
* https://github.com/NtreevSoft/Crema/releases 에서 최신 CremaBinaries.zip 다운로드
* C:\>에 Crema 폴더 생성
    * 예시를 위해 작업 기본 경로를 C:\Crema> 으로 지정하겠습니다.
* C:\Crema> 경로에 다운로드 받은 압축 파일을 해제
* 해제한 폴더의 이름을 bin으로 변경
   * C:\Crema\bin\crema
   * C:\Crema\bin\cremaconsole
   * C:\Crema\bin\cremadev
   * C:\Crema\bin\cremaserver
   * etc ...
* C:\Crema> 경로에 repo 폴더를 생성

## 서버 저장소 생성
    bin\cremaserver\cremaserver.exe init repo --force

![init](./Images/QuickStart/init.png)

## 서버 구동
    bin\cremaserver\cremaserver.exe run repo default
![run](./Images/QuickStart/run.png)

## 클라이언트 실행 및 접속
* C:\Crema\bin\crema\crema.exe 을(를) 실행
* 가운데 "접속 정보 추가"를 클릭
* 접속 정보를 입력후 "생성" 클릭
  * 기본 계정과 암호는 admin / admin
* 생성한 접속 정보 선택후 "접속" 클릭

![connection](./Images/QuickStart/login.gif)

또는 명령줄에서 실행해서 바로 접속 가능

    bin\crema\crema.exe --address crema://admin:admin@localhost/default
![connect_crema](./Images/QuickStart/connect_crema.png)


## 타입 생성
* 상단에 타입 탭 클릭
* 타입 탐색기에서 default 항목 선택후 마우스 우클릭
* 팝업 메뉴에서 "새 타입" 클릭
* 새 타입 대화 상자에서 타입에 사용될 타입멤버를 추가후 "생성" 클릭

![new-type](./Images/QuickStart/new-type.gif)

## 테이블 생성
## 테이블 데이터 입력
## 코드 및 바이너리 데이터 생성


## 응용 프로그램에서의 사용

