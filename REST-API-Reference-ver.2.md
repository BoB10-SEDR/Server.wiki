# REST API Reference
- Version : 1.0.0


## 전제조건
- api url 제일 앞은 "/v1 " 기본적으로 포함되어 있다.

## 메인
### Device
|Members|Descriptions|
|-|-|
|**GET** /devices|[전체 장비 리스트 조회](#전체-장비-리스트-조회-get-devices)|
|**GET** /devices/{device_idx}|[장비 정보 조회](#장비-정보-조회-get-devicesdevice_idx)|
|**POST** /devices|[장비 등록](#장비-등록-post-devices)|
|**PUT** /devices/{device_idx}|[장비 정보 수정](#장비-정보-수정-put-devicesdevice_idx)|
|**DELETE** /devices/{device_idx}|[장비 정보 삭제](#장비-정보-삭제-delete-devicesdevice_idx)|
|**GET** /devices/categories|[장비 카테고리 리스트 조회](#장비-카테고리-리스트-조회-get-devicescategories)|
|**GET** /devices/categories/{category_idx}|[장비 카테고리 정보 조회](#장비-카테고리-정보-조회-get-devicescategoriescategory_idx)|
|**POST** /devices/categories|[장비 카테고리 등록](#장비-카테고리-등록-post-devicescategories)|
|**PUT** /devices/categories/{category_idx}|[장비 카테고리 정보 수정](#장비-카테고리-정보-수정-put-devicescategoriescategory_idx)|
|**DELETE** /devices/categories/{category_idx}|[장비 카테고리 정보 삭제](#장비-카테고리-정보-삭제-delete-devicescategoriescategory_idx)|
|**GET** /devices/environments|[장비 환경구성 리스트 조회](#장비-환경구성-리스트-조회-get-devicesenvironments)|
|**GET** /devices/environments/{environment_idx}|[장비 환경구성 정보 조회](#장비-환경구성-정보-조회-get-devicesenvironmentsenvironment_idx)|
|**POST** /devices/environments|[장비 환경구성 등록](#장비-환경구성-등록-post-devicesenvironments)|
|**PUT** /devices/environments/{environment_idx}|[장비 환경구성 정보 수정](#장비-환경구성-정보-수정-put-devicesenvironmentsenvironment_idx)|
|**DELETE** /devices/environments/{environment_idx}|[장비 환경구성 정보 삭제](#장비-환경구성-정보-삭제-delete-devicesenvironmentsenvironment_idx)|
|**GET** /devices/count|[전체 장비 개수 조회](#전체-장비-개수-조회-get-devicescount)|
|**GET** /devices/unregistered|[미등록 장비 리스트 조회](#미등록-장비-리스트-조회-get-devicesunregistered)|
|**GET** /devices/{device_idx}/modules|[장비에 속한 모듈 리스트 조회](#장비에-속한-모듈-리스트-조회-get-devicesdevice_idxmodules)|
|**GET** /devices/logs/count|[전체 장비에서 발생되는 로그 수 통계 조회](#전체-장비에서-발생되는-로그-수-통계-조회-get-deviceslogscount)|
|**GET** /devices/{device_idx}/logs/count|[특정 장비에서 발생되는 로그 수 통계 조회](#특정-장비에서-발생되는-로그-수-통계-조회-get-devicesdevice_idxlogscount)|
|**GET** /devices/logs/attack|[전체 장비에서 발생되는 공격 유형별 로그 통계 조회](#전체-장비에서-발생되는-공격-유형별-로그-통계-조회-get-deviceslogsattack)|
|**GET** /devices/{device_idx}/logs/attack|[특정 장비에서 발생되는 공격 유형별 로그 통계 조회](#특정-장비에서-발생되는-공격-유형별-로그-통계-조회-get-devicesdevice_idxlogsattack)|
|**GET** /devices/{device_idx}/policies|[특정 장비에서 적용된 대응 정책 리스트 조회](#특정-장비에서-적용된-대응-정책-리스트-조회-get-devicesdevice_idxpolicies)|
|**GET** /devices/{device_idx}/policies/activate|[특정 장비에서 활성화 되어 있는 대응 정책 리스트 조회](#특정-장비에서-활성화-되어-있는-대응-정책-리스트-조회-get-devicesdevice_idxpoliciesactivate)|
|**GET** /devices/{device_idx}/policies/inactivate|[특정 장비에서 비활성화 되어 있는 대응 정책 리스트 조회](#특정-장비에서-비활성화-되어-있는-대응-정책-리스트-조회-get-devicesdevice_idxpoliciesinactivate)|
|**GET** /devices/{device_idx}/policies/recommand|[특정 장비에서 추천하는 대응 정책 리스트 조회](#특정-장비에서-추천하는-대응-정책-리스트-조회-get-devicesdevice_idxpoliciesrecommand)|
|**GET** /devices/logs|[전체 장비의 로그 리스트 조회](#전체-장비의-로그-리스트-조회-get-deviceslogs)|
|**GET** /devices/{device_idx}/logs|[특정 장비의 로그 리스트 조회](#특정-장비의-로그-리스트-조회-get-devicesdevice_idxlogs)|
|**GET** /devices/{device_idx}/checklists|[특정 장비에 추천하는 점검 테스트 리스트 조회](#특정-장비에-추천하는-점검-테스트-리스트-조회-get-devicesdevice_idxchecklists)|
|**POST** /devices/live|[장비 생존 여부 확인](#장비-생존-여부-확인-get-deviceslive)|


### Module
|Members|Descriptions|
|-|-|
|**GET** /modules|[전체 모듈 리스트 조회](#전체-모듈-리스트-조회-get-modules)|
|**GET** /modules/{module_idx}|[모듈 정보 조회](#모듈-정보-조회-get-modulesmodule_idx)|
|**POST** /modules|[모듈 등록](#모듈-등록-post-modules)|
|**PUT** /modules/{module_idx}|[모듈 정보 수정](#모듈-정보-수정-put-modulesmodule_idx)|
|**DELETE** /modules/{module_idx}|[모듈 정보 삭제](#모듈-정보-삭제-delete-modulesmodule_idx)|
|**GET** /modules/categories|[모듈 카테고리 리스트 조회](#모듈-카테고리-리스트-조회-get-modulescategories)|
|**GET** /modules/categories/{category_idx}|[모듈 카테고리 정보 조회](#모듈-카테고리-정보-조회-get-modulescategoriescategory_idx)|
|**POST** /modules/categories|[모듈 카테고리 등록](#모듈-카테고리-등록-post-modulescategories)|
|**PUT** /modules/categories/{category_idx}|[모듈 카테고리 정보 수정](#모듈-카테고리-정보-수정-put-modulescategoriescategory_idx)|
|**DELETE** /modules/categories/{category_idx}|[모듈 카테고리 정보 삭제](#모듈-카테고리-정보-삭제-delete-modulescategoriescategory_idx)|
|**GET** /modules/count|[전체 모듈 개수 조회](#전체-모듈-개수-조회-get-modulescount)|
|**GET** /modules/unregistered|[미등록 모듈 리스트 조회](#미등록-모듈-리스트-조회-get-modulesunregistered)|
|**GET** /modules/logs/count|[전체 모듈에서 발생되는 로그 수 통계 조회](#전체-모듈에서-발생되는-로그-수-통계-조회-get-moduleslogscount)|
|**GET** /modules/{module_idx}/logs/count|[특정 모듈에서 발생되는 로그 수 통계 조회](#특정-모듈에서-발생되는-로그-수-통계-조회-get-modulesmodule_idxlogscount)|
|**GET** /modules/logs/attack|[전체 모듈에서 발생되는 공격 유형별 로그 통계 조회](#전체-모듈에서-발생되는-공격-유형별-로그-통계-조회-get-moduleslogsattack)|
|**GET** /modules/{module_idx}/logs/attack|[특정 모듈에서 발생되는 공격 유형별 로그 통계 조회](#특정-모듈에서-발생되는-공격-유형별-로그-통계-조회-get-modulesmodule_idxlogsattack)|

### Policy
|Members|Descriptions|
|-|-|
|**GET** /policies|[전체 대응 정책 리스트 조회](#전체-대응-정책-리스트-조회-get-policies)|
|**GET** /policies/{policy_idx}|[대응 정책 정보 조회](#대응-정책-정보-조회-get-policiespolicy_idx)|
|**POST** /policies|[대응 정책 등록](#대응-정책-등록-post-policies)|
|**PUT** /policies/{policy_idx}|[대응 정책 정보 수정](#대응-정책-정보-수정-put-policiespolicy_idx)|
|**DELETE** /policies/{policy_idx}|[대응 정책 정보 삭제](#대응-정책-정보-삭제-delete-policiespolicy_idx)|
|**POST** /policies/{policy_idx}/activate|[대응 정책 적용](#대응-정책-적용-post-policiespolicy_idxactivatedevice_idx)|
|**POST** /policies/{policy_idx}/activate|[대응 정책 해제](#대응-정책-해제-post-policiespolicy_idxinactivatedevice_idx)|
|**GET** /policies/{policy_idx}/download|[대응 정책 파일 다운로드(미구현)](#대응-정책-파일-다운로드-get-policiespolicy_idxdownload)|
|**GET** /policies/{policy_idx}/devices|[대응 정책별 적용가능한 장비 리스트 조회(논의필요)](#대응-정책별-적용가능한-장비-리스트-조회-get-policiespolicy_idxdevices)|

### Checklist
|Members|Descriptions|
|-|-|
|**GET** /checklists|[전체 점검 항목 리스트 조회](#전체-점검-항목-리스트-조회-get-checklists)|
|**GET** /checklists/{checklist_idx}|[점검 항목 정보 조회](#점검-항목-정보-조회-get-checklistschecklist_idx)|
|**POST** /checklists|[점검 항목 등록](#점검-항목-등록-post-checklists)|
|**PUT** /checklists/{checklist_idx}|[점검 항목 정보 수정](#점검-항목-정보-수정-put-checklistschecklist_idx)|
|**DELETE** /checklists/{checklist_idx}|[점검 항목 정보 삭제](#점검-항목-정보-삭제-delete-checklistschecklist_idx)|
|**POST** /checklists/{checklist_idx}/activate|[점검 항목 테스트](#점검-항목-테스트-post-checklistschecklist_idxactivate)|
|**GET** /checklists/{checklist_idx}/download|[점검 항목 파일 다운로드](#점검-항목-파일-다운로드-get-checklistschecklist_idxdownload)|
|**GET** /checklists/{checklist_idx}/devices|[점검 항목별 적용가능한 장비 리스트 조회](#점검-항목별-적용가능한-장비-리스트-조회-get-checklistschecklist_idxdevices)|
|**GET** /checklists/{checklist_idx}/policies|[점검 항목별 적용가능한 대응 정책 리스트 조회](#점검-항목별-적용가능한-대응-정책-리스트-조회-get-checklistschecklist_idxpolicies)|
|**GET** /checklists/logs|[점검 항목 로그 리스트 조회](#점검-항목-로그-리스트-조회-get-checklistslogs)|
|**GET** /checklists/logs/{logs_idx}|[점검 항목 로그 정보 조회](#점검-항목-로그-정보-조회-get-checklistslogslog_idx)|

### Dashboard
|Members|Descriptions|
|-|-|
|**GET** /dashboard/statistics|[데시보드 통계지수 조회](#데시보드-통계지수-조회-get-dashboardstatistics)|
|**GET** /dashboard/logs|[데시보드 시간별 전체 로그 개수 조회](#데시보드-시간별-전체-로그-개수-조회-get-dashboardlogs)|
|**GET** /dashboard/logs/attack|[데시보드 공격 유형별 로그 정보 조회](#데시보드-공격-유형별-로그-정보-조회-get-dashboardlogsattack)|
|**GET** /dashboard/logs/group|[데시보드 구성별 로그 비율 조회](#데시보드-구성별-로그-비율-조회-get-dashboardlogsgroup)|
|**GET** /dashboard/logs/attack/detail|[데시보드 공격 유형별 시간별 로그 개수 조회](#데시보드-공격-유형별-시간별-로그-개수-조회-get-dashboardlogsattackdetail)|
|**GET** /dashboard/policies|[데시보드 대응 정책 리스트 조회](#데시보드-대응-정책-리스트-조회-get-dashboardpolicies)|

### Network
|Members|Descriptions|
|-|-|
|**GET** /networks/categories|[네트워크 카테고리 리스트 조회](#네트워크-카테고리-리스트-조회-get-networkscategories)|
|**GET** /networks/categories/{category_idx}|[네트워크 카테고리 정보 조회](#네트워크-카테고리-정보-조회-get-networkscategoriescategory_idx)|
|**POST** /networks/categories|[네트워크 카테고리 등록](#네트워크-카테고리-등록-post-networkscategories)|
|**PUT** /networks/categories/{category_idx}|[네트워크 카테고리 정보 수정](#네트워크-카테고리-정보-수정-put-networkscategoriescategory_idx)|
|**DELETE** /networks/categories/{category_idx}|[네트워크 카테고리 정보 삭제](#네트워크-카테고리-정보-삭제-delete-networkscategoriescategory_idx)|

### Security
|Members|Descriptions|
|-|-|
|**GET** /securities/categories|[보안 카테고리 리스트 조회](#보안-카테고리-리스트-조회-get-securitiescategories)|
|**GET** /securities/categories/{category_idx}|[보안 카테고리 정보 조회](#보안-카테고리-정보-조회-get-securitiescategoriescategory_idx)|
|**POST** /securities/categories|[보안 카테고리 등록](#보안-카테고리-등록-post-securitiescategories)|
|**PUT** /securities/categories/{category_idx}|[보안 카테고리 정보 수정](#보안-카테고리-정보-수정-put-securitiescategoriescategory_idx)|
|**DELETE** /securities/categories/{category_idx}|[보안 카테고리 정보 삭제](#보안-카테고리-정보-삭제-delete-securitiescategoriescategory_idx)|

***
### 전체 장비 리스트 조회 GET /devices

**Request Parameters**

스마트 환경 구성에 사용되어진 전체 장비 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|category|INTEGER|장비 카테고리 종류 선택, [0-9]* ex) 전체 : 0 or None, 장비 카테고리 Idx|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) 전체 : 0 or None, 장비 환경구성 Idx|
|os|STRING|장비 운영체제 종류 선택 [a-zA-Z0-9]* ex) 전체 : None or Null, os 종류|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|
|name|STRING|장비 이름|
|category|INTEGER|장비 카테고리 idx|
|category_name|STRING|장비 카테고리 명|
|environment|INTEGER|장비 환경구성 idx|
|environment_name|STRING|장비 환경구성명|
|network|INTEGER|장비 네트워크 카테고리 idx|
|network_name|STRING|장비 네트워크 카테고리명|
|model_number|STRING|장비 모델 번호|
|serial_number|STRING|장비 시리얼 번호|
|ip|STRING|장비 IP 주소 ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소 ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 ex) true \| false |
|log_count|INTEGER|장비 전체 로그 개수|
|update_time|TIMESTAMP|장비 정보 갱신시간|
|modules.idx|INTEGER|모듈 고유 idx|
|modules.device|INTEGER|소속된 장비 idx|
|modules.device_name|STRING|소속된 장비 이름|
|modules.category|INTEGER|모듈 카테고리 idx|
|modules.category_name|STRING|모듈 카테고리명|
|modules.model_number|STRING|모듈 모델 번호|
|modules.serial_number|STRING|모듈 시리얼 번호|
|modules.network|INTEGER|모듈 네트워크 카테고리 idx|
|modules.network_name|STRING|모듈 네트워크 카테고리명|
|modules.mac|STRING|모듈 Mac 주소 ex) 11:22:33:44:55:66|
|modules.update_time|TIMESTAMP|모듈 정보 갱신시간|

**성공 예제**

```json
GET /devices?page=1&limig=20
GET /devices?category=1&page=1&limit=20
GET /devices?os=linux&page=1&limit=20
GET /devices?environment=1&page=1&limit=20
GET /devices?category=1&os=linux&environment=1&page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "Device1",
    "category" : 1,
    "category_name" : "라즈베리파이",
    "environment" : 1,
    "environment_name" : "계산대",
    "network" : 2,
    "network_name" : "LAN",
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "ip" : "192.168.0.1",
    "mac" : "AA:BB:CC:DD:EE:FF",
    "architecture" : "x86",
    "os" : "linux",
    "live" : true,
    "log_count" : 11234,
    "update_time" : "2021-10-20 22:22:22",
    "modules" : [
        { 
            "idx" : 1,
            "device" : 1,
            "device_name" : "Device1",
            "category" : 1,
            "category_name" : "화제경보기",
            "model_number" : "IP-1234",
            "serial_number" : "1234567890",
            "network" : 2,
            "network_name" : "LAN",
            "mac" : "AA:BB:CC:DD:EE:FF",
            "update_time" : "2021-10-20 22:22:22",
        },
    ]
   },
  ]
}
```

### 장비 정보 조회 GET /devices/{device_idx}

**Request Parameters**

 장비 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|
|name|STRING|장비 이름|
|category|INTEGER|장비 카테고리 idx|
|category_name|STRING|장비 카테고리 명|
|environment|INTEGER|장비 환경구성 idx|
|environment_name|STRING|장비 환경구성명|
|network|INTEGER|장비 네트워크 카테고리 idx|
|network_name|STRING|장비 네트워크 카테고리명|
|model_number|STRING|장비 모델 번호|
|serial_number|STRING|장비 시리얼 번호|
|ip|STRING|장비 IP 주소 ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소 ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 ex) true \| false |
|update_time|TIMESTAMP|장비 정보 갱신시간|


**성공 예제**

```json
GET /devices/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "Device1",
    "category" : 1,
    "category_name" : "라즈베리파이",
    "environment" : 1,
    "environment_name" : "계산대",
    "network" : 2,
    "network_name" : "LAN",
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "ip" : "192.168.0.1",
    "mac" : "AA:BB:CC:DD:EE:FF",
    "architecture" : "x86",
    "os" : "linux",
    "live" : true,
    "update_time" : "2021-10-20 22:22:22",
   }
}
```

### 장비 등록 POST /devices

**Request Parameters**

 장비 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 이름, [a-zA-Z0-9]* ex) "Device1"|
|category|INTEGER|장비 카테고리 종류 선택, [0-9]* ex) null or  장비 카테고리 Idx|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) null or 장비 환경구성 Idx|
|network|INTEGER|장비 네트워크 카테고리 종류 선택, [0-9]* ex) null or 장비 네트워크 카테고리 Idx|
|model_number|STRING|장비 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|
|serial_number|STRING|장비 시리얼 번호, [a-zA-Z0-9-]* ex) "1234AAbad123"|
|ip|STRING|장비 IP 주소, (?:(?:25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?) ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소, ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 [a-zA-Z0-9]*, ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 [a-zA-Z0-9]*, ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 [true\|false] ex) true |

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|


**성공 예제**

```json
POST /devices
{
    "name" : "Device1",
    "category" : 1,
    "environment" : 1,
    "network" : 1,
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "ip" : "192.168.0.1",
    "mac" : "AA:BB:CC:DD:EE:FF",
    "architecture" : "x86",
    "os" : "linux",
    "live" : true,
}
-------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 장비 정보 수정 PUT /devices/{device_idx}

**Request Parameters**

 장비 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 이름, [a-zA-Z0-9]* ex) "Device1"|
|category|INTEGER|장비 카테고리 종류 선택, [0-9]* ex) null or 장비 카테고리 Idx|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) null or 장비 환경구성 Idx|
|network|INTEGER|장비 네트워크 카테고리 종류 선택, [0-9]* ex) null or 장비 네트워크 카테고리 Idx|
|model_number|STRING|장비 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|
|serial_number|STRING|장비 시리얼 번호, [a-zA-Z0-9-]* ex) "1234AAbad123"|
|ip|STRING|장비 IP 주소, (?:(?:25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?) ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소, ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 [a-zA-Z0-9]*, ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 [a-zA-Z0-9]*, ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 [true\|false] ex) true |

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|


**성공 예제**

```json
PUT /devices/1
{
    "name" : "Device1",
    "category" : 1,
    "environment" : 1,
    "network" : 1,
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "ip" : "192.168.0.1",
    "mac" : "AA:BB:CC:DD:EE:FF",
    "architecture" : "x86",
    "os" : "linux",
    "live" : true,
}
-------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 장비 정보 삭제 DELETE /devices/{device_idx}

**Request Parameters**

 장비 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /devices/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 장비 카테고리 리스트 조회 GET /devices/categories

**Request Parameters**

장비 카테고리 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 카테고리 idx|
|name|STRING|장비 카테고리 명|

**성공 예제**

```json
GET /devices/categories

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "라즈베리파이",
   },
  ]
}
```

### 장비 카테고리 정보 조회 GET /devices/categories/{category_idx}

**Request Parameters**

 장비 카테고리 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|
|idx|INTEGER|장비 카테고리 idx|
|name|STRING|장비 카테고리 명|
|model_number|STRING|카테고리에 포함되는 장비 모델 번호|

**성공 예제**

```json
GET /devices/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "라즈베리파이",
    "model_number" : "IP-1234"
   }
}
```

### 장비 카테고리 등록 POST /devices/categories

**Request Parameters**

 장비 카테고리 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 카테고리 명, [a-zA-Z0-9가-힣]* ex) "라즈베리파이"|
|model_number|STRING|카테고리에 포함되는 장비 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 카테고리 고유 idx|


**성공 예제**

```json
POST /devices/categories
{
    "name" : "라즈베리파이",
    "model_number" : "IP-1234"
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 장비 카테고리 정보 수정 PUT /devices/categories/{category_idx}

**Request Parameters**

 장비 카테고리 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 카테고리 명, [a-zA-Z0-9가-힣]* ex) "라즈베리파이"|
|model_number|STRING|카테고리에 포함되는 장비 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|


**성공 예제**

```json
PUT /devices/categories/1
{
    "name" : "라즈베리파이",
    "model_number" : "IP-1234"
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 장비 카테고리 정보 삭제 DELETE /devices/categories/{category_idx}

**Request Parameters**

 장비 카테고리 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /devices/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 장비 환경구성 리스트 조회 GET /devices/environments

**Request Parameters**

장비 환경구성 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 환경구성 idx|
|name|STRING|장비 환경구성 명|

**성공 예제**

```json
GET /devices/environments

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "계산대",
   },
  ]
}
```

### 장비 환경구성 정보 조회 GET /devices/environments/{environment_idx}

**Request Parameters**

 장비 환경구성 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 환경구성 idx|
|name|STRING|장비 환경구성 명|

**성공 예제**

```json
GET /devices/environments/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "계산대",
   }
}
```

### 장비 환경구성 등록 POST /devices/environments

**Request Parameters**

 장비 환경구성 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 환경구성 명, [a-zA-Z0-9가-힣]* ex) "계산대"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 환경구성 고유 idx|


**성공 예제**

```json
POST /devices/environments
{
    "name" : "계산대"
}

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 장비 환경구성 정보 수정 PUT /devices/environments/{environment_idx}

**Request Parameters**

 장비 환경구성 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|장비 환경구성 명, [a-zA-Z0-9가-힣]* ex) "계산대"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 환경구성 idx|


**성공 예제**

```json
PUT /devices/environments/1
{
    "name" : "계산대"
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 장비 환경구성 정보 삭제 DELETE /devices/environments/{environment_idx}

**Request Parameters**

 장비 환경구성 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /devices/environments/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 전체 장비 개수 조회 GET /devices/count

**Request Parameters**

스마트 환경 구성에 사용되어진 전체 장비 개수를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) 전체 : 0 or None, 장비 환경구성 Idx|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|스마트환경에 사용되어진 전체 장비 개수 ex) 30개|

**성공 예제**

```json
GET /devices/count
GET /devices/count?environment=1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
     "total_count" : 30 
    },
}
```


### 미등록 장비 리스트 조회 GET /devices/unregistered

**Request Parameters**

제대로 등록되지 않은 장비 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|
|name|STRING|장비 이름|
|category|INTEGER|장비 카테고리 idx|
|category_name|STRING|장비 카테고리 명|
|environment|INTEGER|장비 환경구성 idx|
|environment_name|STRING|장비 환경구성명|
|network|INTEGER|장비 네트워크 카테고리 idx|
|network_name|STRING|장비 네트워크 카테고리명|
|model_number|STRING|장비 모델 번호|
|serial_number|STRING|장비 시리얼 번호|
|ip|STRING|장비 IP 주소 ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소 ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 ex) true \| false |
|update_time|TIMESTAMP|장비 정보 갱신시간|

**성공 예제**

```json
GET /devices/unregistered?page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "Device1",
    "category" : null,
    "category_name" : null,
    "environment" : null,
    "environment_name" : null,
    "network" : 2,
    "network_name" : "LAN",
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "ip" : "192.168.0.1",
    "mac" : "AA:BB:CC:DD:EE:FF",
    "architecture" : "x86",
    "os" : "linux",
    "live" : true,
    "update_time" : "2021-10-20 22:22:22",
   },
  ]
}
```


### 장비에 속한 모듈 리스트 조회 GET /devices/{device_idx}/modules

**Request Parameters**

특정 장비에 속한 모듈 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|
|device|INTEGER|소속된 장비 idx|
|device_name|STRING|소속된 장비 이름|
|category|INTEGER|모듈 카테고리 idx|
|category_name|STRING|모듈 카테고리명|
|model_number|STRING|모듈 모델 번호|
|serial_number|STRING|모듈 시리얼 번호|
|network|INTEGER|모듈 네트워크 카테고리 idx|
|network_name|STRING|모듈 네트워크 카테고리명|
|mac|STRING|모듈 Mac 주소 ex) 11:22:33:44:55:66|
|update_time|TIMESTAMP|모듈 정보 갱신시간|

**성공 예제**

```json
GET /devices/1/modules?page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
        "idx" : 1,
        "device" : 1,
        "device_name" : "Device1",
        "category" : 1,
        "category_name" : "화제경보기",
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "network" : 2,
        "network_name" : "LAN",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "update_time" : "2021-10-20 22:22:22",
   },
  ]
}
```

### 전체 장비에서 발생되는 로그 수 통계 조회 GET /devices/logs/count

**Request Parameters**

전체 장비에서 발생되는 전체 로그 수, 공격 로그 수, 일반 로그 수를 알려주는 장비에 대한 로그 통계를 조회합니다. 변화량 값들은 time에 정의된 시간을 기준으로 [시작 ~ (현재시간 - 기준시간)] 값과 [시작 ~ 현재시간] 값을 비교하여 변화량을 나타낸 값이다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) 전체 : 0 or None, 장비 환경구성 Idx|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|장비에서 발생되는 전체 로그 개수|
|total_count_change|INTEGER|장비에서 발생되는 전체 로그 개수 변화량|
|attack_count|INTEGER|장비에서 발생되는 공격 로그 개수|
|attack_rate|INTEGER|장비에서 발생되는 전체 로그 대비 공격 로그 비율|
|attack_count_change|INTEGER|장비에서 발생되는 공격 로그 개수 변화량|
|attack_rate_change|INTEGER|장비에서 발생되는 공격 로그 비율 변화량|
|attack_type|INTEGER|장비에서 발생되는 공격 유형 수|
|error_count|INTEGER|장비에서 발생되는 장애 로그 개수|
|error_rate|INTEGER|장비에서 발생되는 전체 로그 대비 장애 로그 비율|
|error_count_change|INTEGER|장비에서 발생되는 장애 로그 개수 변화량|
|error_rate_change|INTEGER|전체 로그 대비 장애 로그 비율 변화량|
|general_count|INTEGER|장비에서 발생되는 일반 로그 개수|
|general_rate|INTEGER|장비에서 발생되는 전체 로그 대비 일반 로그 비율|
|general_count_change|INTEGER|장비에서 발생되는 일반 로그 개수 변화량|
|general_rate_change|INTEGER|장비에서 발생되는 일반 로그 비율 변화량|

**성공 예제**

```json
GET /devices/logs/count?enviroment=1
GET /devices/logs/count?start=2020-01-01&end=2020-12-31
GET /devices/logs/count?enviroment=1&start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "total_count" : 100,
        "total_count_change" : 20,
        "attack_count" : 20,
        "attack_rate" : 20,
        "attack_count_change" : 20,
        "attack_rate_change" : 20,
        "attack_type" : 4,
        "error_count" : 10,
        "error_rate" : 20,
        "error_count_change" : 20,
        "error_rate_change" : 20,
        "general_count" : 80,
        "general_rate" : 20,
        "general_count_change" : 20,
        "general_rate_change" : 20,
    },
}
```

### 특정 장비에서 발생되는 로그 수 통계 조회 GET /devices/{device_idx}/logs/count

**Request Parameters**

장비에서 발생되는 전체 로그 수, 공격 로그 수, 일반 로그 수를 알려주는 장비에 대한 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|장비에서 발생되는 전체 로그 개수|
|total_count_change|INTEGER|장비에서 발생되는 전체 로그 개수 변화량|
|attack_count|INTEGER|장비에서 발생되는 공격 로그 개수|
|attack_rate|INTEGER|장비에서 발생되는 전체 로그 대비 공격 로그 비율|
|attack_count_change|INTEGER|장비에서 발생되는 공격 로그 개수 변화량|
|attack_rate_change|INTEGER|장비에서 발생되는 공격 로그 비율 변화량|
|attack_type|INTEGER|장비에서 발생되는 공격 유형 수|
|error_count|INTEGER|장비에서 발생되는 장애 로그 개수|
|error_rate|INTEGER|장비에서 발생되는 전체 로그 대비 장애 로그 비율|
|error_count_change|INTEGER|장비에서 발생되는 장애 로그 개수 변화량|
|error_rate_change|INTEGER|전체 로그 대비 장애 로그 비율 변화량|
|general_count|INTEGER|장비에서 발생되는 일반 로그 개수|
|general_rate|INTEGER|장비에서 발생되는 전체 로그 대비 일반 로그 비율|
|general_count_change|INTEGER|장비에서 발생되는 일반 로그 개수 변화량|
|general_rate_change|INTEGER|장비에서 발생되는 일반 로그 비율 변화량|

**성공 예제**

```json
GET /devices/1/logs/count
GET /devices/1/logs/count?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "total_count" : 100,
        "total_count_change" : 20,
        "attack_count" : 20,
        "attack_rate" : 20,
        "attack_count_change" : 20,
        "attack_rate_change" : 20,
        "attack_type" : 4,
        "error_count" : 10,
        "error_rate" : 20,
        "error_count_change" : 20,
        "error_rate_change" : 20,
        "general_count" : 80,
        "general_rate" : 20,
        "general_count_change" : 20,
        "general_rate_change" : 20,
    },
}
```

### 전체 장비에서 발생되는 공격 유형별 로그 통계 조회 GET /devices/logs/attack

**Request Parameters**

전체 장비에서 발생되는 장비에 대한 공격 유형별 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) 전체 : 0 or None, 장비 환경구성 Idx|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|security_name|STRING|보안 카테고리명 ex) "SQL INJECTION"|
|log_count|INTEGER|보안 카테고리별 로그 수 ex) 30개|
|log_percent|STRING|보안 카테고리별 로그 비율, 전체 공격 로그 기준 ex) 30개|

**성공 예제**

```json
GET /devices/logs/attack?environment=1
GET /devices/logs/attack?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
 ]
}
```

### 특정 장비에서 발생되는 공격 유형별 로그 통계 조회 GET /devices/{device_idx}/logs/attack

**Request Parameters**

특정 장비에서 발생되는 장비에 대한 공격 유형별 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|


**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|security_name|STRING|보안 카테고리명 ex) "SQL INJECTION"|
|log_count|INTEGER|보안 카테고리별 로그 수 ex) 30개|
|log_percent|STRING|보안 카테고리별 로그 비율, 전체 공격 로그 기준 ex) 30개|

**성공 예제**

```json
GET /devices/1/logs/attack
GET /devices/1/logs/attack?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
 ]
}
```

### 특정 장비에서 적용된 대응 정책 리스트 조회 GET /devices/{device_idx}/policies

**Request Parameters**

특정 장비에서 적용한 적 있는 대응 정책 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|version|STRING|대응 정책 버전|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|
|activate|BOOLEAN|대응 정책 활성화 여부, true(활성화) \| false(비활성화)|
|activate_date|TIMESTAMP|대응 정책 활성화 날짜|
|inactivate_date|TIMESTAMP|대응 정책 비활성화 날짜|

**성공 예제**

```json
GET /devices/1/policies

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "activate" : true,
        "activate_date" : "2020-10-21",
        "inactivate_date" : null,
    },
    { 
        "idx" : 2,
        "name" : "대응 정책2",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "securiity_category" : 2,
        "security_name" : "Web Shell",
        "activate" : false,
        "activate_date" : "2020-10-21",
        "inactivate_date" : "2020-11-21",
    },
 ]
}
```

### 특정 장비에서 활성화 되어 있는 대응 정책 리스트 조회 GET /devices/{device_idx}/policies/activate

**Request Parameters**

특정 장비에서 활성화 되어 있는 대응 정책 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|version|STRING|대응 정책 버전|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|
|activate|BOOLEAN|대응 정책 활성화 여부, true(활성화) \| false(비활성화)|
|activate_date|TIMESTAMP|대응 정책 활성화 날짜|
|inactivate_date|TIMESTAMP|대응 정책 비활성화 날짜|

**성공 예제**

```json
GET /devices/1/policies/activate

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "activate" : true,
        "activate_date" : "2020-10-21",
        "inactivate_date" : null,
    },
    { 
        "idx" : 2,
        "name" : "대응 정책2",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 2,
        "security_name" : "Web Shell",
        "activate" : true,
        "activate_date" : "2020-12-21",
        "inactivate_date" : "2020-11-21",
    },
 ]
}
```

### 특정 장비에서 비활성화 되어 있는 대응 정책 리스트 조회 GET /devices/{device_idx}/policies/inactivate

**Request Parameters**

특정 장비에서 적용한 적 있는 대응 정책 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|version|STRING|대응 정책 버전|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|
|activate|BOOLEAN|대응 정책 활성화 여부, true(활성화) \| false(비활성화)|
|activate_date|TIMESTAMP|대응 정책 활성화 날짜|
|inactivate_date|TIMESTAMP|대응 정책 비활성화 날짜|

**성공 예제**

```json
GET /devices/1/policies/inactivate

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "activate" : false,
        "activate_date" : "2020-10-21",
        "inactivate_date" : null,
    },
    { 
        "idx" : 2,
        "name" : "대응 정책2",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 2,
        "security_name" : "Web Shell",
        "activate" : false,
        "activate_date" : "2020-10-21",
        "inactivate_date" : "2020-11-21",
    },
 ]
}
```

### 특정 장비에서 추천하는 대응 정책 리스트 조회 GET /devices/{device_idx}/policies/recommand

**Request Parameters**

특정 장비에서 추천하는 대응 정책 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|version|STRING|대응 정책 버전|
|apply_path|STRING|대응 정책 적용 파일 경로|
|release_path|STRING|대응 정책 해제 파일 경로|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|

**성공 예제**

```json
GET /devices/1/policies/recommand

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "apply_path" : "/policy/apply/1",
        "release_path" : "/policy/release/1",
    },
    { 
        "idx" : 2,
        "name" : "대응 정책2",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 2,
        "security_name" : "Web Shell",
        "apply_path" : "/policy/apply/2",
        "release_path" : "/policy/release/2",
    },
 ]
}
```

### 전체 장비의 로그 리스트 조회 GET /devices/logs

**Request Parameters**

전체 장비에서 발생하는 로그 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|environment|INTEGER|장비 환경구성 종류 선택 [0-9]* ex) 전체 : 0 or None, 장비 환경구성 Idx|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|event_code|STRING|이벤트 코드|
|description|STRING|로그 설명|
|category|STRING|카테고리 분류 (장비에서 발생한 로그인지, 네트워크에서 발생한 로그인지) ex) Device, Network|
|status|string|이벤트 분류 (정보, 경고, 오류, 장애)|
|device|INTEGER|로그를 발생한 장비 idx|
|device_name|STRING|로그를 발생한 장비 name|
|module|INTEGER|로그를 발생한 모듈 idx|
|module_name|STRING|로그를 발생한 모듈 name|
|environment|STRING|로그가 발생한 환경 ex) Agent, Web, Server|
|original_log|STRING|원본 로그 데이터|
|create_time|TIMESTAMP|로그가 발생한 시간|
|security|STRING|로그의 보안 카테고리 idx, 공격이 아니면 null|
|security_name|STRING|로그의 보안 카테고리명| 

**성공 예제**

```json
GET /devices/logs?environment=1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "event_code" : "AABBCC",
        "description" : "로그 상세 설명입니다.",
        "category" : "Device",
        "status" : "정보",
        "device" : 1,
        "device_name" : "장비 1",
        "module" : 1,
        "module_name" : "모듈 1",
        "environment" : "Agent",
        "original_log" : "원본 로그",
        "create_time" : "2020-12-12 12:12:12",
        "security" : 1,
        "security_name" : "SQL Injection"
    },
    { 
        "event_code" : "DDEEFF",
        "description" : "로그 상세 설명입니다.",
        "category" : "Device",
        "status" : "정보",
        "device" : 2,
        "device_name" : "장비 2",
        "module" : null,
        "module_name" : null,
        "environment" : "Agent",
        "original_log" : "원본 로그",
        "create_time" : "2020-12-12 12:12:12",
        "security" : null,
        "security_name" : null
    },
 ]
}
```

### 특정 장비의 로그 리스트 조회 GET /devices/{device_idx}/logs

**Request Parameters**

특정 장비에서 발생하는 로그 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|event_code|STRING|이벤트 코드|
|description|STRING|로그 설명|
|category|STRING|카테고리 분류 (장비에서 발생한 로그인지, 네트워크에서 발생한 로그인지) ex) Device, Network|
|status|string|이벤트 분류 (정보, 경고, 오류, 장애)|
|device|INTEGER|로그를 발생한 장비 idx|
|device_name|STRING|로그를 발생한 장비 name|
|module|INTEGER|로그를 발생한 모듈 idx|
|module_name|STRING|로그를 발생한 모듈 name|
|environment|STRING|로그가 발생한 환경 ex) Agent, Web, Server|
|original_log|STRING|원본 로그 데이터|
|create_time|TIMESTAMP|로그가 발생한 시간|
|security|STRING|로그의 보안 카테고리 idx, 공격이 아니면 null|
|security_name|STRING|로그의 보안 카테고리명| 

**성공 예제**

```json
GET /devices/1/logs

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "event_code" : "AABBCC",
        "description" : "로그 상세 설명입니다.",
        "category" : "Device",
        "status" : "정보",
        "device" : 1,
        "device_name" : "장비 1",
        "module" : 1,
        "module_name" : "모듈 1",
        "environment" : "Agent",
        "original_log" : "원본 로그",
        "create_time" : "2020-12-12 12:12:12",
        "security" : 1,
        "security_name" : "SQL Injection"
    },
    { 
        "event_code" : "DDEEFF",
        "description" : "로그 상세 설명입니다.",
        "category" : "Device",
        "status" : "정보",
        "device" : 1,
        "device_name" : "장비 1",
        "module" : null,
        "module_name" : null,
        "environment" : "Agent",
        "original_log" : "원본 로그",
        "create_time" : "2020-12-12 12:12:12",
        "security" : null,
        "security_name" : null
    },
 ]
}
```

### 특정 장비에 추천하는 점검 테스트 리스트 조회 GET /devices/{device_idx}/checklists

**Request Parameters**

특정 장비에서 점검할 수 있는 점검 테스트 리스트를 조회한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|체크리스트 idx|
|security|INTEGER|보안 카테고리 idx|
|security_name|STRING|보안 카테고리명|
|name|STRING|체크리스트 이름|
|description|STRING|체크리스트 설명|
|step1|STRING|체크리스트 1단계 상세 정보|
|step2|STRING|체크리스트 2단계 상세 정보|
|step3|STRING|체크리스트 3단계 상세 정보|
|step4|STRING|체크리스트 4단계 상세 정보|
|path|STRING|체크리스트 실행 파일 경로|

**성공 예제**

```json
GET /devices/1/checklists

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "security" : 1,
        "security_name" : "SQL Injection",
        "name" : "체크리스트1",
        "description" : "체크리스트 상세 설명",
        "step1" : "체크리스트 1단계 상세 설명",
        "step2" : "체크리스트 2단계 상세 설명",
        "step3" : "체크리스트 3단계 상세 설명",
        "step4" : "체크리스트 4단계 상세 설명",
        "path" : "/checklist/1"
    },
    { 
        "idx" : 2,
        "security" : 1,
        "security_name" : "SQL Injection",
        "name" : "체크리스트2",
        "description" : "체크리스트 상세 설명",
        "step1" : "체크리스트 1단계 상세 설명",
        "step2" : "체크리스트 2단계 상세 설명",
        "step3" : "체크리스트 3단계 상세 설명",
        "step4" : "체크리스트 4단계 상세 설명",
        "path" : "/checklist/1"
    },
 ]
}
```

### 장비 생존 여부 확인 POST /devices/live

**Request Parameters**

장비의 생존 여부를 확인하는 API이다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|devices|OBJECT(INTEGER)|대응 정책을 적용할 장비 리스트 , [0-9]* ex) [] or [1,2,3,4, 장비 idx]|


**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 idx|
|live|BOOLEAN|장비 생존 여부|

**성공 예제**

```json
GET /devices/1/checklists

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "live" : true,
    },
    { 
        "idx" : 2,
        "live" : false,
    },
 ]
}
```

### 전체 모듈 리스트 조회 GET /modules

**Request Parameters**

스마트 환경 구성에 사용되어진 전체 모듈 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|
|device|INTEGER|소속된 장비 idx|
|device_name|STRING|소속된 장비 이름|
|category|INTEGER|모듈 카테고리 idx|
|category_name|STRING|모듈 카테고리명|
|model_number|STRING|모듈 모델 번호|
|serial_number|STRING|모듈 시리얼 번호|
|network|INTEGER|모듈 네트워크 카테고리 idx|
|network_name|STRING|모듈 네트워크 카테고리명|
|mac|STRING|모듈 Mac 주소 ex) 11:22:33:44:55:66|
|update_time|TIMESTAMP|모듈 정보 갱신시간|

**성공 예제**

```json
GET /modules?page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "device" : 1,
        "device_name" : "Device1",
        "category" : 1,
        "category_name" : "화제경보기",
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "network" : 2,
        "network_name" : "LAN",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "update_time" : "2021-10-20 22:22:22",
    },
  ]
}
```

### 모듈 정보 조회 GET /modules/{module_idx}

**Request Parameters**

 모듈 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|
|device|INTEGER|소속된 장비 idx|
|device_name|STRING|소속된 장비 이름|
|category|INTEGER|모듈 카테고리 idx|
|category_name|STRING|모듈 카테고리명|
|model_number|STRING|모듈 모델 번호|
|serial_number|STRING|모듈 시리얼 번호|
|network|INTEGER|모듈 네트워크 카테고리 idx|
|network_name|STRING|모듈 네트워크 카테고리명|
|mac|STRING|모듈 Mac 주소 ex) 11:22:33:44:55:66|
|update_time|TIMESTAMP|모듈 정보 갱신시간|


**성공 예제**

```json
GET /modules/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {
        "idx" : 1,
        "device" : 1,
        "device_name" : "Device1",
        "category" : 1,
        "category_name" : "화제경보기",
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "network" : 2,
        "network_name" : "LAN",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "update_time" : "2021-10-20 22:22:22",
    },
}
```

### 모듈 등록 POST /modules

**Request Parameters**

 모듈 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|device|INTEGER|소속된 장비 idx, [0-9]* ex) null or 장비 idx|
|category|INTEGER|모듈 카테고리 종류 선택, [0-9]* ex) null or 모듈 카테고리 Idx|
|model_number|STRING|모듈 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|
|serial_number|STRING|모듈 시리얼 번호, [a-zA-Z0-9-]* ex) "1234AAbad123"|
|network|INTEGER|모듈 네트워크 카테고리 종류 선택, [0-9]* ex) null or 모듈 네트워크 카테고리 Idx|
|mac|STRING|모듈 Mac 주소, ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} ex) 11:22:33:44:55:66|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|


**성공 예제**

```json
POST /modules
{
    "device" : 1,
    "category" : 1,
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "network" : 2,
    "mac" : "AA:BB:CC:DD:EE:FF",
}
-------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 모듈 정보 수정 PUT /modules/{module_idx}

**Request Parameters**

 모듈 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|device|INTEGER|소속된 장비 idx, [0-9]* ex) null or 장비 idx|
|category|INTEGER|모듈 카테고리 종류 선택, [0-9]* ex) null or 모듈 카테고리 Idx|
|model_number|STRING|모듈 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|
|serial_number|STRING|모듈 시리얼 번호, [a-zA-Z0-9-]* ex) "1234AAbad123"|
|network|INTEGER|모듈 네트워크 카테고리 종류 선택, [0-9]* ex) null or 모듈 네트워크 카테고리 Idx|
|mac|STRING|모듈 Mac 주소, ([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2} ex) 11:22:33:44:55:66|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|


**성공 예제**

```json
PUT /modules/1
{
    "device" : 1,
    "category" : 1,
    "model_number" : "IP-1234",
    "serial_number" : "1234567890",
    "network" : 2,
    "mac" : "AA:BB:CC:DD:EE:FF",
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 모듈 정보 삭제 DELETE /modules/{module_idx}

**Request Parameters**

 모듈 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /modules/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 모듈 카테고리 리스트 조회 GET /modules/categories

**Request Parameters**

모듈 카테고리 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 카테고리 idx|
|name|STRING|모듈 카테고리 명|

**성공 예제**

```json
GET /modules/categories

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "온도감지센서",
   },
  ]
}
```

### 모듈 카테고리 정보 조회 GET /modules/categories/{category_idx}

**Request Parameters**

 장비 카테고리 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|
|idx|INTEGER|모듈 카테고리 idx|
|name|STRING|모듈 카테고리 명|
|model_number|STRING|카테고리에 포함되는 모듈 모델 번호|

**성공 예제**

```json
GET /modules/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "온도감지센서",
    "model_number" : "IP-1234",
   }
}
```

### 모듈 카테고리 등록 POST /modules/categories

**Request Parameters**

 모듈 카테고리 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|모듈 카테고리 명, [a-zA-Z0-9가-힣]* ex) "온도감지센서"|
|model_number|STRING|카테고리에 포함되는 모듈 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 카테고리 고유 idx|


**성공 예제**

```json
POST /modules/categories
{
    "name" : "온도감지센서",
    "model_number" : "IP-1234"
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 모듈 카테고리 정보 수정 PUT /modules/categories/{category_idx}

**Request Parameters**

 모듈 카테고리 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|모듈 카테고리 명, [a-zA-Z0-9가-힣]* ex) "온도감지센서"|
|model_number|STRING|카테고리에 포함되는 모듈 모델 번호, [a-zA-Z0-9-]* ex) "ABC-1234"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|


**성공 예제**

```json
PUT /modules/categories/1
{
    "name" : "온도감지센서",
    "model_number" : "IP-1234"
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 모듈 카테고리 정보 삭제 DELETE /modules/categories/{category_idx}

**Request Parameters**

 모듈 카테고리 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /modules/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 전체 모듈 개수 조회 GET /modules/count

**Request Parameters**

스마트 환경 구성에 사용되어진 전체 모듈 개수를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|스마트환경에 사용되어진 전체 모듈 개수 ex) 30개|

**성공 예제**

```json
GET /modules/count

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
     "total_count" : 30 
    }
}
```


### 미등록 모듈 리스트 조회 GET /modules/unregistered

**Request Parameters**

제대로 등록되지 않은 모듈 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|모듈 고유 idx|
|device|INTEGER|소속된 장비 idx|
|device_name|STRING|소속된 장비 이름|
|category|INTEGER|모듈 카테고리 idx|
|category_name|STRING|모듈 카테고리명|
|model_number|STRING|모듈 모델 번호|
|serial_number|STRING|모듈 시리얼 번호|
|network|INTEGER|모듈 네트워크 카테고리 idx|
|network_name|STRING|모듈 네트워크 카테고리명|
|mac|STRING|모듈 Mac 주소 ex) 11:22:33:44:55:66|
|update_time|TIMESTAMP|모듈 정보 갱신시간|


**성공 예제**

```json
GET /modules/unregistered?page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "device" : 1,
        "device_name" : "Device1",
        "category" : null,
        "category_name" : null,
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "network" : 2,
        "network_name" : "LAN",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "update_time" : "2021-10-20 22:22:22",
    },
  ]
}
```

### 전체 모듈에서 발생되는 로그 수 통계 조회 GET /modules/logs/count

**Request Parameters**

전체 모듈에서 발생되는 전체 로그 수, 공격 로그 수, 일반 로그 수를 알려주는 모듈에 대한 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|device|INTEGER|장비 선택 [0-9]* ex) 전체 : 0 or None, 장비 Idx|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|모듈에서 발생되는 전체 로그 개수|
|total_count_change|INTEGER|모듈에서 발생되는 전체 로그 개수 변화량|
|attack_count|INTEGER|모듈에서 발생되는 공격 로그 개수|
|attack_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 공격 로그 비율|
|attack_count_change|INTEGER|모듈에서 발생되는 공격 로그 개수 변화량|
|attack_rate_change|INTEGER|모듈에서 발생되는 공격 로그 비율 변화량|
|attack_type|INTEGER|모듈에서 발생되는 공격 유형 수|
|error_count|INTEGER|모듈에서 발생되는 장애 로그 개수|
|error_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 장애 로그 비율|
|error_count_change|INTEGER|모듈에서 발생되는 장애 로그 개수 변화량|
|error_rate_change|INTEGER|전체 로그 대비 장애 로그 비율 변화량|
|general_count|INTEGER|모듈에서 발생되는 일반 로그 개수|
|general_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 일반 로그 비율|
|general_count_change|INTEGER|모듈에서 발생되는 일반 로그 개수 변화량|
|general_rate_change|INTEGER|모듈에서 발생되는 일반 로그 비율 변화량|

**성공 예제**

```json
GET /modules/logs/count
GET /modules/logs/count?device=1
GET /modules/logs/count?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "total_count" : 100,
        "total_count_change" : 20,
        "attack_count" : 20,
        "attack_rate" : 20,
        "attack_count_change" : 20,
        "attack_rate_change" : 20,
        "attack_type" : 4,
        "error_count" : 10,
        "error_rate" : 20,
        "error_count_change" : 20,
        "error_rate_change" : 20,
        "general_count" : 80,
        "general_rate" : 20,
        "general_count_change" : 20,
        "general_rate_change" : 20,
    },
}
```

### 특정 모듈에서 발생되는 로그 수 통계 조회 GET /modules/{module_idx}/logs/count

**Request Parameters**

특정 모듈에서 발생되는 전체 로그 수, 공격 로그 수, 일반 로그 수를 알려주는 모듈에 대한 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|모듈에서 발생되는 전체 로그 개수|
|total_count_change|INTEGER|모듈에서 발생되는 전체 로그 개수 변화량|
|attack_count|INTEGER|모듈에서 발생되는 공격 로그 개수|
|attack_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 공격 로그 비율|
|attack_count_change|INTEGER|모듈에서 발생되는 공격 로그 개수 변화량|
|attack_rate_change|INTEGER|모듈에서 발생되는 공격 로그 비율 변화량|
|attack_type|INTEGER|모듈에서 발생되는 공격 유형 수|
|error_count|INTEGER|모듈에서 발생되는 장애 로그 개수|
|error_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 장애 로그 비율|
|error_count_change|INTEGER|모듈에서 발생되는 장애 로그 개수 변화량|
|error_rate_change|INTEGER|전체 로그 대비 장애 로그 비율 변화량|
|general_count|INTEGER|모듈에서 발생되는 일반 로그 개수|
|general_rate|INTEGER|모듈에서 발생되는 전체 로그 대비 일반 로그 비율|
|general_count_change|INTEGER|모듈에서 발생되는 일반 로그 개수 변화량|
|general_rate_change|INTEGER|모듈에서 발생되는 일반 로그 비율 변화량|

**성공 예제**

```json
GET /modules/1/logs/count
GET /modules/1/logs/count?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "total_count" : 100,
        "total_count_change" : 20,
        "attack_count" : 20,
        "attack_rate" : 20,
        "attack_count_change" : 20,
        "attack_rate_change" : 20,
        "attack_type" : 4,
        "error_count" : 10,
        "error_rate" : 20,
        "error_count_change" : 20,
        "error_rate_change" : 20,
        "general_count" : 80,
        "general_rate" : 20,
        "general_count_change" : 20,
        "general_rate_change" : 20,
    },
}
```

### 전체 모듈에서 발생되는 공격 유형별 로그 통계 조회 GET /modules/logs/attack

**Request Parameters**

전체 모듈에서 발생되는 모듈에 대한 공격 유형별 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|device|INTEGER|장비 선택 [0-9]* ex) 전체 : 0 or None, 장비 Idx|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|security_name|STRING|보안 카테고리명 ex) "SQL INJECTION"|
|log_count|INTEGER|보안 카테고리별 로그 수 ex) 30개|
|log_percent|STRING|보안 카테고리별 로그 비율, 전체 공격 로그 기준 ex) 30개|

**성공 예제**

```json
GET /modules/logs/attack
GET /modules/logs/attack?device=1
GET /modules/logs/attack?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
 ]
}
```

### 특정 모듈에서 발생되는 공격 유형별 로그 통계 조회 GET /modules/{module_idx}/logs/attack

**Request Parameters**

특정 모듈에서 발생되는 모듈에 대한 공격 유형별 로그 통계를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|security_name|STRING|보안 카테고리명 ex) "SQL INJECTION"|
|log_count|INTEGER|보안 카테고리별 로그 수 ex) 30개|
|log_percent|STRING|보안 카테고리별 로그 비율, 전체 공격 로그 기준 ex) 30개|

**성공 예제**

```json
GET /modules/1/logs/attack
GET /modules/1/logs/attack?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
 ]
}
```

### 전체 대응 정책 리스트 조회 GET /policies

**Request Parameters**

전체 대응 정책 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|main|STRING|대응 정책 대분류|
|sub|STRING|대응 정책 중분류|
|classify|STRING|대응 정책 소분류|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|

**성공 예제**

```json
GET /policies?page=1&limit=20

{
    "errors": [],
    "message": "Success",
    "outputs": [
        {
            "classify": "권한 관리",
            "description": "",
            "idx": 1,
            "main": "기기",
            "name": "관리자 / CLI 접근제어 설정 여부 확인",
            "sub": "서비스 설정"
        }
    ]
}
```

**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "page must be number."
        },
        {
            "Parameter Errors": "limit must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 정보 조회 GET /policies/{policy_idx}

**Request Parameters**

 대응 정책 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|main|STRING|대응 정책 대분류|
|sub|STRING|대응 정책 중분류|
|classify|STRING|대응 정책 소분류|
|name|STRING|대응 정책 이름|
|isfile|BOOLEAN|대응 정책이 파일 여부 판단|
|description|STRING|대응 정책 설명|
|apply_content|STRING|대응 정책 적용 파일 또는 스크립트|
|release_content|STRING|대응 정책 해제 파일 또는 스크립트|

**성공 예제**

```json
GET /policies/1

{
    "errors": [],
    "message": "Success",
    "outputs": [
        {
            "apply_content": null,
            "classify": "-",
            "description": "",
            "idx": 233,
            "isfile": false,
            "main": "제품 보안",
            "name": "최신 3rd party 소프트웨어 사용",
            "release_content": null,
            "sub": "정보 조회"
        }
    ]
}
```
**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "idx must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 등록 POST /policies

**Request Parameters**

 대응 정책 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|main|STRING|대응 정책 대분류 ex) 기기|
|sub|STRING|대응 정책 중분류 ex) 서비스 설정|
|classify|STRING|대응 정책 소분류 ex) 권한 관리|
|name|STRING|대응 정책 이름, [a-zA-Z0-9가-힣]* ex) "대응정책1"|
|description|STRING|대응 정책 설명, [a-zA-Z0-9가-힣]* ex) "대응정책 설명입니다."|
|isfile|BOOLEAN|대응 정책이 파일 여부 판단, [true\|false]|
|apply_content|STRING|대응 정책 적용 파일 또는 스크립트, ex) "/policy/apply/1"|
|release_content|STRING|대응 정책 해제 파일 또는 스크립트, ex) "/policy/release/1"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|


**성공 예제**

```json
POST /policies
{ 
    "main" : "기기",
    "sub" : "서비스 설정", 
    "classify" : "소분류",
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "isfile" : true,
    "apply_content" : "/policy/apply/1",
    "release_content" : "/policy/release/1"
},
------
Status 201

{
    "errors": [],
    "message": "Success",
    "outputs": [
        {
            "idx": 238
        }
    ]
}
```
**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Not exisit.": "description"
        },
        {
            "Parameter Type Error.": "isfile type must be boolean"
        }
    ],
    "message": "",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 정보 수정 PUT /policies/{policy_idx}

**Request Parameters**

 대응 정책 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|main|STRING|대응 정책 대분류 ex) 기기|
|sub|STRING|대응 정책 중분류 ex) 서비스 설정|
|classify|STRING|대응 정책 소분류 ex) 권한 관리|
|name|STRING|대응 정책 이름, [a-zA-Z0-9가-힣]* ex) "대응정책1"|
|description|STRING|대응 정책 설명, [a-zA-Z0-9가-힣]* ex) "대응정책 설명입니다."|
|isfile|BOOLEAN|대응 정책이 파일 여부 판단, [true\|false]|
|apply_content|STRING|대응 정책 적용 파일 또는 스크립트, ex) "/policy/apply/1"|
|release_content|STRING|대응 정책 해제 파일 또는 스크립트, ex) "/policy/release/1"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|


**성공 예제**

```json
PUT /policies/1
{ 
    "main" : "기기",
    "sub" : "서비스 설정", 
    "classify" : "소분류",
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "isfile" : true,
    "apply_content" : "/policy/apply/1",
    "release_content" : "/policy/release/1"
},
------
{
    "errors": [],
    "message": "Success",
    "outputs": [
        {
            "idx": 238
        }
    ]
}
```

**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Not exisit.": "description"
        },
        {
            "Parameter Type Error.": "isfile type must be boolean"
        }
    ],
    "message": "",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```


### 대응 정책 정보 삭제 DELETE /policies/{policy_idx}

**Request Parameters**

 대응 정책 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /policies/1

Status 204

{
    "errors": [],
    "message": "Success",
    "outputs": []
}
```
**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "idx must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 404
{
    "errors": [
        {
            "Not_Found": "Policy Is Not Exisit"
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 적용 POST /policies/{policy_idx}/activate/{device_idx}

**Request Parameters**

 특정 대응 정책을 특정 장비에 활성화 요청을 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
POST /policies/1/activate/1

------
{
    "errors": [],
    "message": "Success",
    "outputs": []
}
```
**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "idx must be number."
        },
        {
            "Parameter Errors": "device idx must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 404
{
    "errors": [
        {
            "Not_Found": "Policy Is Not Exisit"
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 해제 POST /policies/{policy_idx}/inactivate/{device_idx}

**Request Parameters**

 특정 대응 정책을 특정 장비에 비활성화 요청을 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
POST /policies/1/inactivate/1
------
{
    "errors": [],
    "message": "Success",
    "outputs": []
}
```

**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "idx must be number."
        },
        {
            "Parameter Errors": "device idx must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 404
{
    "errors": [
        {
            "Not_Found": "Policy Is Not Exisit"
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 대응 정책 파일 다운로드 GET /policies/{policy_idx}/download

**Request Parameters**

 특정 대응 정책 파일을 다운로드 수행한다. activate 옵션에 따라 적용 파일 일지 해제 파일일지 정해서 다운로드를 진행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|activate|BOOLEAN|대응 정책 적용 파일 (true) or 대응 정책 해제 파일 선택 필드 (false), [true/\false] ex) true |

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
GET /policies/1/download?activate=true

파일 전송
```

### 대응 정책별 적용가능한 장비 리스트 조회 GET /policies/{policy_idx}/devices

**Request Parameters**

 대응 정책별 적용가능한 장비 리스트 조회를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|
|name|STRING|장비 이름|
|category|INTEGER|장비 카테고리 idx|
|category_name|STRING|장비 카테고리 명|
|environment|INTEGER|장비 환경구성 idx|
|environment_name|STRING|장비 환경구성명|
|network|INTEGER|장비 네트워크 카테고리 idx|
|network_name|STRING|장비 네트워크 카테고리명|
|model_number|STRING|장비 모델 번호|
|serial_number|STRING|장비 시리얼 번호|
|ip|STRING|장비 IP 주소 ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소 ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 ex) true \| false |
|update_time|TIMESTAMP|장비 정보 갱신시간|

**성공 예제**

```json
GET /policies/1/devices

{
    "errors": [],
    "message": "Success",
    "outputs": [
        {
            "idx": 1,
            "name": "장비"
        },
        {
            "idx": 2,
            "name": "장비2"
        }
    ]
}
```

**실패 예제**
```json
Status 400

{
    "errors": [
        {
            "Parameter Errors": "idx must be number."
        },
        {
            "Parameter Errors": "device idx must be number."
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 404
{
    "errors": [
        {
            "Not_Found": "Policy Is Not Exisit"
        }
    ],
    "message": "Error",
    "outputs": []
}

Status 500

{
    "errors": [
        {
            "Internal Server Errors": "Database Errors"
        }
    ],
    "message": "Error",
    "outputs": []
}
```

### 전체 점검 항목 리스트 조회 GET /checklists

**Request Parameters**

전체 점검 항목 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|page|INTEGER|페이지 선택 [0-9]* ex) 1, 2, 3|
|limit|INTEGER|한 페이지 당 보여줄 최대 개수 [0-9]{1,3} ex) 10, 20 30|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|점검 항목 고유 idx|
|name|STRING|점검 항목 이름|
|description|STRING|점검 항목 설명|
|step1|STRING|체크리스트 단계1 정보 및 설명|
|step2|STRING|체크리스트 단계2 정보 및 설명|
|step3|STRING|체크리스트 단계3 정보 및 설명|
|step4|STRING|체크리스트 단계4 정보 및 설명|
|path|STRING|점검 항목 파일 경로|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|
|recommand|OBJECT|채크리스트 테스트를 추천하는 장비 리스트|

**성공 예제**

```json
GET /checklists?page=1&limit=20

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "step1" : "1단계 정보 입니다.",
    "step2" : "2단계 정보 입니다.",
    "step3" : "3단계 정보 입니다.",
    "step4" : "4단계 정보 입니다.",
    "path" : "/checklist/apply/1",
    "security" : 1,
    "securiity_name" : "SQL INJECTION",
    "recommand" : [
        {
            "idx" : 1,
            "name" : "Device1",
            "category" : 1,
            "category_name" : "라즈베리파이",
            "environment" : 1,
            "environment_name" : "계산대",
            "network" : 2,
            "network_name" : "LAN",                  
            "model_number" : "IP-1234",
            "serial_number" : "1234567890",
            "ip" : "192.168.0.1",
            "mac" : "AA:BB:CC:DD:EE:FF",
            "architecture" : "x86",
            "os" : "linux",
            "live" : true,
            "update_time" : "2021-10-20 22:22:22",
        }
    ]
   },
  ]
}
```

### 점검 항목 정보 조회 GET /checklists/{checklist_idx}

**Request Parameters**

 점검 항목 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|점검 항목 고유 idx|
|name|STRING|점검 항목 이름|
|description|STRING|점검 항목 설명|
|step1|STRING|체크리스트 단계1 정보 및 설명|
|step2|STRING|체크리스트 단계2 정보 및 설명|
|step3|STRING|체크리스트 단계3 정보 및 설명|
|step4|STRING|체크리스트 단계4 정보 및 설명|
|path|STRING|점검 항목 파일 경로|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|

**성공 예제**

```json
GET /checklists/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "step1" : "1단계 정보 입니다.",
    "step2" : "2단계 정보 입니다.",
    "step3" : "3단계 정보 입니다.",
    "step4" : "4단계 정보 입니다.",
    "path" : "/checklist/apply/1",
    "security" : 1,
    "securiity_name" : "SQL INJECTION",
   }
}
```

### 점검 항목 등록 POST /checklists

**Request Parameters**

 점검 항목 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|점검 항목 이름, [a-zA-Z0-9가-힣]* ex) "점검항목1"|
|description|STRING|점검 항목 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 설명입니다."|
|step1|STRING|체크리스트 단계1 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계1 설명입니다."|
|step2|STRING|체크리스트 단계2 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계2 설명입니다."|
|step3|STRING|체크리스트 단계3 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계3 설명입니다."|
|step4|STRING|체크리스트 단계4 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계4 설명입니다."|
|path|STRING|점검 항목 파일 경로, ex) "/checklists/1"|
|security|INTEGER|보안 카테고리 종류 선택, [0-9]* ex) null or  보안 카테고리 Idx|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|점검 항목 고유 idx|


**성공 예제**

```json
POST /checklists
{ 
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "step1" : "1단계 정보 입니다.",
    "step2" : "2단계 정보 입니다.",
    "step3" : "3단계 정보 입니다.",
    "step4" : "4단계 정보 입니다.",
    "path" : "/checklist/apply/1",
    "security" : 1,
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 점검 항목 정보 수정 PUT /checklists/{checklist_idx}

**Request Parameters**

 점검 항목 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|점검 항목 이름, [a-zA-Z0-9가-힣]* ex) "점검항목1"|
|description|STRING|점검 항목 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 설명입니다."|
|step1|STRING|체크리스트 단계1 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계1 설명입니다."|
|step2|STRING|체크리스트 단계2 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계2 설명입니다."|
|step3|STRING|체크리스트 단계3 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계3 설명입니다."|
|step4|STRING|체크리스트 단계4 정보 및 설명, [a-zA-Z0-9가-힣]* ex) "점검항목 단계4 설명입니다."|
|path|STRING|점검 항목 파일 경로, ex) "/checklists/1"|
|security|INTEGER|보안 카테고리 종류 선택, [0-9]* ex) null or  보안 카테고리 Idx|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|점검 항목 고유 idx|


**성공 예제**

```json
PUT /checklists/1
{ 
    "name" : "대응 정책1",
    "description" : "대응 정책 설명입니다.",
    "step1" : "1단계 정보 입니다.",
    "step2" : "2단계 정보 입니다.",
    "step3" : "3단계 정보 입니다.",
    "step4" : "4단계 정보 입니다.",
    "path" : "/checklist/apply/1",
    "security" : 1,
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 점검 항목 정보 삭제 DELETE /checklists/{checklist_idx}

**Request Parameters**

 점검 항목 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /checklists/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```


### 점검 항목 테스트 POST /checklists/{checklist_idx}/activate

**Request Parameters**

 점검 항목을 특정 장비에 테스트 요청을 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|devices|OBJECT(INTEGER)|점검항목을 수행할 장비 리스트 , [0-9]* ex) [] or [1,2,3,4, 장비 idx]|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|점검 항목 테스트 시 생성된 점검 항목 로그 idx|


**성공 예제**

```json
POST /checklists/1/activate
{
    "devices" : [1, 2, 3]
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {
     "idx" : 1
 }
}
```

### 점검 항목 파일 다운로드 GET /checklists/{checklist_idx}/download

**Request Parameters**

 점검항목 테스트 파일을 다운로드를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
GET /checklists/1/download

파일 전송
```

### 점검 항목별 적용가능한 장비 리스트 조회 GET /checklists/{checklist_idx}/devices

**Request Parameters**

 점검 항목별 적용가능한 장비 리스트 조회를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|장비 고유 idx|
|name|STRING|장비 이름|
|category|INTEGER|장비 카테고리 idx|
|category_name|STRING|장비 카테고리 명|
|environment|INTEGER|장비 환경구성 idx|
|environment_name|STRING|장비 환경구성명|
|network|INTEGER|장비 네트워크 카테고리 idx|
|network_name|STRING|장비 네트워크 카테고리명|
|model_number|STRING|장비 모델 번호|
|serial_number|STRING|장비 시리얼 번호|
|ip|STRING|장비 IP 주소 ex) 111.222.111.222|
|mac|STRING|장비 Mac 주소 ex) 11:22:33:44:55:66|
|architecture|STRING|장비 아키텍처 ex) x86 x64 등|
|os|STRING|장비 운영체제 종류 ex) linux, win 등|
|live|BOOLEAN|장비 생존여부 ex) true \| false |
|update_time|TIMESTAMP|장비 정보 갱신시간|

**성공 예제**

```json
GET /checklists/1/devices

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "Device1",
        "category" : 1,
        "category_name" : "라즈베리파이",
        "environment" : 1,
        "environment_name" : "계산대",
        "network" : 2,
        "network_name" : "LAN",
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "ip" : "192.168.0.1",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "architecture" : "x86",
        "os" : "linux",
        "live" : true,
        "update_time" : "2021-10-20 22:22:22",
    }
    { 
        "idx" : 1,
        "name" : "Device1",
        "category" : 1,
        "category_name" : "라즈베리파이",
        "environment" : 1,
        "environment_name" : "계산대",
        "network" : 2,
        "network_name" : "LAN",        
        "model_number" : "IP-1234",
        "serial_number" : "1234567890",
        "ip" : "192.168.0.1",
        "mac" : "AA:BB:CC:DD:EE:FF",
        "architecture" : "x86",
        "os" : "linux",
        "live" : true,
        "update_time" : "2021-10-20 22:22:22",
    }
 ]
}
```

### 점검 항목별 적용가능한 대응 정책 리스트 조회 GET /checklists/{checklist_idx}/policies

**Request Parameters**

 점검 항목별 적용가능한 대응 정책 리스트 조회를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|version|STRING|대응 정책 버전|
|apply_path|STRING|대응 정책 적용 파일 경로|
|release_path|STRING|대응 정책 해제 파일 경로|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|

**성공 예제**

```json
GET /checklists/1/policies

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "apply_path" : "/policy/apply/1",
        "release_path" : "/policy/release/1",
    },
    { 
        "idx" : 2,
        "name" : "대응 정책2",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "apply_path" : "/policy/apply/1",
        "release_path" : "/policy/release/1",
    }
 ]
}
```

### 점검 항목 로그 리스트 조회 GET /checklists/logs

**Request Parameters**

 점검 항목 수행 로그 리스트 조회를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|체크리스트 로그 idx|
|checklist|INTEGER|체크리스트 항목 idx|
|checklist_name|STRING|체크리스트 항목명|
|device|INTEGER|장비 idx|
|device_name|STRING|장비 이름|
|step1|BOOLEAN|체크리스트 1단계 수행 결과|
|step1_time|TIMESTAMP|체크리스트 1단계 수행 완료 시간|
|step2|BOOLEAN|체크리스트 2단계 수행 결과|
|step2_time|TIMESTAMP|체크리스트 2단계 수행 완료 시간|
|step3|BOOLEAN|체크리스트 3단계 수행 결과|
|step3_time|TIMESTAMP|체크리스트 3단계 수행 완료 시간|
|step4|BOOLEAN|체크리스트 4단계 수행 결과|
|step4_time|TIMESTAMP|체크리스트 4단계 수행 완료 시간|
|defence|BOOLEAN|체크리스트 성공 여부|
|create_time|TIMESTAMP|체크리스트 수행 시간|

**성공 예제**

```json
GET /checklists/logs

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "checklist" : 1,
        "checklist" : "점검항목1",
        "device" : 1,
        "device_name" : "장비1",
        "step1" : true,
        "step1_time" : "2021-10-20 22:22:22",
        "step2" : true,
        "step2_time" : "2021-10-20 22:22:22",
        "step3" : true,
        "step3_time" : "2021-10-20 22:22:22",        
        "step4" : true,
        "step4_time" : "2021-10-20 22:22:22",
        "defence" : true,
        "create_time" : "2021-10-20 22:22:22",
    },
    { 
        "idx" : 2,
        "checklist" : 2,
        "checklist" : "점검항목2",
        "device" : 1,
        "device_name" : "장비1",
        "step1" : true,
        "step1_time" : "2021-10-20 22:22:22",
        "step2" : true,
        "step2_time" : "2021-10-20 22:22:22",
        "step3" : false,
        "step3_time" : "2021-10-20 22:22:22",        
        "step4" : false,
        "step4_time" : "2021-10-20 22:22:22",
        "defence" : false,
        "create_time" : "2021-10-20 22:22:22",
    },
 ]
}
```

### 점검 항목 로그 정보 조회 GET /checklists/logs/{log_idx}

**Request Parameters**

 점검 항목 수행 로그 정보 조회를 수행한다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|체크리스트 로그 idx|
|checklist|INTEGER|체크리스트 항목 idx|
|checklist_name|STRING|체크리스트 항목명|
|device|INTEGER|장비 idx|
|device_name|STRING|장비 이름|
|step1|BOOLEAN|체크리스트 1단계 수행 결과|
|step1_time|TIMESTAMP|체크리스트 1단계 수행 완료 시간|
|step2|BOOLEAN|체크리스트 2단계 수행 결과|
|step2_time|TIMESTAMP|체크리스트 2단계 수행 완료 시간|
|step3|BOOLEAN|체크리스트 3단계 수행 결과|
|step3_time|TIMESTAMP|체크리스트 3단계 수행 완료 시간|
|step4|BOOLEAN|체크리스트 4단계 수행 결과|
|step4_time|TIMESTAMP|체크리스트 4단계 수행 완료 시간|
|defence|BOOLEAN|체크리스트 성공 여부|
|create_time|TIMESTAMP|체크리스트 수행 시간|


**성공 예제**

```json
GET /checklists/logs/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "idx" : 1,
        "checklist" : 1,
        "checklist" : "점검항목1",
        "device" : 1,
        "device_name" : "장비1",
        "step1" : true,
        "step1_time" : "2021-10-20 22:22:22",
        "step2" : true,
        "step2_time" : "2021-10-20 22:22:22",
        "step3" : true,
        "step3_time" : "2021-10-20 22:22:22",        
        "step4" : true,
        "step4_time" : "2021-10-20 22:22:22",
        "defence" : true,
        "create_time" : "2021-10-20 22:22:22",
    }
}
```

### 데시보드 통계지수 조회 GET /dashboard/statistics

**Request Parameters**

 데시보드 페이지의 통계지수를 제공한다. 이때 통계지수에는 전체 로그 개수, 공격 유형, 공격 로그 개수, 등록된 장치 수, 모듈 수를 포함한다. 변화량 값들은 time에 정의된 시간을 기준으로 [시작 ~ (현재시간 - 기준시간)] 값과 [시작 ~ 현재시간] 값을 비교하여 변화량을 나타낸 값이다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|전체 로그 개수|
|total_count_change|INTEGER|전체 로그 개수 변화량|
|attack_count|INTEGER|공격 로그 개수|
|attack_rate|INTEGER|전체 로그 대비 공격 로그 비율|
|attack_count_change|INTEGER|공격 로그 개수 변화량|
|attack_rate_change|INTEGER|공격 로그 비율 변화량|
|attack_type|INTEGER|공격 유형 수|
|error_count|INTEGER|장애 로그 개수|
|error_rate|INTEGER|전체 로그 대비 장애 로그 비율|
|error_count_change|INTEGER|장애 로그 개수 변화량|
|error_rate_change|INTEGER|전체 로그 대비 장애 로그 비율 변화량|
|general_count|INTEGER|일반 로그 개수|
|general_rate|INTEGER|전체 로그 대비 일반 로그 비율|
|general_count_change|INTEGER|일반 로그 개수 변화량|
|general_rate_change|INTEGER|일반 로그 비율 변화량|
|device_count|INTEGER|장치 수|
|device_type|INTEGER|장치 유형 수|
|module_count|INTEGER|모듈 수|
|module_type|INTEGER|모듈 유형 수|

**성공 예제**

```json
/dashboard/statistics?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
        "total_count" : 100,
        "total_count_change" : 20,
        "attack_count" : 20,
        "attack_rate" : 20,
        "attack_count_change" : 20,
        "attack_rate_change" : 20,
        "attack_type" : 4,
        "error_count" : 10,
        "error_rate" : 20,
        "error_count_change" : 20,
        "error_rate_change" : 20,
        "general_count" : 80,
        "general_rate" : 20,
        "general_count_change" : 20,
        "general_rate_change" : 20,
        "device_count" : 30,
        "device_type" : 10,
        "module_count" : 60,
        "module_type" : 20,
    }
}
```

### 데시보드 시간별 전체 로그 개수 조회 GET /dashboard/logs

**Request Parameters**

 데시보드 페이지의 시간별 전체 로그 개수를 제공한다. 단위는 5분, 10분 요청이다. 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|date|TIMESTAMP|기준 날짜|
|total_count|INTEGER|전체 로그 개수|
|attack_count|INTEGER|공격 로그 개수|
|attack_rate|INTEGER|전체 로그 대비 공격 로그 비율|
|error_count|INTEGER|장애 로그 개수|
|error_rate|INTEGER|전체 로그 대비 장애 로그 비율|
|general_count|INTEGER|일반 로그 개수|
|general_rate|INTEGER|전체 로그 대비 일반 로그 비율|

**성공 예제**

```json
/dashboard/logs?start=2020-01-01&end=2020-12-31&time=5

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "date" : "2020-01-01 00:05:00",
        "total_count" : 100,
        "attack_count" : 20,
        "attack_rate" : 20,
        "error_count" : 10,
        "error_rate" : 20,
        "general_count" : 80,
        "general_rate" : 20,
    }
 ]
}
```



### 데시보드 공격 유형별 로그 정보 조회 GET /dashboard/logs/attack

**Request Parameters**

 데시보드 페이지의 공격 유형별 로그 정보(비율/개수)를 제공한다. 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|security_name|STRING|보안 카테고리명 ex) "SQL INJECTION"|
|log_count|INTEGER|보안 카테고리별 로그 수 ex) 30개|
|log_percent|STRING|보안 카테고리별 로그 비율, 전체 공격 로그 기준 ex) 30개|

**성공 예제**

```json
/dashboard/logs/attack?start=2020-01-01&end=2020-12-31&time=5

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
    { 
        "security_name" : "SQL Injection" ,
        "log_count" : 20 ,
        "log_percent" : 20 ,
    },
 ]
}
```


### 데시보드 공격 유형별 시간별 로그 개수 조회 GET /dashboard/logs/attack/detail

**Request Parameters**

 데시보드 페이지의 공격 유형별를 시간별로 로그 개수를 제공한다. 단위는 5분, 10분 요청이다. 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|
|time|INTEGER|시간 기준 표시, 분 단위로 표현한다, [0-9]* ex) 5, 1440(하루) 등등|
|security|INTEGER|보안 카테고리 종류 선택 [0-9]* ex) 전체 : 0 or None, 보안 카테고리 Idx|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|date|TIMESTAMP|기준 날짜|
|total_count|INTEGER|전체 로그 수|

**성공 예제**

```json
/dashboard/logs/attack?start=2020-01-01&end=2020-12-31&time=5&security=1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "date" : "2020-01-01 00:05:00",
        "total_count" : 100,
    },
    { 
        "date" : "2020-01-01 00:10:00",
        "total_count" : 200,
    }
 ]
}
```

### 데시보드 구성별 로그 비율 조회 GET /dashboard/logs/group

**Request Parameters**

 데시보드 페이지의 장비 구성별로 로그 비율을 제공한다. 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|start|TIMESTAMP|통계를 낼 기준의 시작 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-01-01, null일 경우, 1970-01-01을 기준으로 한다.|
|end|TIMESTAMP|통계를 낼 기준의 마지막 날짜, \d{4}-(0[1-9]\|1[012])-(0[1-9]\|[12][0-9]\|3[01]) ex) 2020-12-31, null 값일 경우, 현재 날짜를 기준으로 한다.|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|environment_name|STRING|장비 환경구성명|
|total_count|INTEGER|전체 로그 개수|
|total_count_change|INTEGER|전체 로그 개수 변화량|
|attack_count|INTEGER|공격 로그 개수|
|attack_rate|INTEGER|전체 로그 대비 공격 로그 비율|
|error_count|INTEGER|장애 로그 개수|
|error_rate|INTEGER|전체 로그 대비 장애 로그 비율|
|general_count|INTEGER|일반 로그 개수|
|general_rate|INTEGER|전체 로그 대비 일반 로그 비율|

**성공 예제**

```json
/dashboard/logs/group?start=2020-01-01&end=2020-12-31

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "environment_name" : "계산대",
        "total_count" : 100,
        "attack_count" : 20,
        "attack_rate" : 20,
        "error_count" : 10,
        "error_rate" : 20,
        "general_count" : 80,
        "general_rate" : 20,
    },
    { 
        "environment_name" : "진열대",
        "total_count" : 100,
        "attack_count" : 20,
        "attack_rate" : 20,
        "error_count" : 10,
        "error_rate" : 20,
        "general_count" : 80,
        "general_rate" : 20,
    }
 ]
}
```

### 데시보드 대응 정책 리스트 조회 GET /dashboard/policies

**Request Parameters**

 데시보드 페이지의 적용할 장비가 많은 대응 정책부터 순서대로 리스트로 알려준다. 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|대응 정책 고유 idx|
|name|STRING|대응 정책 이름|
|description|STRING|대응 정책 설명|
|code|STRING|대응 정책 분류 코드|
|version|STRING|대응 정책 버전|
|apply_path|STRING|대응 정책 적용 파일 경로|
|release_path|STRING|대응 정책 해제 파일 경로|
|security|INTEGER|보안 카테고리 idx|
|securiity_name|STRING|보안 카테고리명|
|activate|Object|대응 정책 적용 중인 장비리스트|
|activate.idx|INTEGER|대응 정책 적용 중인 장비 Idx|
|activate.name|STRING|대응 정책 적용 중인 장비명|
|recommand|Object|대응 정책 적용을 추천하는 장비리스트|
|recommand.idx|INTEGER|대응 정책 적용을 추천하는 장비 Idx|
|recommand.name|STRING|대응 정책 적용을 추천하는 장비명|

**성공 예제**

```json
/dashboard/policies

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
    { 
        "idx" : 1,
        "name" : "대응 정책1",
        "description" : "대응 정책 설명입니다.",
        "version" : "1.1",
        "security" : 1,
        "security_name" : "SQL Injection",
        "code" : "ABC",
        "apply_path" : "/policy/apply/1",
        "release_path" : "/policy/release/1",
        "activate" : [
            {
                "idx" : 1,
                "name" : "Device1",
            }
        ],
        "recommand" : [
            {
                "idx" : 1,
                "name" : "Device1",
            }
        ]
    },
 ]
}
```

### 네트워크 카테고리 리스트 조회 GET /networks/categories

**Request Parameters**

네트워크 카테고리 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|네트워크 카테고리 idx|
|name|STRING|네트워크 카테고리 명|

**성공 예제**

```json
GET /networks/categories

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "LAN",
   },
  ]
}
```

### 네트워크 카테고리 정보 조회 GET /networks/categories/{category_idx}

**Request Parameters**

네트워크 카테고리 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|
|idx|INTEGER|네트워크 카테고리 idx|
|name|STRING|네트워크 카테고리 명|

**성공 예제**

```json
GET /networks/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "LAN",
   }
}
```

### 네트워크 카테고리 등록 POST /networks/categories

**Request Parameters**

네트워크 카테고리 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|네트워크 카테고리 명, [a-zA-Z0-9가-힣]* ex) "LAN"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|네트워크 카테고리 고유 idx|


**성공 예제**

```json
POST /networks/categories
{
    "name" : "LAN",
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 네트워크 카테고리 정보 수정 PUT /networks/categories/{category_idx}

**Request Parameters**

네트워크 카테고리 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|네트워크 카테고리 명, [a-zA-Z0-9가-힣]* ex) "LAN"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|네트워크 카테고리 고유 idx|


