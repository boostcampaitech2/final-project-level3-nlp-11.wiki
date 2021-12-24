
# 목차
- [1. 개요](#1-개요)
- [- 화면을 녹화할 수 있는 Record 기능도 제공](#--화면을-녹화할-수-있는-record-기능도-제공)
- [2. 구조](#2-구조)
- [3. 실 작동 모습](#3-실-작동-모습)

---


## 1. 개요
대표적인 프로토타이핑 도구로서 자주 사용하는 위잿 존재하며 기존에 만든 함수 재활용 가능하다
가장 빠르게 데이터 어플리케이션을 만들 수 있는 방법이며 앱을 만드는 미니멀한 프레임 워크이다

장점
- 간단하게 파이썬 코드로 앱을 빌드할 수 있음
- 인터랙티브한 기능 제공(백엔드 개발이나 HTTP 요청 구현할 필요 없음)
- 다양한 예시 제공
- 커뮤니티에서 개발한 Component도 존재
- Streamlit에서 배포할 수 있는 시스템 제공(단, 신청 필요)
- 화면을 녹화할 수 있는 Record 기능도 제공
- 

## 2. 구조

```
root
├─src
│  │  app.py
│  │
│  ├─api
│  │      model.py
│  │      survey.py
│  │      tour_api.py
│  │
│  ├─components
│  │      header.py
│  │      main_list_item.py
│  │
│  ├─model
│  │      dense.py
│  │      elastic_search.py
│  │      model_index.py
│  │      retrieval_similar.py
│  │
│  ├─pages
│  │      info.py
│  │      main.py
│  │      similar.py
│  │
│  ├─styles
│  │      main_list.py
│  │
│  └─util
│          get_cookie.py
│          get_name_list.py
│          theme_name_tuple.py
│
└─static
        logo.png
```
## 3. 실 작동 모습

![](https://i.imgur.com/cOAnd7c.png)
![](https://i.imgur.com/3JfCJhy.png)
