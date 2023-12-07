# ✅ Login

### ✔️ **회원가입**
- 회원가입 시 Srping Security를 사용하여 비밀번호를 암호화 하고 유효성 검사를 통해 필수 입력란 구현
- ID 및 Email 중복 검사를 통해 데이터가 중복 방지
- DB에 ID와 PW 저장

<br>

### ✔️ **로그인/로그아웃**
- 로그인 시 DB에 암호화된 비밀번호와 사용자가 작성한 비밀번호를 대조하여 ID와 PW가 일치하면 로그인 허용
- 로그인 성공 시 세션 생성 및 메인 페이지 이동

<br>

### 🔢 code
<details>
<summary>SecurityController.java</summary>
<div markdown="1">

```java
@Controller
@RequestMapping(value = "/member")
public class SecurityController {
        @Autowired
	MemberService service;

	@GetMapping("/signup")
	public void signup(@ModelAttribute("member") MemberVO member) {
	}

	@PostMapping("/signup")
	public String signup(@Valid @ModelAttribute("member") MemberVO member, Errors errors) throws IOException {

		if (errors.hasErrors()) {
			return "member/signup";
		}

		// DB 저장
		service.register(member);
		service.setUserConditions(member);

		return "redirect:/";
	}

	@GetMapping("/login")
	public void login() {
		log.info("login page");
	}


	/* 아이디 중복 검사 */
	@RequestMapping(value = "/userIdChk", method = RequestMethod.POST)
	@ResponseBody
	public String checkUserId(String userId) throws Exception {

		log.info("userIdChk() 진입");

		int result = service.userIdChk(userId);

		log.info("결과값 = " + result);

		if (result != 0) {
			return "fail"; // 중복 아이디가 존재
		} else {
			return "success"; // 중복 아이디 x
		}

	} // memberIdChkPOST() 종료

	/* 메인페이지 로그아웃 */
	@RequestMapping(value = "logout", method = RequestMethod.GET)
	public String logoutMainGET(HttpServletRequest request) throws Exception {

		log.info("logoutMainGET메서드 진입");

		HttpSession session = request.getSession();

		session.invalidate();

		return "redirect:/";

	}

	/* 메일 중복 검사 */
	@RequestMapping(value = "/emailChk", method = RequestMethod.POST)
	@ResponseBody
	public String EmailChkPOST(String email) throws Exception {

		log.info("emailChk() 진입");

		int result = service.emailCheck(email);

		log.info("결과값 = " + result);

		if (result != 0) {
			return "fail"; // 중복 아이디가 존재
		} else {
			return "success"; // 중복 아이디 x
		}

	} // emailChkPOST() 종료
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

	@Override
	public MemberVO get(String userId) {
		return mapper.read(userId);
	}

	@Override
	public MemberVO login(MemberVO member) {
		return mapper.memberLogin(member);
	}

	//메일 중복 검사
	@Override
	public int emailCheck(String userId) throws Exception {		
		return mapper.emailCheck(userId);
	}


	// 아이디 중복 검사
	@Override
	public int userIdChk(String userId) throws Exception {
		return mapper.userIdChk(userId);
	}

	@Override
	public void register(MemberVO member) throws IOException {

		// 1. 비밀번호 암호화
		String encPassword = pwEncoder.encode(member.getPassword());
		member.setPassword(encPassword);

		// 2. user_info에 저장
		mapper.insert(member);

		AuthVO auth = new AuthVO(member.getUserId(), "ROLE_USER");
		mapper.insertAuth(auth);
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
	<resultMap id="authMap" type="org.chajajo.domain.AuthVO">
		<result property="userId" column="USER_ID" />
		<result property="auth" column="AUTH" />
	</resultMap>

	<insert id="signUp">
		insert into user_info(USER_ID, PASSWORD, EMAIL,
		PHONE, BIRTH, GENDER)
		values(#{userId}, #{password}, #{email},
		#{phone}, #{birth},#{gender} )
	</insert>
	
		<!-- 메일 중복검사 -->
	<select id="emailCheck" resultType="int">

		select count(*) from user_info
		where EMAIL = #{email}

	</select>
	<resultMap id="memberMap" type="org.chajajo.domain.MemberVO">
		<id property="userId" column="USER_ID" />
		<result property="userId" column="USER_ID" />
		<result property="password" column="PASSWORD" />
		<result property="email" column="EMAIL" />
		<result property="phone" column="PHONE" />
		<result property="birth" column="BIRTH" />
		<result property="gender" column="GENDER" />
		<collection property="authList" resultMap="authMap" />
	</resultMap>

	<!-- 로그인 -->
	<select id="memberLogin"
		resultType="org.chajajo.domain.MemberVO">
		select *
		from user_info
		where USER_ID = #{userId} and
		PASSWORD = #{password}
	</select>

	<select id="read" resultMap="memberMap">
		select m.USER_ID, PASSWORD, EMAIL,
		PHONE, BIRTH, GENDER, AUTH
		from user_info m left outer join user_auth a
		on m.USER_ID = a.USER_ID
		where m.USER_ID = #{userId}
	</select>

	<!-- 아이디 중복검사 -->
	<select id="userIdChk" resultType="int">
		select count(*) from
		user_info
		where USER_ID = #{userId}
	</select>

	<insert id="insert">
		insert into user_info(USER_ID, PASSWORD, EMAIL,
		PHONE, BIRTH, GENDER)
		values(#{userId}, #{password}, #{email},
		#{phone}, #{birth}, #{gender})
	</insert>

	<insert id="insertAuth">
		insert into user_auth(USER_ID, AUTH)
		values(#{userId}, #{auth})
	</insert>
</mapper>
```

</div>
</details>

<br>

### 📃 View

<details>
<summary>Image</summary>
<div markdown="1">

### 로그인 페이지

<img width="70%" height="70%" alt="로그인" src="https://github.com/chajajo/chajajo/assets/97944505/e6b27868-0013-4bd3-be06-88a0c2e7533b">

<br><br><br><br>

### 회원가입 페이지

<img width="70%" height="70%" alt="회원가입" src="https://github.com/chajajo/chajajo/assets/97944505/31383948-edb5-4d58-8e48-5d7f450659c8">

</div>
</details>

<br>

---