**성공 예제**

```json
PUT /networks/categories/1
{
    "name" : "LAN",
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 네트워크 카테고리 정보 삭제 DELETE /networks/categories/{category_idx}

**Request Parameters**

네트워크 카테고리 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /networks/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

### 보안 카테고리 리스트 조회 GET /securities/categories

**Request Parameters**

보안 카테고리 리스트를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|보안 카테고리 idx|
|name|STRING|보안 카테고리 명|

**성공 예제**

```json
GET /securities/categories

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { 
    "idx" : 1,
    "name" : "SQL INJECTION",
   },
  ]
}
```

### 보안 카테고리 정보 조회 GET /securities/categories/{category_idx}

**Request Parameters**

보안 카테고리 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|
|idx|INTEGER|보안 카테고리 idx|
|name|STRING|보안 카테고리 명|

**성공 예제**

```json
GET /securities/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
    "name" : "SQL INJECTION",
   }
}
```

### 보안 카테고리 등록 POST /securities/categories

**Request Parameters**

보안 카테고리 정보를 등록합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|보안 카테고리 명, [a-zA-Z0-9가-힣]* ex) "SQL INJECTION"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|보안 카테고리 고유 idx|


**성공 예제**

```json
POST /securities/categories
{
    "name" : "SQL INJECTION",
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```


### 보안 카테고리 정보 수정 PUT /securities/categories/{category_idx}

**Request Parameters**

보안 카테고리 정보를 수정합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|name|STRING|보안 카테고리 명, [a-zA-Z0-9가-힣]* ex) "SQL INJECTION"|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|idx|INTEGER|보안 카테고리 고유 idx|


**성공 예제**

```json
PUT /securities/categories/1
{
    "name" : "SQL INJECTION",
}
------
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : { 
    "idx" : 1,
   }
}
```

### 보안 카테고리 정보 삭제 DELETE /securities/categories/{category_idx}

**Request Parameters**

보안 카테고리 정보를 삭제합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|-|-|-|


**성공 예제**

```json
DELETE /securities/categories/1

