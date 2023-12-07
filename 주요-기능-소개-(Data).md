# ✅ Date Update

### ✔️ **데이터 최신화**
- Scheduler를 사용하여 주기적으로 크롤링
- JSON 파싱을 통해 Object로 변환하여 DB에 저장

<br>

### 🔢 code
<details>
<summary>ScheduleConfig.java</summary>
<div markdown="1">

```java
@Configuration
@EnableScheduling
public class ScheduleConfig {

	@Autowired 
	OpenApiService OpenApiService;
	
	//DB table 내용 초기화
	//매 주 수요일 00:00:00
	//@Scheduled(cron = "0 0 0 * * 3")
	public void autoCleanDB() {
		OpenApiService.cleanDB();
	}
	
	//insert serviceList table
	//매 주 수요일 00:01:00
	//@Scheduled(cron = "0 1 0 * * 3")
	public void autoListInsert() {
		
		//전체 보조금 개수
		int totalCount = 0;
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToListDB(totalCount, "insert");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	
	//insert serviceDetail table
	//매 주 수요일 00:06:00
	//@Scheduled(cron = "0 5 0 * * 3")
	public void autoDetailInsert() {
		int totalCount = 0;
		
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToDetailDB(totalCount, "insert");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	//insert supportCondtions table
	//매 주 수요일 00:06:00
	//@Scheduled(cron = "0 9 0 * * 3")
	public void autoConditonsInsert() {
		int totalCount = 0;
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToConditionsDB(totalCount, "insert");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	
	//update supportCondtions
	//매일 00:00:00 (수요일 제외)
	//@Scheduled(cron = "0 0 0 * * 0,1,2,4,5,6")
	public void autoConditonsUpdate() {
		int totalCount = 0;
		
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToConditionsDB(totalCount, "update");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	//update serviceDetail
	//매일 00:05:00 (수요일 제외)
	//@Scheduled(cron = "0 5 0 * * 0,1,2,4,5,6")
	public void autoDetailUpdate() {
		int totalCount = 0;
		
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToDetailDB(totalCount, "update");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	//update serviceList
	//매일 00:10:00 (수요일 제외)
	//@Scheduled(cron = "0 10 0 * * 0,1,2,4,5,6")
	public void autoListUpdate() {
		int totalCount = 0;
		
		totalCount = OpenApiService.totalCount();
		
		try {
			OpenApiService.openApiToListDB(totalCount, "update");
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}
```

</div>
</details> 


<details>
<summary>OpenApiServiceImpl.java</summary>
<div markdown="1">

