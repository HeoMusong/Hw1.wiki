Model - Controller - View - Service 패키지 생성

Controller 패키지
DoLogin.java => id, password 받아와서 검사 후, 맞으면 loginSuccess.jsp로, 틀리면 loginFail.jsp로 이동시킨다.
DoRegister.java => id. password, name, gender, email 을 받은 후, registerSuccess.jsp로 이동
Home.java => action을 취했을 때, 이동할 페이지를 설정

Model 패키지
Customer.java => id, password, name, gender, email 선언 후, getter, setter, 생성자 선언.

Service 패키지
CustomerService.java -> 고객정보를 바로 가져와서 맞을 때와 틀렸을 때의 리턴값을 각각 넘겨준다.

View 폴더
Error.jsp => 에러 페이지
loginFail.jsp => 로그인에 실패했을 때 메시지를 띄우고, 홈페이지로 다시 돌아가는 버튼
loginForm.jsp => 로그인 화면 창이 디자인 되있다.
loginSuccess.jsp => 로그인에 성공했을 때 메시지를 띄우고, 홈페이지로 다시 돌아가는 버튼 
registerForm.jsp => 등록 화면 창이 디자인 되있다.
registerSuccess.jsp => 등록했다는 메시지 띄우고, 홈페이지로 다시 돌아가는 버튼