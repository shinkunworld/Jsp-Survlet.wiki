#### jsp 문서에서 JSTL선언
~~~
<%@ taglib uri="http://java.sun.com/sjp/jstl/core" prefix="c" %>
~~~
>c라는 프리픽스로 시작하는 태그는 위에 URI에서 가져오는 태그다 라고 입력

#### 변수를 선언하는 태그
~~~
<c:set var="변수이름" value="값" />
~~~
>${변수이름}으로 사용할 수 있다. 하지만 이 변수는 내부적으로 자바 변수로 선언되는게 아니라 page데이터 영역의 atribute로 선언되기 때문에
<%＝변수이름%>형태로는 출력 될 수 없다.

#### 변수를 제거하는 태그
~~~
<c:remove var="변수이름" />
~~~
>해당 이름의 변수가 사라진다.그런데 이렇게 선언할 경우 모든 scope에서 해당일므을 가진 변수는 다 제거하게 된다.

*특정 영역의 변수만 제거하고 싶을 경우
~~~
<c:remove var="변수이름" scope="request" />
~~~

#### 출력하는 태그
* <c:out>
~~~
<c:set var="aaa" value="<font color=red>ㅋㅋㅋ</font>"></c:set>
<c:out value="${aaa}" escapeXml="true"></c:out>
~~~
> 변수내용을 출력할떄 사용되는 태그 EL로도 출력할 수 있지만,<br>
아래와 같이 태그가 포함된 변수는 escapeXml항목을 ture/false 지정해서 태그를 포함해서 출력할지 적용해서 출력할지 결정할 수 있다.
* <c:if test="true:false">
~~~
<c:remove var="aaa"/>
<c:if test="${empty aaa ? true : false}" var="result">
	없다네ㅋㅋㅋ<br>
</c:if>
${result}
~~~
> test안의 내용이 true냐 false이냐에 따라서 내용을 출력하거나 출력하지 않는다. 따라서 EL형태를 응용해서 <c:if test="${10>0}"> 이렇게 표현한다면 EL은 true/false를 리턴할 것이고 그 값에 따라 동작됨.<br>

Ex)id값과 password모두가 들어왔는지 체크해서 처리하는 루틴도 고려가능
~~~
<c:if test="${(!empty param.id) && (!empty param.password) ? true : false}" var="result">
	두 값 모두 존재해요!!<br>
</c:if>
${result}
~~~

#### Switch태그
* <c:choose
~~~
<c:choose>
	<c:when test="${1 > 0}">
		1은 0보다 큽니다.<br>
	</c:when>
	<c:when test="${2 > 0}">
		2도 0보다 큽니다.<br>
	</c:when>
	<c:otherwise>
		왠만한 숫자는 0보다 크지요<br>
	</c:otherwise>
</c:choose>
~~~
>일종의 Switch문,결과는 "1은 0보다 큽니다"만 출력된다.Switch문의 특성답게 처음 일치하는 것만 출력되는것이다.<br>

ex)
~~~
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>

<html>
	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
		<title></title>
		<style></style>
		<script type="text/javascript"></script>
	</head>
	
	<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

	<body>

		<form action="jstl.jsp">
		
			<select name="name">
				<option value="장동건">장동건</option>
				<option value="권상우">권상우</option>
			</select>
			<input type="submit" value="전송">
		</form>
	
		<c:choose>
			<c:when test="${param.name == '장동건'}">
				${param.name}
			</c:when>
			<c:when test="${param.name == '권상우'}">
				${param.name}
			</c:when>
			<c:otherwise>
				선택 안했네..
			</c:otherwise>
		</c:choose>

	</body>
</html>
~~~

* <c:forEach>
~~~
<c:forEach var="임시변수명" begin="1" end="10">
	${임시변수명}<br>
</c:forEach>
~~~
> 1부터 10까지 출력하는 예제


~~~
<c:forEach var="임시변수명" begin="1" end="10" step="2">
	${임시변수명}<br>
</c:forEach>
~~~
> 1 3 5 7 9 순으로 증가하는 예제


~~~
<c:forEach var="배열 요소를 저장할 임시변수 이름" items="${배열이름}">
	${배열 요소를 저장할 임시변수 이름}<br>
</c:forEach>
~~~
> for문과 유사하다

#### 날짜 태그
~~~
<fmt:formatDate value="<%=new Date() %>" type="both"/>
~~~
> 날짜와 시간이 모두 출력하게 된다. type에 date,time 둘중 하나를 쓰면 하나만 나오게 된다.

#### 숫자와 관련된 태그
~~~
<fmt:formatNumber value="12345678" groupingUsed="true"/><br>
<fmt:formatNumber value="3.141592" pattern="#.##"/>
~~~
>위의 경우 세자리마다 끊어서 쉼표가 출력되고, 아래의경우 소수점 둘째짜리까지만 출력된다.