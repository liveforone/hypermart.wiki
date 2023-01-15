> 스프링을 기준으로 설명합니다. 또한 로컬스토리지에서 토큰을 보관하는 것을 전제로 합니다.

## 일반 리다이렉트의 다른점
* 일반적인 리다이렉트는 아래와 같은 방식으로 한다.
* 301 status를 넣어주고 헤더를 넣어 리다이렉트한다.
* 헤더에는 보통 uri(경로)가 들어간다.
```
return ResponseEntity
        .status(HttpStatus.MOVED_PERMANENTLY)
        .headers(httpHeaders)
        .build();
```

## 문제 직면
* 일반적인 리다이렉트를 할경우 jwt를 사용중이라면 403 코드가 뜬다.
* 가장 기본인 세션기반의 스프링 시큐리티를 사용하게되면,
* 리다이렉트를 신경쓰지않아도된다.
* 권한부터 모든것들이 잘 매핑되어 들어가기 때문이다.
* 그런데 jwt는 그렇지 않다. 
* 토큰기반이고 stateless 하기때문에 토큰이 없다면 권한 매핑을 할 수 없다.
* 따라서 일반적인 리다이렉트를 하게되면 인증되지 않은 사용자로 분류하게 되는것이다.
* 즉 문제가 생기지 않으려면 리다이렉트를 할때에는 토큰을 헤더에 걸어주어야한다는것이다.

## 나의 해결법
* 이 jwt토큰을 어떻게 넣어서 보내줄수있을까를 고민했다.
* 방법은 두가지가 나왔다. 
* 첫째는 지금 설명해줄 서버에서 리다이렉트하는 방법,
* 둘째는 프론트단에서 리다이렉트하는 방법이다.
* 서버에서는 HttpHeaders를 이용하면된다.
* 생각보다 많은 set메서드를 지원한다.
* ResponseEntity만 붙잡고 있으면..답이 안나오지만,
* HttpHeaders를 사용하면 문제가 풀리게된다.
* setBearerAuth()메서드는 jwt토큰이 사용하는 Bearer형태의 권한을 세팅할 수 있게 해준다.
* 이 형태가 아니여도 상당히 다양한 형태의 권한을 세팅하게 도와준다.
* 여기에 httpmethod를 세팅할 수 있게 해주는 setAccessControlRequestMethod()를 사용하면,
* 원하는 httpmethod를 세팅할 수 있다.
* 아래는 예시이다.
```
public static ResponseEntity<String> makeResponseEntityForRedirect(
    String inputUrl,
    HttpServletRequest request
) {
    String url = "http://localhost:8080" + inputUrl;
    String token = JwtAuthenticationFilter.resolveToken(request);

    HttpHeaders httpHeaders = new HttpHeaders();
    httpHeaders.setBearerAuth(token);  //jwt 토큰 세팅
    httpHeaders.setLocation(URI.create(url));  //uri 세팅
    httpHeaders.setAccessControlRequestMethod(HttpMethod.GET);  //httpmethod 세팅

    return ResponseEntity
            status(HttpStatus.MOVED_PERMANENTLY)
            .headers(httpHeaders)
            .build();
}
```

## 프론트 단에서 리다이렉트 시 해결법
* 프론트에서 사용하고 싶다면 url 파라미터를 활용하면 된다.
* 물론 조금 위험하다. jwt의 최대 단점인 토큰 탈취에 취약하기 때문이다....
* 아래의 형태로 파라미터에 토큰을 담어 넘겨준다면 프론트단에서 토큰을 활용해 쉽게 리다이렉트 할 수 있다.
* 또한 로컬스토리지를 활용하는 방법도 있으나, 백엔드 중심인 해당 프로젝트에서는 거기까지 들어가진 않겠다.
* 아래는 예시이다.
```
return ResponseEntity.ok("/경로?token=" + token);
```