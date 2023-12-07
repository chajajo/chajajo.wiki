# ✅ MyPage

### ✔️ **회원정보**
- '회원정보' 탭을 통해 정보를 읽기
- '정보수정' 탭을 통해 정보를 수정하면 자동으로 회원정보 업데이트
- '회원탈퇴' 탭을 통해 사용자 정보를 삭제하고 로그아웃 처리 후 메인 페이지 이동

<br>

### 🔢 code
<details>
<summary>MyPageController.java</summary>
<div markdown="1">

```java
@Controller
@Log4j
@RequestMapping(value = "/mypage")
public class MyPageController {
	@Autowired
	MemberService memberservice;
	
	@Autowired
	private QnABoardService qnaservice;
	
	@Autowired
	private ServiceService serviceservice;

	// 회원 정보 페이지 이동
	@RequestMapping(value = "userinfo", method = RequestMethod.GET)
	public void userinfoGET(RedirectAttributes rttr, Principal principal, Model model, MemberVO member) throws Exception {

		String id =  principal.getName();
		log.info("C: 회원정보보기 GET의 아이디 " + id);

		MemberVO member1 = memberservice.userinfo(id);

		model.addAttribute("memberInfo", member1);
		log.info("C: 회원정보보기 GET의 VO " + member1);
	}

	// 정보 수정 페이지 이동
	@RequestMapping(value = "infomodify", method = RequestMethod.GET)
	public String infomodifyGET(Principal principal, Model model) throws Exception {
		String id =  principal.getName();
		model.addAttribute("memberInfo", memberservice.userinfo(id));
		return "/mypage/infomodify";
	}

	@RequestMapping(value = "/infomodify", method = RequestMethod.POST)
	public String infomodifyPOST(HttpSession session, HttpServletRequest request, MemberVO member,
			RedirectAttributes rttr) throws Exception {
		log.info("회원정보수정 입력페이지 POST");
		String pwInDb = memberservice.searchById(member.getUserId());

		PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		Boolean isMatches = passwordEncoder.matches(member.getPassword(), pwInDb);
		System.out.println(isMatches);

		session = request.getSession();
		if (isMatches == true) {
			try {
				memberservice.infomodify(member, pwInDb);
				
				session.setAttribute("phone", member.getPhone());
				session.setAttribute("email", member.getEmail());

				rttr.addFlashAttribute("updatedPhone", memberservice.userinfo(member.getEmail()));
				rttr.addFlashAttribute("updateEmail", memberservice.userinfo(member.getPhone()));
				rttr.addFlashAttribute("success", "수정이 완료되었습니다.");
				return "redirect:/mypage/userinfo"; // 수정 성공 시 리다이렉트할 경로
			} catch (Exception e) {
				e.printStackTrace();
			}
		} else {
			rttr.addFlashAttribute("error", "비밀번호가 일치하지 않습니다.");
		}
		return "redirect:/mypage/infomodify";
	}

	// 회원 탈퇴 페이지 이동
	@RequestMapping(value = "/userout", method = RequestMethod.GET)
	public String useroutGET(HttpSession session) throws Exception {
		log.info("C: 회원정보 삭제 GET");
		return "/mypage/userout";
	}

	@RequestMapping(value = "/userout", method = RequestMethod.POST)
	public String useroutPOST(HttpSession session, HttpServletRequest request, MemberVO member, RedirectAttributes rttr)
			throws Exception {
		String pwInDb = memberservice.searchById(member.getUserId());

		PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		Boolean isMatches = passwordEncoder.matches(member.getPassword(), pwInDb);
		System.out.println(isMatches);

		session = request.getSession();
		if (isMatches == true) {
			try {
				memberservice.userout(member, pwInDb);
				rttr.addFlashAttribute("success", "탈퇴가 완료되었습니다.");
				return "redirect:/member/logout.do"; // 탈퇴 성공 시 리다이렉트할 경로
			} catch (Exception e) {
				e.printStackTrace();
			}
		} else {
			rttr.addFlashAttribute("error", "비밀번호가 일치하지 않습니다.");
		}

		return "redirect:/mypage/userout";

	}
}

```

