먼저 WEB-INF안의 jdbc.properties를 통해 데이터베이스와 연결을 해준다.

처음 접속 home.jsp에서의 로그인

바로 사용자가 접근권한이 있는지 없는지 체크를 하여 없다면 로그인 폼을 띄워 로그인을 요청한다.
로그인 후에 나머지 뷰(jsp)들은 permitAll을 주어 계속 접근이 가능하도록 해주었다.
사용자가 들어오면 filter로 url을 중간에 가로채고 authentication-manager를 통해 제일 상단의 루트에서는 isAuthenticated로 접근 권한을 체크한다.
spring-> appServlet안의 security-context에서 데이터베이스 안에 있는 username과 password들을 query문을 통해 가져오고 ref를 통해 서비스와 연결을 해준다.
<security:intercept-url pattern="/" access="isAuthenticated()" />

security 를 통해서 / 경로를 login 을 통해서 접속한다.



## 컨트롤러->서비스
컨트롤러안의 offerController.java를 통하여 각 뷰.jsp에게 값을 전해준다.
각 컨트롤러기능을 하는 코드는 OfferService.java를 통하여 값들을 받는것인데 서비스 또한 OfferDao.java를 통하여 데이터베이스에 접근하여 해당되는 값들을 가져 오는 것이다.


# 전체
## - 학기별 이수 조회 
### (Controller)
@RequestMapping("/check")
	public String showOffers2(Model model) {
		
		
		List<Offer> offers = offerService.getYear();
		model.addAttribute("offer", offers);
		
		
		return "check";
	}


위 check에서 가져온 값을 RequestParam을 통해 찾고자하는 년도,학기를 넘겨주어 해당되는 값을 데이터베이스에서 찾아 내도록 하였다.
@RequestMapping("/link")
	public String showOffers4(@RequestParam("year") int year, @RequestParam("term") int term, Model model) {
		
		List<Offer> offers = offerService.getLink(year, term);
		model.addAttribute("offer", offers);
		
		return "link";
	}



### (Service)
// 년도 + 학기 정보
	public List<Offer> getYear() {
		
		return offerDao.getyears();
	}

// 해당 년도+학기를 토대로 수강과목들 가져옴
	public List<Offer> getLink(int year, int term){
		
		//return (List<Offer>)offerDao.getLink(offers);
		return offerDao.getLinks(year, term);
	}
	


### (OfferDAO) - 위 쿼리문을 통해 년도와,학기, 학점을 더한 값을 찾아냄
// 년도와 학기를 구분하여 가져옴
		public List<Offer> getyears(){
			String sqlStatement = "select year, term, sum(grade) from offers group by year, term" ;
			
			
			return jdbcTemplate.query(sqlStatement,	new RowMapper<Offer>(){
						@Override
						public Offer mapRow(ResultSet rs, int rowNum) throws SQLException {
							//rs = record   
							Offer offer = new Offer();
							
							//offer.setNum(rs.getInt("num"));
							offer.setYear(rs.getInt("year"));
							offer.setTerm(rs.getInt("term"));
							//offer.setSubject(rs.getString("subject"));
							//offer.setCode(rs.getString("code"));
							//offer.setDivision(rs.getString("division"));
							offer.setGrade(rs.getInt("sum(grade)"));
							
							return offer;
						}
				});
		}

// 링크버튼을 누르면 해당되는 과목들을 가져옴
	public List<Offer> getLinks(int year, int term){
		
		String sqlStatement = "select subject, code, division from offers where year=? and term=?";
		
		return jdbcTemplate.query(sqlStatement,	new Object[] {year, term}, new RowMapper<Offer>(){
				



## - 이수구분별 조회
### (Controller)
	@RequestMapping("/check2")
	public String showOffers3(Model model) {
		List<Offer> offers = offerService.getDetails();
		model.addAttribute("offers", offers);
		
		return "check2";
	}
### (Service)
//학점내역
	public List<Offer> getDetails() {
		
		return offerDao.getDetail();
	}
	

### (offerDAO) -  Group by로 묶어서 중복값을 제거해주면서 합계를 구해주었다.
// 이수내용과 각 이수총점들
		public List<Offer> getDetail(){
			String sqlStatement = "select division, sum(grade) from offers group by division";
			
			
### (view) - 이수 총학점을 구하기 위해서 view에서 전에 전달 받은 이수별 총학점들을 for문을 통하여 더하여 출력하게 해주었다.	
<c:forEach var="offers" items="${offers}"> 
<!-- c:set은 총 합을 구하기 위해서 선언해준 sum변수 -->
	<th><c:out value="${offers.grade}"></c:out> <c:set var= "sum" value="${sum + offers.grade}"/> </th>
</c:forEach>
				
<td> <c:out value="${sum}"/> </td>
		

## - 수강 신청하기
### (view -> Controller)
뷰 form에서 입력받은 값들을 /docreate에 해당되는 컨트롤러 쪽으로 보내주어 vailid로 잘못 입력된 값이 있는체 없는지 체크해주어 
다음 뷰로 넘어 갈지 다시 입력을 받아야할지 먼저 체크를 해준다.
입력된 값들이 문제가 없다면 다음 뷰(offercreated.jsp)가 나오게 되고 홈 화면으로 다시 돌아갈 수 있는 링크를 달아주었다.
1. createoffer.jsp
<sf:form method ="post" action="${pageContext.request.contextPath}/docreate" modelAttribute="offer">
2. offercreated.jsp
 '<a href="#"　onClick='history.go(-2); return false; '> 홈화면으로 돌아가기</a>'


### (Controller)	
@RequestMapping("/docreate")
	public String createOffer(Model model, @Valid Offer offer, BindingResult result) {
		
		// valid로 잘못된 값이 입력(검증을함)되면 오류체크
		if(result.hasErrors()) {
			System.out.println("==Form data does not validated");
			List<ObjectError> errors = result.getAllErrors();
			for(ObjectError error : errors) {
				System.out.println(error.getDefaultMessage());
			}
			// 다시 form이 적용되있는 페이지로 감
			return "createoffer";
		}
		offerService.insert(offer);
		//System.out.println(offer);
		
		return "offercreated";
	}

### (Service)
// 데이터 추가 시키는 부분
	public void insert(Offer offer) {
		offerDao.insert(offer);
		
	}
	

### (OfferDAO) - 쿼리 문에 ?형태로 주어 form에서 입력받은 값들을 ?에 맞춰서 데이터베이스에 넣게 하였다.
	
String sqlStatement = "insert into offers (year, term, subject, code, division, grade) values (?, ?, ?, ?, ?, ?)";
						
return (jdbcTemplate.update(sqlStatement, new Object[]{year, term, subject, code, division, grade}) == 1);
		


## - 수강 신청 조회
### (Controller)	
	@RequestMapping("/future")
	public String futureOffer(Model model) {
		
		List<Offer> offer = offerService.getFuture();
		model.addAttribute("offer", offer);
		
		return "future";
	}
### (Service)
	// 2018년도 1학기 정보를 가져오는 부분
	public List<Offer> getFuture() {
			
		return offerDao.getFutures();
	}
	
### (OfferDAO) - 2018년도 1학기 수강을 신청만 받는 가정하에 쿼리문을 준 것이다.
	String sqlStatement = "select * from offers where year=? and term=?";
			
			return jdbcTemplate.query(sqlStatement, new Object[] {2018, 1},