# 목차
- [장소명, contentid](#장소명-contentid)
- [이미지, 장소 설명](#이미지-장소-설명)


## [Tour api](https://api.visitkorea.or.kr/main.do)

## 장소명, contentid
```
url = 'http://api.visitkorea.or.kr/openapi/service/rest/KorService/areaBasedList'
param = {
    'ServiceKey': 'KEY'.encode('utf8'),
    'MobileOS': 'ETC',
    'MobileApp': 'AppTest',
    '_type': 'json',
    'numOfRows': numOfRows,
    'areaCode':areaCode,
    'contentTypeId':contentTypeId,
}
```


## 이미지, 장소 설명
```
url = 'http://api.visitkorea.or.kr/openapi/service/rest/KorService/detailCommon'
param = {
    'ServiceKey': 'KEY'.encode('utf8'),
    'MobileOS': 'ETC',
    'MobileApp': 'AppTest',
    '_type': 'json',
    'defaultYN': 'N',
    'addrinfoYN': 'N',
    'overviewYN': 'Y',
    'firstImageYN': 'Y',
    'firstImage2YN': 'Y',
    'contentId':contentid
}
```