</div>
</details> 


<details>
<summary>MemberServiceImpl.java</summary>
<div markdown="1">

```java
@Service
public class MemberServiceImpl implements MemberService {

	@Autowired
	MemberMapper mapper;

	@Autowired
	private PasswordEncoder pwEncoder;

	// 회원정보 보기
	@Override
	public MemberVO userinfo(String userId) {
		System.out.println("readMember()실행");
		MemberVO member = null;

		try {
			member = mapper.userinfo(userId);
		} catch (Exception e) {
			e.printStackTrace();
		}

		return member;
	}

	@Override
	public String searchById(String userId) throws Exception {
		System.out.println("searchById() 실행");
		MemberVO member = mapper.searchById(userId);
		return member.getPassword();
	}

	// 회원정보수정
	@Override
	public void infomodify(MemberVO member, String pwInDb) {
		try {
			mapper.infomodify(member);
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

	// 회원정보탈퇴
	public void userout(MemberVO member, String pwInDb) {
		try {
			mapper.deleteUserFavorite(member.getUserId());
			mapper.delteUserCondition(member.getUserId());
			mapper.deleteUserAuth(member.getUserId());
			mapper.deleteUserInfo(member.getUserId());
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}

```

</div>
</details>

<details>
<summary>MemberMapper.xml</summary>
<div markdown="1">

```java
<mapper namespace="org.chajajo.mapper.MemberMapper">
	<!-- 정보보기 -->
	<select id="userinfo" resultType="org.chajajo.domain.MemberVO">
		select *
		from user_info
		where
		USER_ID = #{userId}
	</select>

	<select id="userinfoWithIDPW"
		resultType="org.chajajo.domain.MemberVO">
		select * from user_info where USER_ID=#{userId} and
		PASSWORD=#{password}
	</select>

	<select id="searchById" resultType="org.chajajo.domain.MemberVO">
		select password from
		user_info
		where USER_ID =
		#{userId}
	</select>

	<!-- 회원정보변경 -->
	<update id="infomodify">
		update user_info
		set EMAIL=#{email}, PHONE=#{phone}
		where
		USER_ID=#{userId}
	</update>

	<!-- 회원 탈퇴 -->
	<delete id="deleteUserAuth">
		delete from user_auth where USER_ID = #{userId}
	</delete>
	<delete id="deleteUserInfo">
		delete from user_info where USER_ID = #{userId}
	</delete>
	<delete id="delteUserCondition">
		delete from user_condition where USER_ID = #{userId}
	</delete>
	<delete id="deleteUserFavorite">
		delete from user_favorite where USER_ID = #{userId}
	</delete>
</mapper>
```

</div>
</details>

<br>

### 📃 view

<details>
<summary>Image</summary>
<div markdown="1">

### 회원 정보 페이지

<img width="70%" height="70%" alt="mypage-회원정보" src="https://github.com/chajajo/chajajo/assets/97944505/188ebb73-5643-4034-b368-74ef38ea85f6">

<br><br><br><br>

### 회원 수정 페이지

<img width="70%" height="70%" alt="mypage-회원수정" src="https://github.com/chajajo/chajajo/assets/97944505/893320c6-f970-4de7-8a77-47245f1e6182">

<br><br><br><br>

### 회원 탈퇴 페이지

<img width="70%" height="70%" alt="mypage-회원탈퇴" src="https://github.com/chajajo/chajajo/assets/97944505/a7ce4047-7484-466d-8e0d-1aed69238f73">

</div>
</details>

<br>

---

### ✔️ **나만의 보조금**
- 사용자 정보를 저장하고 이 정보를 통해 나만의 보조금 찾기 탭과 연동되어 데이터 전달
- 나이 미입력 시 경고 알림창 팝업

<br>

