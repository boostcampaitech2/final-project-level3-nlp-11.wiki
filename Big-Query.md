
# 목차
1. [개요](#1-개요)
2. [구조](#2-구조)
3. [서비스 계정](#3-서비스-계정)

---
![](https://i.imgur.com/s5k08co.png)
## 1. 개요
Big Query는 Google CloudPlatform(GCP)에서 제공하는 데이터 웨어하우스 서비스입니다. 저희는 사용자가 검색한 쿼리, 검색 결과, 만족도 등의 데이터를 저장하기 위해서 이 서비스를 선택하게 되었습니다.
추후 이 데이터를 이용해 모델 평가, 업데이트를 통해 사용자가 만족할 수 있는 결과를 얻도록 하는 목표를 가지고 있습니다.

## 2. 구조
![](https://i.imgur.com/GBpJERK.png)

BigQuery는 GCP project > dataset > table 순의 위계로 관리됩니다. 자세한 DB 명세는 [여기](https://github.com/boostcampaitech2/final-project-level3-nlp-11/wiki/DB-%EB%AA%85%EC%84%B8)를 참고해주세요.

## 3. 서비스 계정
BigQuery는 Identity and Access Management(IAM)을 사용하여 액세스 권한이 관리됩니다. IAM이란, GCP에서 사용하는 액세스 권한 관리자입니다. 
저희는 서비스 계정을 이용하여 IAM 역할을 부여하도록 하였습니다.

![](https://i.imgur.com/jzlRZHv.png)

서비스 계정을 통해 저희 서버와 BigQuery와 연결을 시도하면서 생겼던 문제 중 하나가 권한 문제였습니다. 서비스 계정을 만들 때 꼭 액세스 권한에 대한 역할을 지정해 줘야 액세스가 가능했습니다.

서비스 계정을 만든 후, json 키를 생성 합니다. 서비스 계정 키를 가진 팀원들만 BigQuery에 액세스 할 수 있도록 합니다. 
저희는 키 파일을 팀원들끼리 공유 후, 키의 경로를 환경변수 `GOOGLE_APPLICATION_CREDENTIALS` 에 지정해 놓는 방법을 사용하였는데, 당연히 키가 저장된 경로는 저장소에 업로드하지 않겠지만, 완전한 보호 방법은 아닐 것이라 생각했습니다.

[서비스 계정 키 관리 권장사항](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys?hl=ko)에 따르면 사용자 간에 키를 전달하는 행위, 소스코드에 키를 저장하는 행위도 권장되지 않는다고 합니다.
편의를 위해 키를 업로드 및 공유해서 사용하였지만, 이런 행위가 보안에 취약해지게 만든다는 것을 알게 되었습니다. 저희는, 서비스 계정 키가 아닌 구글 계정 사용자 인증 정보를 이용한 로그인을 우선적으로 사용하여 보안을 개선할 수 있는 방법을 찾아냈습니다. 