
# 목차
- [1. 개요](#1-개요)
- [2. 환경 설정](#2-환경-설정)
- [3. API documentation](#3-api-documentation)
	- [[GET] /get_similar/](#get-get_similar)
	- [Parameters](#parameters)
	- [Responses](#responses)
	- [[GET] /predict/](#get-predict)
		- [Parameters](#parameters-1)
		- [Responses](#responses-1)
	- [[POST] /survey/](#post-survey)
		- [Request body](#request-body)
		- [Responses](#responses-2)

---
## 1. 개요
![](https://i.imgur.com/FrS2zke.png)
FastAPI는 Starlette과 Pydantic기반으로 구성된 api 빌드를 위한 웹 프레임워크입니다.
저희는 비교적 빠르게 배워서 코드를 작성할 수 있는 장점을 가지고 있는 FastAPI를 저희 모델의 inference 결과를 서빙해주는 도구로 선택했습니다.

## 2. 환경 설정
서빙에 필요한 패키지를 poetry로 관리합니다. 따라서, 필요한 패키지 설치를 위해 poetry가 설치되어 있어야 합니다.
자세한 내용은 [여기](https://mycogno.notion.site/BE-5b57a6ac24264fa6b5f43f5bd6e0eed0)를 참고해주세요.


## 3. API documentation
### [GET] /get_similar/

<aside>
✔️ 명소와 지역을 입력하면 비슷한 장소 리스트를 반환합니다.

</aside>

### Parameters

- query*: string
- location: string (default=”전국”)

### Responses

```bash
{
  "location": str,
  "places": List[str]
}
```

---

### [GET] /predict/

<aside>
✔️ 장소를 묘사한 query에 대한 유사 명소를 예측합니다.

</aside>

#### Parameters

- query*: string
- location: string (default=”전국”)

#### Responses

```bash
{
  "location": str,
  "places": List[str]
}
```

---

### [POST] /survey/

<aside>
✔️ query, location, place, 만족도 여부를 BigQuery db로 전송하고 timestamp를 반환합니다.

</aside>

#### Request body

```bash
{
  "query": str,
  "location": str,
  "place": str,
  "is_good": bool
}

//ex)
{
  "query": "가을에 산책하기 좋은 곳",
  "location": "전국",
  "place": "경희궁",
  "is_good": true
}
```

#### Responses

```bash
{
  "timestamp": datetime
}

//ex)
{
  "timestamp": "2021-12-19 19:19:06"
}
```