### 🔢 code
<details>
<summary>MyPageController.java</summary>
<div markdown="1">

```java
@Controller
@Log4j
@RequestMapping(value = "/mypage")
public class MyPageController {
	@Autowired
	MemberService memberservice;
	
	// 나만의 보조금 페이지 이동
	@RequestMapping(value = "mysubsidy", method = RequestMethod.GET)
	public void mysubsidyGET(Model model, Principal principal) {
		log.info(" 나만의 보조금 페이지 진입 성공");
		String userId = principal.getName();
		
		if (userId != null) {
			
			//UserConditionsVO
			model.addAttribute("userConditions", memberservice.getUserCondtions(userId));
		}
	}
}
```

</div>
</details> 

<details>
<summary>MemberServiceImpl.java</summary>
<div markdown="1">

```java
@Service
public class MemberServiceImpl implements MemberService {
	@Autowired
	MemberMapper mapper;

	//userCondition 가져오기
	@Override
	public UserConditionsVO getUserCondtions(String userId) {
		UserConditionsVO userCondtions = new UserConditionsVO();
		userCondtions = mapper.getUserConditions(userId);
		return userCondtions;
	}

	//userCondition 제작
	@Override
	public void setUserConditions(MemberVO member) {
		
		UserConditionsVO userCondition = new UserConditionsVO();
		
		userCondition.setUserId(member.getUserId());
		
		String birth = member.getBirth();
		
		int birthYear = Integer.valueOf(birth.substring(0, 4));
		int birthMonth = Integer.valueOf(birth.substring(5, 7));
		int birthDay = Integer.valueOf(birth.substring(8));
		
		
		userCondition.setAge(getAge(birthYear, birthMonth, birthDay));
		
		
		String gender = member.getGender();
		if (gender.equals("M")) {
			gender = "male";
		} else if (gender.equals("F")) {
			gender = "female";
		}
		
		userCondition.setGender(gender);
		
		mapper.insertUserConditions(userCondition);
		
	}
	

	private static int getAge(int birthYear, int birthMonth, int birthDay)
	 {
	         Calendar current = Calendar.getInstance();
	        
	         int currentYear  = current.get(Calendar.YEAR);
	         int currentMonth = current.get(Calendar.MONTH) + 1;
	         int currentDay   = current.get(Calendar.DAY_OF_MONTH);
	         
	         // 만 나이 구하기 2022-1995=27 (현재년-태어난년)
	         int age = currentYear - birthYear;
	         // 만약 생일이 지나지 않았으면 -1
	         if (birthMonth * 100 + birthDay > currentMonth * 100 + currentDay) 
	             age--;
	         // 5월 26일 생은 526
	         // 현재날짜 5월 25일은 525
	         // 두 수를 비교 했을 때 생일이 더 클 경우 생일이 지나지 않은 것이다.
	         return age;
	 }
}
```

</div>
</details>

<details>
<summary>mysubsidy.jsp</summary>
<div markdown="1">

```java
<script>
	$(document).ready(function() {
		
		$('#age').val("${userConditions.age}");
		
		if("${userConditions.gender}"==="male") {
			 $("#male").prop("checked", true);
		} else if ("${userConditions.gender}"==="female") {
			$("#female").prop("checked", true);
		}

<!-- 생략 -->

		$(".userConditions_button").click(function() {
			if (!$('#age').val()) {
				$('#age').focus();
				alert("나이는 필수 입력 사항입니다.");
				return false;
			}
			
			$("#conditions_form").attr("action", "/recommendation/userConditions");
			$("#conditions_form").submit();

		});
		
	});
</script>

<form id="conditions_form" method="post">
<div class="conditions">
	<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
	<div class="conditions_type">
		<label for="age">나이</label>
		<input type="number" class="age-text" id="age" name="age" value="0" required>
		<span class="condition-category">성별 :</span> 
		<input type="radio" id ="male" name="gender" value="male"> 
		<label for="male">남</label>
		<input type="radio" id ="female" name="gender" value="female"> 
		<label for="female">여</label>
	</div>

<!-- 생략 -->

</div>
</form>
```

