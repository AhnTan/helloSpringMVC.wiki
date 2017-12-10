로그인

) 웹페이지 접속시 인증 유무를 체크한다. 인증된 경우, 아래 3)번 작업을 수행하고 미인증시 인 증을 위한 로그인 폼(username, password)을 출력한다
<security:intercept-url pattern="/" access="isAuthenticated()" />

security 를 통해서 / 경로를 login 을 통해서 접속한다.

① 학기별 이수 학점 조회

String sqlStatment = "select year,semester,sum(grades) from grade where year<2018 group by year,semester";

① 2018 년도 이전의 정보들 중에서 학점들을 합한 값을 출력하여 반환한다.

링크를 처리하는 법 : `	@RequestMapping("/showlist") public String createOffers2(Model model,@RequestParam("year") int year,@RequestParam("semester")int semester) {

  List<Offer> offers = offerService.getDetail(year,semester);
  model.addAttribute("offers", offers);
  return "showlist"; 
}`

이런 식으로 @RequestParam 을 통해서 값을 전달한다.

public List<Offer> getDetail(int year, int semester) { // TODO Auto-generated method stub return offerDao.getOffers5(year,semester); }

서비스에게 전달된 값을 Dao에게 값들은 전달 한 후 Dao 에서 전달 받은 변수를 통해 해당 년도의 교과목 리스트를 받아 온다.

② 이수 구분별 학점 조회

public List<Offer> getOffers3() { // 이수 구분 별 학점 내역 String sqlStatment = "select division,sum(grades) from grade where year<2018 group by division"; List<Offer> offer = jdbcTemplate.query(sqlStatment, new RowMapper<Offer>() { public Offer mapRow(ResultSet rs, int rowNum) throws SQLException { Offer offer = new Offer(); offer.setGrades(rs.getInt("sum(grades)")); offer.setDivision(rs.getString("division")); return offer; } }); int sum =0; for(int i =0 ; i<offer.size(); i++) { sum += offer.get(i).getGrades(); } offer.add(new Offer("총점",sum)); return offer; } 이수 구분 별로 반환한 값을 을 통해 합한 값들을 새로운 객체를 생성해 총점 값을 더해서 반환해서 출력하여 보여준다.

# ③ 수강 신청하기

String sqlStatment = "insert into grade (year,semester,code,subject,division,grades) values (?,?,?,?,?,?);";

createoffer.jsp 파일에서 입력받은 값을들 전달해 데이터 베이스에 저장한다.

# ④ 수강 신청 조회 메뉴가 나온다

String sqlStatment = "select * from grade where year=2018"; 2018 년도에 있는 과목들을 받아와서 모두 출력해준다.