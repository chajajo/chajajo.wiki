# ✅ Subsidy List

### ✔️ **전체보기**
- 보조금 전체 리스트 서비스 분야별 카테고리로 분류
- 카테고리 선택 전 조회수 순으로 리스트 정렬
- 키워드 검색으로 서비스 이름과 서비스 내용 모두 검색 가능

<br>

### ✔️ **상세보기**
- 보조금의 상세한 사항을 보여주고 별모양 토글로 즐겨찾기 구현

<br>


### 🔢 code
<details>
<summary>ServiceController.java</summary>
<div markdown="1">

```java
@Controller
@Log4j
@RequestMapping("/service")
public class ServiceController {
	@Autowired
	private ServiceService service;

	@GetMapping("/list")
	public void list(Model model, Criteria cri) {

		model.addAttribute("list", service.getListWithPaging(cri));
		int total = service.getTotal(cri);

		PageDTO pageMaker = new PageDTO(cri, total);
		model.addAttribute("pageMaker", pageMaker);
	}

	@GetMapping("/get")
	public void get(@RequestParam("no") String no, Model model, Principal principal) {
		model.addAttribute("service", service.get(no, principal));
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

	/* 게시판 목록 */
	@Override
	public List<ServiceVO> getList(Criteria cri) {

		return mapper.getList(cri);
	}

	/* 게시판 목록 (페이징 적용) */
	@Override
	public List<ServiceVO> getListWithPaging(Criteria cri) {

		return mapper.getListWithPaging(cri);
	}

	/* 게시판 총 갯수 */
	@Override
	public int getTotal(Criteria cri) {
		return mapper.getTotal(cri);
	}

	@Override
	public List<ServiceVO> getMostViewed(int count) {
		return mapper.getMostViewed(count);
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

	<!-- 게시물 목록 (페이징) -->
	<select id="getListWithPaging" resultType="ServiceVO">
		select service_id, service_name,
		service_summary, apply_date from service_list
		<if test="keyword != null">
			where service_name like concat('%', #{keyword}, '%') or
			service_summary like concat('%', #{keyword}, '%') or
			service_field like concat('%', #{keyword}, '%')
		</if>
		limit #{offset},
		#{amount}
	</select>


	<select id="getTotal" resultType="int">
		select count(*) from service_list
		<if test="keyword != null">
			where service_name like concat('%', #{keyword}, '%') or
			service_summary like concat('%', #{keyword}, '%') or
			service_field like concat('%', #{keyword}, '%')
		</if>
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

### 전체보기 페이지 1

<img width="70%" height="70%" alt="전체보기 1" src="https://github.com/chajajo/chajajo/assets/97944505/d76b4316-01f6-44e9-9309-00086d3a899e">

<br><br><br><br>

### 전체보기 페이지 2

<img width="60%" height="60%" alt="전체보기 2" src="https://github.com/chajajo/chajajo/assets/97944505/cc52e200-0b05-45ed-a7c9-48262b8ac4ad">

<br><br><br><br>

### 상세보기 페이지

<img width="70%" height="70%" alt="상세보기" src="https://github.com/chajajo/chajajo/assets/97944505/5269b2ba-3d80-4eb8-bfdf-e849cf79fe11">


</div>
</details>

<br>

---