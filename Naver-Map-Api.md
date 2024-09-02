## Naver Api 준비

---

네이버 클라우드 : https://www.ncloud.com/product/applicationService/maps
clientKey, ClientSecretKey 발급 후 ,

application.yml 에 추가

```jsx
naver:
  client:
    id: 클라이언트 키
    secret: 시크릿 키
```
![image](https://github.com/user-attachments/assets/6e64b5a0-ba00-4c20-bad4-306349c5b936)

web Dynamic Map, Static Map , Geocoding 선택!

- **Web Dynamic Map** (동적 지도)
    
    : 실시간으로 지도를 표시하고 상호작용할 수 있게함
    
    → 드래그, 확대/축소 , 마커 등 표시 O
    
- Static Map (정적 지도)
    
    : 고정된 이미지를 생성하는 서비스로 사용자와 상호작용 X
    
    → 특정 위치의 이미지를 불러오는 방식
    
- **Geocoding**
    
    : 주소를 위경도 좌표로 변환 / 위경도 좌표를 주소로 변환
    

‼️ 이번 프로젝트에서는 각각의 오프라인 부트캠프틀의 장소를 지도에 마킹하는 방식 사용

→ 주소를 통하여 위경도를 얻어내, 지도에 표시

## Geocode

---

![image](https://github.com/user-attachments/assets/f4817a98-d2e9-4edd-94f4-1ac74d971413)

![image](https://github.com/user-attachments/assets/a3f87d57-6904-493a-bc0f-8f3a43640172)

- *네이버 공식문서*

헤더에 네이버가 지정한 형식의 clientID, ClientSecret 을 넣기위한 코드

```java
HttpHeaders headers = new HttpHeaders();

headers.add("X-NCP-APIGW-API-KEY-ID", NAVER_CLIENT_ID);
headers.add("X-NCP-APIGW-API-KEY", NAVER_CLIENT_SECRET_ID);
```

네이버가 지정한 엔드포인트 지정하기 위한 코드로(addresss: 오프라인 부트캠프의 주소)

```java
String urlTemplate = "https://naveropenapi.apigw.ntruss.com/map-geocode/v2/geocode?query=" + address;
```



![image](https://github.com/user-attachments/assets/aee45613-aa65-4cd5-9daa-215992bc8f13)

→ 응답예시를 토대로 dto 생성

```java
@Data
public class Address {
    private String roadAddress;
    private String jibunAddress;
    private String englishAddress;
    private List<AddressElement> addressElements;
    private String x;
    private String y;
    private double distance;
}
```

```java
@Data
public class AddressElement {
    private List<String> types;
    private String longName;
    private String shortName;
    private String code;
}
```

```java
@Data
public class Meta {
    private int totalCount;
    private int page;
    private int count;
}
```

```java
@Data
@Builder
@AllArgsConstructor
public class NaverMapRes {
    private String status;
    private Meta meta;
    private List<Address> addresses;
    private String errorMessage;
}
```

네이버로 형식에 맞추어 요청을 보낸 후 , response 받는 코드

```java
ResponseEntity<NaverMapRes> response = restTemplate.exchange(
                urlTemplate,
                HttpMethod.GET,
                new HttpEntity<>(headers), //요청 헤더에 시크릿키 넣기
                NaverMapRes.class // 응답을 받을 타입 (dto)
        );
```

## Web Dynamic Map

---

지도의 크기를 조정하여 배치

```html
<div id="map" class="course-map" style="width: 80%; height: 400px;"></div>
```

부트캠프의 장소에 마커를 찍고, 

정보창을 보여줌 (클릭하면 정보창 사라지도록 이벤트 처리)

```jsx
const infowindow = new naver.maps.InfoWindow({
            content: `
                <div class="iw_inner custom_info_window">
                    <h3>${window.courseName}</h3>
                    <p>${window.courseLocation}</p>
                </div>`
        });
 
 naver.maps.Event.addListener(marker, "click", () => {
            if (infowindow.getMap()) {
                infowindow.close();
            } else {
                infowindow.open(map, marker);
            }
        });
```

