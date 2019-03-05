# Redirect 와 Forward의 차이
#### Jsp환경에서 현재 작업중인 페이지에서 다른페이지로 이동하는 두가지의 방식의 페이지 전환기능.
***
#### 사례를 통해 redirect와 forward의 차이점
>여기서 고객은 클라이언트이고, 123번은 URL이며, 상담원은 서버가 된다.

### Redirect
1. 고객이 고객센터로 상담원에게 123번으로 전화를 건다.
2. 상담원은 고객에게 다음과 같이 이야기한다. 고객님 해당 문의사항은 124번으로 다시 문의 해주시겠어요?
3. 고객은 다시 124번으로 문의해서 일을 처리한다.

### Forward
1. 고객이 고객센터로 상담원에게 123번으로 전화를 건다.
2. 상담원은 해당 문의사항에 대해 잘알지 못해서 옆의 다른 상담원에게 해당 문의사항에 답을 얻는다.
3. 상담원은 고객에게 문의사항을 처리해준다.
***
>### Redirect특징
* 새로운 페이지에서는 request,response객체가 새롭게 생성된다.
(123번에서 고객에 요청했던 문의사항은 사라지고 124번으로 다시 걸어서 요청한 문의사항을 다시 말해야한다.)
* 다른 web container에 있는 주소로 이동이 가능하다(ex 123>124)
* 웹 브라우저는 URL을 지시된 주소로 바꾸고 그 주소로 이동한다.

>### Forward 특징
* 현재 실행중인 페이지와 forward에 의해 호출될 페이지는 request,response 객체를 공유한다. (고객이 요청한 문의사항은 고객이 전화를 끊을 때까지 유효한다.
* 동일한 web container에 있는 페이지로만 이동이 가능하다.
* 웹 브라우저에는 최초 호출한 URL만 표시되고, 이동한 페이지의 URL정보는 볼수가 없다.
***
### Redirect와 Forward 정리
Redirect | Forward
------------ | -------------
URL변화 | URL변화 X
객체의 재사용X | 객체의 재사용

>Redirect의 경우 최초 요청을 받은 URL1에서 클라이언트에 Redirect할 URL2를 리턴하고, 클라이언트에게 전혀 새로운 요청을 생성하여
URL2 다시 요청을 보낸다. 따라서 처음 보냈던 최초의 요청정보는 더이상 유효하지 않게 된다.
***
### 즉 ,시스템(session,DB)에 변화가 생기는 요청（로그인, 회원가입, 글쓰기）의 경우 redirect방식으로 응답하는 것이 바람직하며, 시스템에 변화가 생기지 않는 단순조회(리스트보기,검색)의 경우 forward방식으로 응답하는 것이 바람직하다.

### 코드로서의 차이
>Redirect
```{.java}
import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;


@WebServlet("/Redirect")
public class Redirect extends HttpServlet {
	private static final long serialVersionUID = 1L;

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		response.sendRedirect("/example/sampleServlet");
```
>Forward
```{.java}
import java.io.IOException;
import javax.servlet.RequestDispatcher;//임폴트 추가 
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/Forward")
public class Forward extends HttpServlet {
	private static final long serialVersionUID = 1L;

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		RequestDispatcher dispatcher = request.getRequestDispatcher("/WEB-INF/jsp/forward.jsp");
		dispatcher.forward(request, response);
	}
```