</div>
</details>

<details>
<summary>Detail Code</summary>
<div markdown="1">

[주요 기능 소개(MySubsidy) Wiki]()

</div>
</details>

<br>

### 📃 View

<details>
<summary>Image</summary>
<div markdown="1">

### 나만의 보조금 페이지

<img width="70%" height="70%" alt="mypage-나만의 보조금" src="https://github.com/chajajo/chajajo/assets/97944505/a428b065-dadb-4c79-a79a-db4ca146dbff">

</div>
</details>

<br>

---

### ✔️ **즐겨찾기**
- 상세보기 페이지에서 받아온 즐겨찾기를 목록으로 구현
- 별모양 토글을 통해 자동으로 목록 생성 및 삭제

<br>

### 🔢 code
<details>
<summary>MyPageController.java</summary>
<div markdown="1">

```java
@Controller
@Log4j
@RequestMapping(value = "/mypage")
public class MyPageController {	
	@Autowired
	private ServiceService serviceservice;

	// 즐겨찾기 목록 페이지 이동
	@RequestMapping(value = "favoritelist", method = RequestMethod.GET)
	public void favoritelistGET(Model model, Principal principal) {
		 String userId = principal.getName();
		    List<ServiceVO> favoriteServices = serviceservice.getFavoritelist(userId);
		    model.addAttribute("stars", favoriteServices);
		}
}
```

</div>
</details> 


<details>
<summary>UserStarController.java</summary>
<div markdown="1">

```java
@Controller
@RequestMapping("/api/service/star")
public class UserStarController {
	@Autowired
	ServiceMapper mapper;

	@PostMapping("/add")
	public StarVO addStar(@RequestBody StarVO star) {
		mapper.addStar(star);
		return star;
	}

	@DeleteMapping("/delete")
	public String deleteStar(StarVO star) {
		mapper.deleteStar(star);
		return "OK";
	}
}

```

</div>
</details>

<details>
<summary>ServiceServiceImpl.java</summary>
<div markdown="1">

```java
@Log4j
@Service
public class ServiceServiceImpl implements ServiceService {

	@Autowired
	private ServiceMapper mapper;

	/* 즐겨찾기 목록 */
	@Override
	public ServiceDetailVO get(String no, Principal principal) {
		ServiceDetailVO service = mapper.read(no);
		if(principal != null) {
			List<String> stars = mapper.getStarsList(principal.getName());
			service.setMyStars(stars.contains(service.getServiceId()));
		}
		return service;
	}
	
	@Override
	public List<ServiceVO> getFavoritelist(String userId){
		return mapper.getFavoritelist(userId);
	}
}
```

</div>
</details>

<details>
<summary>ServiceMapper.xml</summary>
<div markdown="1">

```java
<mapper namespace="org.chajajo.mapper.ServiceMapper">
	<select id="read" resultType="ServiceDetailVO">
		select * from
		view_service_detail
		where service_id = #{no}
	</select>

	<!-- 즐겨찾기 구현 -->
	<select id="getStarsList" resultType="String">
		select service_id from user_favorite
		where user_id = #{userId}
	</select>
	
	<insert id="addStar">
		insert into user_favorite(service_id, user_id)
		values (#{serviceId}, #{userId})
	</insert>
	
	<delete id="deleteStar">
		delete from user_favorite
		where service_id= #{serviceId} and user_id = #{userId}
	</delete>
	
	<select id="getFavoritelist" resultType="ServiceVO">
    SELECT service_id, service_name, service_summary, apply_date
    FROM service_list
    WHERE service_id IN (
        SELECT service_id
        FROM user_favorite
        WHERE user_id = #{userId}
    )
</mapper>
</select>
```

</div>
</details>

<br>

### 📃 View

<details>
<summary>Image</summary>
<div markdown="1">

### 즐겨찾기 목록 페이지