{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : {}
}
```

## Status Code
API 호출 후 다음과 같은 HTTP status code가 반환됩니다. 
|Status Code|Description|
|-|-|
|200 OK|성공적인 요청|
|201 OK|200과 달리 요청에 성공하고, 새로운 리소소를 만든 경우 응답|
|202 OK|클라리언트 요청을 받은 후, 요청은 유효하나 서버가 아직 처리하지 않은 경우에 응답 `비동기 작업`|
|204 No Content|응답 body가 필요 없는 자원 삭제 요청(DELETE)같은 경우 응답한|
|400 Bad Request|클라이언트 요청이 미리 정의된 파라미터의 요구사항을 위반한 경우|
|401 Unauthorized|유효하지 않은 인증|
|403 Forbidden|인가되지 않은 요청|
|404 Not Found|찾을 수 없음|
|405 Method Not Allowd|제공하지 않는 메소드 사용 시|
|429 Too Many  Requests|너무 많은 요청 발생 시|
|500 Internal Server Error|서버 내부 오류|


## Responses

요청이 발생했을 때 다음과 같은 JSON 형식으로 반환됩니다.

|Filed|Type|Description|
|-|-|-|
|message|string|성공 또는 에러에 대한 정보를 포함하는 메시지. [messages](#Message)|
|outputs|object|성공적인 응답 결과|
|errors.message|string|에러 세부 사항 [Detail of the error](#Detail-of-the-error)|
|errors.property |string|에러가 발생한 위치|

Example Error Response
```json
{
   "message":"The request body has 2 error(s)",
   "outputs" : [],
   "errors":[
      {
         "message":"May not be empty",
         "property":"messages[0].text"
      },
      {
         "message":"Must be one of the following values: [text, image, video, audio, location, sticker, template, imagemap]",
         "property":"messages[1].type"
      }
   ]
}
```
## Message
JSON 응답의 Message 속성에서 발견되는 주요 오류 메시지는 다음과 같습니다.

|Message|Description|
|-|-|
|The request body has X error(s)|An error was found in the JSON data of the request body. The number of errors is displayed for "X". Further details are shown in the details[].message and details[].property properties.|


## Detail of the error

JSON 응답의 details[].message 속성에서 발견되는 오류의 세부 정보는 다음과 같습니다.

|Message|Description|
|-|-|
|`AUDIENCE_GROUP_CAN_NOT_UPLOAD_STATUS_EXPIRED`|This audience can't be used because it's been more than 180 days (15,552,000 seconds) since this audience was created.|