```java
@PropertySource("classpath:application.properties")
@AllArgsConstructor
@NoArgsConstructor
@Service
public class OpenApiServiceImpl implements OpenApiService {

	@Autowired
	private OpenApiMapper mapper;
	
	//open api 키
	@Value("${openApi.serviceKey}")
	private String serviceKey;
	
	//DB table 초기화
	@Override
	public void cleanDB() {
		mapper.truncateConditions();
		mapper.truncateDetail();
		mapper.deleteList();
	}
	
	// api의 총 개수 측정
	@Override
	public int totalCount() {
		int totalCount =0;
		String result ="";
		// 페이지
		String page = "1";
		// 페이지당 개수
		String perPage = "1";
		// api 종류
		String apiType = "gov24/v3/serviceList";

		try {
			// api를 json형식으로 받아오기
			result = callApiToJson(page, perPage, apiType);

			JSONParser jsonParser = new JSONParser();
			JSONObject jsonObject = (JSONObject) jsonParser.parse(result);
			totalCount = Integer.parseInt((String.valueOf(jsonObject.get("totalCount"))));

		} catch (Exception e) {
			e.printStackTrace();
		}

		return totalCount;
	}
	
	//serviceList를  case에 따라 insert 또는 update 한다
	@Override
	public void openApiToListDB(int totalCount, String Case) throws Exception {
		
		String result = "";
		// 페이지
		String page = "";
		// 페이지당 개수
		String perPage = "1000";
		// api 종류
		String apiType = "gov24/v3/serviceList";

		for (int pageInt = 1; pageInt <= ((totalCount / 1000) + 1); pageInt++) {

			page = "" + pageInt;

			// api를 json형식으로 받아오기
			result = callApiToJson(page, perPage, apiType);

			// json형식을 DTO로 변환
			JSONArray infoArr = JsonToDTO(result);

			for (int i = 0; i < infoArr.size(); i++) {

				JSONObject tmp = (JSONObject) infoArr.get(i);

				ServiceListDTO serviceListObj = new ServiceListDTO((String) tmp.get("서비스ID"), (String) tmp.get("서비스명"),
						(String) tmp.get("서비스목적요약"), (String) tmp.get("신청방법"), (String) tmp.get("신청기한"),
						(String) tmp.get("소관기관코드"), (String) tmp.get("부서명"), (Long) tmp.get("조회수"),
						(String) tmp.get("소관기관유형"), (String) tmp.get("사용자구분"), (String) tmp.get("서비스분야"),
						(String) tmp.get("전화문의"));
				
				if (Case == "insert") {
					mapper.insertList(serviceListObj);
				} else if (Case == "update") {
					mapper.updateList(serviceListObj);
				}
			}

		}
	}

	//serviceDetail를  case에 따라 insert 또는 update 한다
	@Override
	public void openApiToDetailDB(int totalCount, String Case) throws Exception {
	
		String result = "";
		// 페이지
		String page = "";
		// 페이지당 개수
		String perPage = "1000";
		// api 종류
		String apiType = "gov24/v3/serviceDetail";

		for (int pageInt = 1; pageInt <= ((totalCount / 1000) + 1); pageInt++) {

			page = "" + pageInt;

			// api를 json형식으로 받아오기
			result = callApiToJson(page, perPage, apiType);
			// json형식을 DTO로 변환
			JSONArray infoArr = JsonToDTO(result);

			
			for (int i = 0; i < infoArr.size(); i++) {

				JSONObject tmp = (JSONObject) infoArr.get(i);
				
				ServiceDetailDTO serviceDetailObj = new ServiceDetailDTO((String) tmp.get("서비스ID"),
						(String) tmp.get("지원유형"), (String) tmp.get("서비스명"), (String) tmp.get("서비스목적"),
						(String) tmp.get("신청기한"), (String) tmp.get("지원대상"), (String) tmp.get("선정기준"),
						(String) tmp.get("지원내용"), (String) tmp.get("신청방법"), (String) tmp.get("구비서류"),
						(String) tmp.get("접수기관명"), (String) tmp.get("문의처"), (String) tmp.get("온라인신청사이트URL"),
						(String) tmp.get("수정일시"), (String) tmp.get("소관기관명"), (String) tmp.get("법령"));
				

				if (Case == "insert") {
					mapper.insertDetail(serviceDetailObj);
				} else if (Case == "update") {
					mapper.updateDetail(serviceDetailObj);
				}
			}
		}

	}

	//supportConditions을  case에 따라 insert 또는 update 한다
	@Override
	public void openApiToConditionsDB(int totalCount, String Case) throws Exception {

		String result = "";
		// 페이지
		String page = "";
		// 페이지당 개수
		String perPage = "1000";
		// api 종류
		String apiType = "gov24/v3/supportConditions";

		for (int pageInt = 1; pageInt <= ((totalCount / 1000) + 1); pageInt++) {

			page = "" + pageInt;

			// api를 json형식으로 받아오기
			result = callApiToJson(page, perPage, apiType);
			
			// json형식을 DTO로 변환
			JSONArray infoArr = JsonToDTO(result);

			for (int i = 0; i < infoArr.size(); i++) {

				JSONObject tmp = (JSONObject) infoArr.get(i);

				SupportConditionsDTO supportConditionsObj = new SupportConditionsDTO((String) tmp.get("서비스ID"),
						(String) tmp.get("JA0101"), (String) tmp.get("JA0102"), (Long) tmp.get("JA0110"),
						(Long) tmp.get("JA0111"), (String) tmp.get("JA0201"), (String) tmp.get("JA0202"),
						(String) tmp.get("JA0203"), (String) tmp.get("JA0204"), (String) tmp.get("JA0205"),
						(String) tmp.get("JA0301"), (String) tmp.get("JA0302"), (String) tmp.get("JA0303"),
						(String) tmp.get("JA0313"), (String) tmp.get("JA0314"), (String) tmp.get("JA0315"),
						(String) tmp.get("JA0316"), (String) tmp.get("JA0317"), (String) tmp.get("JA0318"),
						(String) tmp.get("JA0319"), (String) tmp.get("JA0320"), (String) tmp.get("JA0322"),
						(String) tmp.get("JA0326"), (String) tmp.get("JA0327"), (String) tmp.get("JA0401"),
						(String) tmp.get("JA0402"), (String) tmp.get("JA0403"), (String) tmp.get("JA0404"),
						(String) tmp.get("JA0410"), (String) tmp.get("JA0411"), (String) tmp.get("JA0412"),
						(String) tmp.get("JA0413"), (String) tmp.get("JA0414"), (String) tmp.get("JA1101"),
						(String) tmp.get("JA1102"), (String) tmp.get("JA1103"), (String) tmp.get("JA1201"),
						(String) tmp.get("JA1202"), (String) tmp.get("JA1299"), (String) tmp.get("JA2101"),
						(String) tmp.get("JA2102"), (String) tmp.get("JA2103"), (String) tmp.get("JA2201"),
						(String) tmp.get("JA2202"), (String) tmp.get("JA2203"), (String) tmp.get("JA2299"),
						(String) tmp.get("JA0328"), (String) tmp.get("JA0329"), (String) tmp.get("JA0330"),
						(String) tmp.get("서비스명"));

				if (Case == "insert") {
					mapper.insertConditions(supportConditionsObj);
				} else if (Case == "update") {
					mapper.updateConditions(supportConditionsObj);
				}

			}
		}
	}
	
	// json형식을 DTO로 변환
	private JSONArray JsonToDTO(String result) throws Exception {

		JSONParser jsonParser = new JSONParser();
		JSONObject jsonObject = (JSONObject) jsonParser.parse(result);
		JSONArray infoArr = (JSONArray) jsonObject.get("data");

		return infoArr;
	}


	// api를 json형식으로 가져오기
	//page: 해당 페이지, perPage: 페이지 마다 개수, apiType: api타입
	private String callApiToJson(String page, String perPage, String apiType) throws Exception {
		String result = "";

		URL url = new URL("https://api.odcloud.kr/api/" + apiType + "?page=" + page + "&perPage=" + perPage
				+ "&serviceKey=" + serviceKey);

		HttpURLConnection urlConnection = (HttpURLConnection) url.openConnection();
		urlConnection.setRequestMethod("GET");
		urlConnection.setRequestProperty("Content-type", "application/json");

		BufferedReader bf;
		bf = new BufferedReader(new InputStreamReader(urlConnection.getInputStream(), "UTF-8"));
		result = bf.readLine();

		return result;
	}
	
}
```