<img width="70%" height="70%" alt="mypage-즐겨찾기 목록" src="https://github.com/chajajo/chajajo/assets/97944505/83458acf-6e85-472d-904c-15c7e11c4df3">

</div>
</details>

<br>

---

### ✔️ **문의하기**
- 문의글 CRUD 구현
- '문의하기' 탭을 통해 모든 사용자들의 문의 목록 생성
- '나의문의' 탭을 통해 현재 사용자의 문의 목록으로만 생성
- 문의글 작성은 summernote 구현

<br>

### 🔢 code
<details>
<summary>MyPageController.java</summary>
<div markdown="1">

```java
@Controller
@Log4j
@RequestMapping(value = "/mypage")
public class MyPageController {
	@Autowired
	MemberService memberservice;
	
	@Autowired
	private QnABoardService qnaservice;
	
	/* QnABoardController기능 추가 시작 */
	// 문의하기 페이지 이동
	@GetMapping("/list")
	public void listGET(@ModelAttribute("cri") QnACriteria cri, Model model) {
		log.info("list" + cri);

		model.addAttribute("list", qnaservice.getList(cri));
		
		int total = qnaservice.getTotal(cri);
		log.info("total: " + total);
		
		model.addAttribute("pageMaker", new QnAPageDTO(cri, total));//
	}
	
	//문의글쓰기
	@GetMapping("/register")
	public void register() {
		log.info("register");
	}

	@PostMapping("/register")
	public String register(@Valid @ModelAttribute("board") QnABoardVO qna, 
			Errors errors,
			RedirectAttributes rttr) throws Exception {
		
		if (errors.hasErrors()) {
			return "mypage/register";
		}
		
		qnaservice.register(qna);		
		rttr.addFlashAttribute("result", qna.getBno());
		
		return "redirect:/mypage/list";
	}

	//문의글 조회 수정
	@GetMapping({ "/get", "/modify" })
	public void get(@RequestParam("bno") Long bno, 
			@ModelAttribute("cri") QnACriteria cri,
			Model model) {
		log.info("/get or modify");
		model.addAttribute("qna", qnaservice.get(bno));
	}

	//문의글 수정
	@PostMapping("/modify")
	public String modify(QnABoardVO qna, RedirectAttributes rttr) {
		log.info("modify:" + qna);
		if (qnaservice.modify(qna)) {
			rttr.addFlashAttribute("result", "success");
		}
		return "redirect:/mypage/list";
	}
	
	//문의글 삭제
	@GetMapping("/remove")
	public String remove(@RequestParam("bno") Long bno, RedirectAttributes rttr)
	{
		log.info("remove..." + bno);
		if (qnaservice.remove(bno)) {
			rttr.addFlashAttribute("result", "success");
		}
		return "redirect:/mypage/list";
	}
	
	/* QnABoardController기능 추가 끝 */
	
	
	// 나의문의 페이지 이동
	@GetMapping("/mylist")
	public void mylistGET(Principal principal, @ModelAttribute("cri") QnACriteria cri, Model model) {
		log.info("mylist" + cri);
			String userId = principal.getName();
			cri.setUserId(userId);
			model.addAttribute("mylist", qnaservice.getListMy(cri));
			
			int total = qnaservice.getTotalMy(cri);
			log.info("total: " + total);
			
			model.addAttribute("pageMaker", new QnAPageDTO(cri, total));//
	}
	
	//나의 문의글 조회 수정
	@GetMapping({ "/myget"})
	public void myget(@RequestParam("bno") Long bno, 
			@ModelAttribute("cri") QnACriteria cri,
			Model model) {
		log.info("/myget");
		model.addAttribute("qna", qnaservice.myget(bno));
	}
}
```

</div>
</details> 


<details>
<summary>QnABoardServiceImpl.java</summary>
<div markdown="1">

