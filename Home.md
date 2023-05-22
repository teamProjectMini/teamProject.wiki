# 이수인(22100522), 강주영(22200016) 팀 프로젝트

##  1. 프로젝트 주제 및 설명

![img](https://cdn.pixabay.com/photo/2015/02/02/11/09/office-620822_960_720.webg)
###  1) 프로젝트 주제

가계부 관리 프로그램

### 2) 프로젝트 설명

기본 기능 : 수입과 지출을 입력 받아 기록 (일반 가계부 기능)
추가 기능 :  총 수입, 총 지출, 기록 상 잔액을 구하는 기능, 총 지출을 또래 평균과 비교하는 기능(사전에 조사한 값 사용) 구현, 지출 예정 기록

## 2. 각 함수 담당자 및 개발일정

### 1) 이수인
총 지출 및 잔액 조회 함수: 함수 계획 및 구상 5/8, 함수 구현 완료 5/22
사용자와 또래 지출 비교 함수: 함수 계획 및 구상 5/8, 함수 구현 완료 5/22 
지출 예정 기록 함수: 함수 계획 및 구상 5/8, 함수 구현 완료 5/22

### 2)강주영
CRUD :  함수 계획 및 구상 5/8, 함수 구현 완료 5/22
항목 검색기능 : 함수 계획 및 구상 5/8, 함수 구현 완료 5/22
파일 저장 및 읽어오기 :  함수 계획 및 구상 5/8, 함수 구현 완료 5/22




## 3. 각 함수의 기능
총 지출 및 잔액 조회 함수: 지출과 수입을 구분하여 총 지출을 구하고 한달 총 수입에서 지출을 뺀 나머지 금액을 사용자에게 알려준다. 
사용자와 또래 지출 비교 함수: 초등학생부터 대학생까지 대한민국 은행에서 통계내린 평균 지출을 기반으로 사용자가 평균보다 많은 소비를 하고 있는지 적은 소비를 알려줌으로써 앞으로의 방향성을 알려준다. 
지출 예정 기록 함수: 남은 기간동안 지출을 예상하고 계획함으로써 현재 남아있는 금액에서 얼마를 더 사용할 것인지 계획할 수 있는 방향을 제시한다. 또한 총 수입에서 현재까지의 지출과 예상 지출을 더한 값을 제외한 나머지 금액을 알려줌으로써 계획적으로 남은 금액을 사용할 수 있도록 한다. 

//기본기능
//리스트 출력 시 틀 출력
void print_head();
//명령어 목록 출력
int select_order();

//CRUD
//create
int add_item(item *t);
//read
void read_item(item *t);
//select (update와 delete에 사용)
int select_item(item *t[], int count);
//update
int update_item(item *t);
//delete
int delete_item(item *t[], int count);
//리스트 전체 출력
void list_item(item *t[], int count);

//가계부 기능
//분야별 지출 내역 조회
void read_item_type(item *t[], int count);

//총 지출 조회
void total_expense(item *t[], int count)
//사용자와 또래지출 비교
void compare_expense(item *t[], int count)
//지출 예정 기록
void expense_plan(item *t[], int count)

//search 기능
void search_item(item *t[], int count);

//FILE 저장 및 수정
//파일 읽기
int readfile(item *t[], FILE *f);
//파일 저장
void savefile(item *t[], int count);


## 4. 기타 정보
지출 유형 별 출력 함수 구현하였지만 메인에 구현하지 못했음