</div>
</details>

<details>
<summary>OpenApiMapper.xml</summary>
<div markdown="1">

```java
<mapper namespace="org.chajajo.mapper.OpenApiMapper">

	<insert id="insertList" parameterType="ServiceListDTO">
		INSERT service_list (SERVICE_ID, SERVICE_NAME, SERVICE_SUMMARY, APPLY_METHOD, APPLY_DATE, AGENCY_CODE, DEPT_NAME, VIEWS, AGENCY_TYPE, USER_CRITERA, SERVICE_FIELD, PHONE) 
		VALUES (#{serviceId}, #{serviceName}, #{serviceSummary}, #{applyMethod}, #{applyDate}, #{agencyCode}, #{deptName}, #{views}, #{agencyType}, #{userCriteria}, #{serviceField}, #{phone})	
	</insert>
	
	
	<insert id="insertDetail" parameterType="ServiceDetailDTO">
		INSERT service_detail (SERVICE_ID, SUPPORT_TYPE, SERVICE_NAME, SERVICE_PURPOSE, APPLY_DATE, SUPPORT_TARGET, SELECTION_CRITERIA, APP_CONTENTS, APPLY_METHOD, DOCUMENT, RECEPTION, CONTACT, APP_URL, MODIFY_DATE, AGENCY_NAME, STATUTE) 
		VALUES (#{serviceId}, #{supportType}, #{serviceName}, #{servicePurpose}, #{applyDate}, #{supportTarget}, #{selectionCriteria}, #{appContents}, #{applyMethod}, #{document}, #{reception}, #{contact}, #{appUrl}, #{modifyDate}, #{agencyName}, #{statute})	
	</insert>
	
	
	
	<insert id="insertConditions" parameterType="SupportConditionsDTO">
		INSERT support_conditions (SERVICE_ID, MALE, FEMALE, AGE_START, AGE_END, INCOME_0_50, INCOME_51_75, INCOME_76_100, INCOME_101_200, INCOME_OVER_200, NO_BABY, PREGNANT, BIRTH_ADOPT, FARM_WORKER, FISH_WORKER, LIVESTOCK_WORKER, FOREST_WORKER, ELEMENTARY, MI_STDNT, HI_STDNT, GR_STDNT, NOT_APLCB, WORKER, NON_WORKER, MLTCL_FMLY, NORTH_DFT, SP_GC_FMLY, SNG_FMLY, NONE_APPLY, MLT_CHLD, HOMELESS, NEW_TRNSF, EX_FMLY, SOON_BSNS, IN_BSNS, NON_BSNS, FOOD_BSNS, MNF_BSNS, ETC_BSNS, SMALL_COP, SOCIAL_COP, FACILITY, MNF_COP, FFF_COP, ICT_COP, ETC_COP, DISABLED_PERSON, NATIONAL_VETERANS, SICK_PERSON, SERVICE_NAME) 
		VALUES (#{serviceId}, #{male}, #{female}, #{ageStart}, #{ageEnd}, #{income_0_50}, #{income_51_75}, #{income_76_100}, #{income_101_200}, #{incomeOver_200}, #{noBaby}, #{pregnant}, #{birthAdopt}, #{farmWorker}, #{fishWorker}, #{livestockWorker}, #{forestWorker}, #{elementary}, #{miStdnt}, #{hiStdnt}, #{grStdnt}, #{notAplcb}, #{worker}, #{nonWorker}, #{mltclFmly}, #{northDft}, #{spGcFmly}, #{sngFmly}, #{noneApply}, #{mltChld}, #{homeless}, #{newTrnsf}, #{exFmly}, #{soonBsns}, #{inBsns}, #{nonBsns}, #{foodBsns}, #{mnfBsns}, #{etcBsns}, #{smallCop}, #{socialCop}, #{facility}, #{mnfCop}, #{fffCop}, #{ictCop}, #{etcCop}, #{disabledPerson}, #{nationslVeterans}, #{sickPerson}, #{serviceName})	
	</insert>


	<update id="updateList" parameterType="ServiceListDTO">
		UPDATE service_list 
		SET SERVICE_NAME=#{serviceName}, SERVICE_SUMMARY=#{serviceSummary}, APPLY_METHOD=#{applyMethod}, 
			APPLY_DATE=#{applyDate}, AGENCY_CODE=#{agencyCode}, DEPT_NAME=#{deptName}, 
			VIEWS=#{views}, AGENCY_TYPE=#{agencyType}, USER_CRITERA=#{userCriteria}, 
			SERVICE_FIELD=#{serviceField}, PHONE=#{phone}
		WHERE SERVICE_NAME = #{serviceId}
	</update>
	
	<update id="updateDetail" parameterType="ServiceDetailDTO">
		UPDATE service_detail 
		SET SUPPORT_TYPE=#{supportType}, SERVICE_NAME=#{serviceName}, SERVICE_PURPOSE=#{servicePurpose},
			APPLY_DATE=#{applyDate}, SUPPORT_TARGET=#{supportTarget}, SELECTION_CRITERIA=#{selectionCriteria},
			APP_CONTENTS=#{appContents}, APPLY_METHOD=#{applyMethod}, DOCUMENT=#{document},
			RECEPTION=#{reception}, CONTACT=#{contact}, APP_URL=#{appUrl},
			MODIFY_DATE=#{modifyDate}, AGENCY_NAME=#{agencyName}, STATUTE=#{statute}
		WHERE SERVICE_NAME = #{serviceId}
	</update>
	
	<update id="updateConditions" parameterType="SupportConditionsDTO">
		UPDATE support_conditions 
		SET MALE=#{male}, FEMALE=#{female}, AGE_START=#{ageStart}, AGE_END=#{ageEnd}, 
			INCOME_0_50=#{income_0_50}, INCOME_51_75=#{income_51_75}, INCOME_76_100=#{income_76_100}, 
			INCOME_101_200=#{income_101_200}, INCOME_OVER_200=#{incomeOver_200}, NO_BABY=#{noBaby}, 
			PREGNANT=#{pregnant}, BIRTH_ADOPT=#{birthAdopt}, FARM_WORKER=#{farmWorker}, FISH_WORKER=#{fishWorker}, 
			LIVESTOCK_WORKER=#{livestockWorker}, FOREST_WORKER=#{forestWorker}, ELEMENTARY=#{elementary}, MI_STDNT=#{miStdnt},
			HI_STDNT=#{hiStdnt}, GR_STDNT=#{grStdnt}, NOT_APLCB=#{notAplcb}, WORKER=#{worker}, NON_WORKER=#{nonWorker},
			MLTCL_FMLY=#{mltclFmly}, NORTH_DFT=#{northDft}, SP_GC_FMLY=#{spGcFmly}, SNG_FMLY=#{sngFmly}, NONE_APPLY=#{noneApply},
			MLT_CHLD=#{mltChld}, HOMELESS=#{homeless}, NEW_TRNSF=#{newTrnsf}, EX_FMLY=#{exFmly}, SOON_BSNS=#{soonBsns},
			IN_BSNS=#{inBsns}, NON_BSNS=#{nonBsns}, FOOD_BSNS=#{foodBsns}, MNF_BSNS=#{mnfBsns}, ETC_BSNS=#{etcBsns},
			SMALL_COP=#{smallCop}, SOCIAL_COP=#{socialCop}, FACILITY=#{facility}, MNF_COP=#{mnfCop}, FFF_COP=#{fffCop},
			ICT_COP=#{ictCop}, ETC_COP=#{etcCop}, DISABLED_PERSON=#{disabledPerson}, NATIONAL_VETERANS=#{nationslVeterans},
			SICK_PERSON=#{sickPerson}, SERVICE_NAME=#{serviceName}
		WHERE SERVICE_NAME = #{serviceId}
	</update>
	
	<delete id="truncateList">
		DELETE FROM service_list
	</delete>
	
	<delete id="truncateDetail">
		TRUNCATE TABLE service_detail
	</delete>
	
	<delete id="truncateConditions">
		TRUNCATE TABLE support_conditions
	</delete>
</mapper>
```

</div>
</details>

<br>

---