```java
@Log4j
@Service
@AllArgsConstructor
public class QnABoardServiceImpl implements QnABoardService {
	@Autowired
	private QnABoardMapper mapper;
	
	@Override
	public void register(QnABoardVO qna) {
		log.info("register......" + qna);		
		mapper.insertSelectKey(qna);	
	}

	@Override
	public QnABoardVO get(Long bno) {
		log.info("get......" + bno);
		return mapper.read(bno);
	}
	
	@Override
	public QnABoardVO myget(Long bno) {
		log.info("myget......" + bno);
		return mapper.read(bno);
	}

	@Override
	public boolean modify(QnABoardVO qna) {
		log.info("modify......" + qna);
		return mapper.update(qna) == 1;
	}

	@Override
	public boolean remove(Long bno) {
		log.info("remove...." + bno);
		return mapper.delete(bno) == 1;
	}

	@Override
	public List<QnABoardVO> getList(QnACriteria cri) {
		log.info("get List with criteria: " + cri);
		return mapper.getListWithPaging(cri);
	}
	
	@Override
	public List<QnABoardVO> getListMy(QnACriteria cri) {
		log.info("get List with criteria: " + cri);
		return mapper.getListWithPagingMy(cri);
	}

	@Override
	public int getTotal(QnACriteria cri) {
		log.info("get total count");
		return mapper.getTotalCount(cri);
	}
	
	@Override
	public int getTotalMy(QnACriteria cri) {
		log.info("get total count");
		return mapper.getTotalCountMy(cri);
	}
}
```

</div>
</details>

<details>
<summary>QnABoardMapper.xml</summary>
<div markdown="1">

```java
<mapper namespace="org.chajajo.mapper.QnABoardMapper">

	<select id="getList" resultType="org.chajajo.domain.QnABoardVO">
		select * from qna_board
		order by
		bno desc
	</select>

	<insert id="insert">
		insert into qna_board (title, content, writer)
		values
		(#{title}, #{content}, #{writer})
	</insert>

	<insert id="insertSelectKey">
		insert into qna_board(title, content, writer)
		values (#{title}, #{content}, #{writer})

		<selectKey resultType="Long" keyProperty="bno"
			keyColumn="bno" order="AFTER">
			SELECT LAST_INSERT_ID()
		</selectKey>
	</insert>

	<select id="read" resultType="org.chajajo.domain.QnABoardVO">
		select * from qna_board where bno =
		#{bno}
	</select>

	<delete id="delete">
		delete from qna_board where bno = #{bno}
	</delete>

	<update id="update">
		update qna_board set
		title = #{title},
		content = #{content},
		writer = #{writer},
		update_date = now()
		where bno = #{bno}
	</update>

	<select id="getListWithPaging" resultType="org.chajajo.domain.QnABoardVO">	
		select bno, title, content, writer, reg_date, update_date
		from qna_board
		order by bno desc
		limit #{offset} , #{amount}
	</select>
	
	<select id="getListWithPagingMy" resultType="org.chajajo.domain.QnABoardVO">	
		select bno, title, content, writer, reg_date, update_date
		from qna_board
		where writer = #{userId}
		order by bno desc
		limit #{offset} , #{amount}
	</select>
	
	<select id="getTotalCount" resultType="int">
		select count(*) from qna_board;
	</select>
	
	<select id="getTotalCountMy" resultType="int">
		select count(*)
		from qna_board
		where writer = #{userId};
	</select>
	
</mapper>
```

</div>
</details>

<br>

### 📃 View

<details>
<summary>Image</summary>
<div markdown="1">

### 문의하기 페이지

<img width="70%" height="70%" alt="문의하기" src="https://github.com/chajajo/chajajo/assets/97944505/3ac1d175-533f-4358-a056-ac5b1fadfc74">

<br><br><br><br>

### 나의문의 페이지

<img width="70%" height="70%" alt="나의문의" src="https://github.com/chajajo/chajajo/assets/97944505/0521a36e-fda6-4780-a8b4-cc7a53c949d5">

</div>
</details>

<br>

---