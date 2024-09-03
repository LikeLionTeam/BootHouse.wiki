---

## Selenium

: 웹 페이지의 콘텐츠가 자바스크립트에 의해 동적으로 변화할 때 사용하는 도구

의존성 추가

```java
implementation 'org.seleniumhq.selenium:selenium-java'
```

webDriver 설치

https://developer.chrome.com/docs/chromedriver/downloads?hl=ko

→ 크롬 정보(버전) 에 맞는 chromeDriver 설치 후 , 사용할 위치로 옮겨줌

- application.yml 파일

```java
webdriver:
  id: "webdriver.chrome.driver"
  path: "webDriver를 사용할 위치"
```

<aside>
❗❗확인할수없는 다운로드 ~~ 오류시 (맥)❗❗

`sudo xattr -r -d com.apple.quarantine <크롬드라이버 경로>`

</aside>

```java
// 크롤링을 진행할 서비스에 넣어줌

private WebDriver webDriver;

@Value("${webdriver.id}")
private String WEB_DRIVER_ID;

@Value("${webdriver.path}")
private String WEB_DRIVER_PATH;

@PostConstruct
    public void init(){
        System.setProperty(WEB_DRIVER_ID, WEB_DRIVER_PATH);

        ChromeOptions options = new ChromeOptions();
        options.addArguments("--headless"); // 브라우저를 창 없이 실행하기 위한 옵션
        options.addArguments("--window-size=1000,800"); //창 크기 고정
        this.webDriver = new ChromeDriver(options);

    }
```

## 셀레니움을 이용하여 데이터를 크롤링 해오는 방법

- cssSelector 사용
    
    : 크롤링 하려는 페이지의 원하는 부분 우클릭 → 검사 클릭 → cssSelector 복사
    
    `findElements(By.cssSelector("복사해온 cssSelector"));`
    
    ex)
    `elements = webDriver.findElements(By.cssSelector("body > main > section > div:nth-child(5) > div > section > ul > li"));`
    
    → cssSelector는 특정 태그나 단순한 클래스/ID를 이용하여 데이터를 찾아올때 유리 (속도 빠름)
    
- xPath 사용
    
    : 크롤링 하려는 페이지의 원하는 부분 우클릭 , 검사 → xPath 복사
    
    `findElements(By.xpath("복사해온 xpath"));`
    
    ex)
    `testExists = webDriver.findElement(By.xpath("//*[contains(text(), '선발절차')]"));`
    
    → xpath는  요소 내 특정 텍스트를 찾는 작업에 유리 (속도 느림)
    

<aside>
❗

**크롤링을 진행하며 생겼던 오류 & 해결방법**

1. 부트텐트 페이지 창 크기 조절 → 내부 레이아웃이 변하여
    
    지정해 준 cssSelector가 제대로 작동하지않아 오류 발생
    
    ➤ 옵션을 통해 창 크기를 고정하여 해결
    
2. 각각의 페이지에 접속할때, 로딩시간이 충분하지않아 데이터들을 제대로 불러오지 못함

    ➤  `Thread.sleep(2000);`  명령어를 통해 로딩 시간 확보하여 해결
</aside>