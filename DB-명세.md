# 목차
- [log_similar_data](#log_similar_data)
- [search_result](#search_result)
- [log_survey_data](#log_survey_data)
---
## log_similar_data
유사 명소 검색에 대한 결과를 기록합니다.

### schema
| name | type | description |
| -------- | --------| ------- |
| location | STRING | 지역명
| input_place | STRING | 입력한 장소명
| output_place | STRING | 결과 장소명
| time | TIMESTAMP | 검색 시각

### example 
![](https://i.imgur.com/FwCCF2y.png)

## search_result
명소 검색에 대한 결과를 기록합니다.

### schema
| name | type | description |
| -------- | --------| ------- |
| query | STRING | 사용자가 입력한 묘사
| location | STRING | 지역명
| place | STRING | 결과 장소명
| time | TIMESTAMP | 검색 시각

### example
![](https://i.imgur.com/Q70Od33.png)

## log_survey_data
검색 결과에 대한 사용자 만족도 여부와 검색 결과를 함께 기록합니다.
![참고](https://i.imgur.com/DE7KmT4.png)



### schema
| name | type | description |
| -------- | --------| ------- |
| query | STRING | 사용자가 입력한 묘사
| location | STRING | 지역명
| place | STRING | 결과 장소명
| time | TIMESTAMP | 검색 시각
| is_good | BOOLEAN | 추천에 대한 만족 여부

### example
![](https://i.imgur.com/oFsQunb.png)
