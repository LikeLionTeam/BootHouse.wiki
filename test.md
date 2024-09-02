<h1>1-1. 테스트 시나리오 작성</h1>
<p>어떤 방식으로 테스트를 할것인지, 개요부터 작성해보도록 하겠습니다.</p>
<h3>CourseController에서의 성능개선 필요성</h3>
<ul>
<li>
<p>CourseController의 /bootcamps/camps url에서, findCoursesByFilters()는 criteria api를 통해 동적쿼리를 작성했다. 이때, N+1문제 방지를 위해 fetch join을 사용해 성능개선을 시도했다.</p>
<p><a href="https://velog.io/@minjiki2/%EB%B6%80%ED%8A%B8%ED%95%98%EC%9A%B0%EC%8A%A4-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94">https://velog.io/@minjiki2/부트하우스-조회-성능-최적화</a></p>
</li>
<li>
<p>그러다, 정렬기능에서 에러가 발생했다.</p>
<p>정렬기능중, “shortDuration”과 “longDuration” 관련되어 정렬을 할 때, “postgresql에서는 order by절에 명시된 칼럼 또한 반드시 select칼럼에 명시되어야 한다”는 규칙을 어겨 계속 다음과 같은 에러가 발생했다.</p>
<p><code>org.postgresql.util.PSQLException: ERROR: for SELECT DISTINCT, ORDER BY expressions must appear in select list</code></p>
<ul>
<li>
<p>관련코드</p>
<pre><code class="language-java">// 1. CourseController 일부
    // 모집중인 캠프 조회
    @GetMapping(&quot;/boothouse/camps&quot;)
    public String getOpenCourses(
            Model model,
            @RequestParam(required = false, name = &quot;categories&quot;) Long categoryId,
            @ModelAttribute CourseFilter courseFilter,
            @RequestParam(required = false, name = &quot;sort&quot;) String sort,
            @RequestParam(required = false, name = &quot;search&quot;) String search,
            @RequestParam(defaultValue = &quot;0&quot;) int page,
            @RequestParam(defaultValue = &quot;10&quot;) int size){

        List&lt;Category&gt; categories = categoryService.findAll();

        Pageable pageable = PageRequest.of(page, size);

        // 모집중인 코스를 기준으로 필터링 (모집중 고려 O, 카테고리 고려 전, 필터링 기준 고려 O)
        Page&lt;Course&gt; coursePage = courseService.findCoursesByFilters(categoryId, courseFilter, sort, search, pageable);

        // 도메인을 dto로 변환
        List&lt;CourseDto&gt; courseDtos = coursePage.getContent().stream()
                .map(course -&gt; new CourseDto(course))
                .collect(Collectors.toList());

        // 카테고리 조건 추가 (모집중 고려 O, 카테고리 고려 O, 필터링 기준 고려 O)
        if (categoryId != null){
            Category category = categoryService.findById(categoryId);
            List&lt;SubCourse&gt; subCourseList = subCourseService.findSubCourseByCategoryId(categoryId);

            // 선택된 Category와 그에 맞는 SubCourse 모델에 추가
            model.addAttribute(&quot;selectedCategory&quot;, category);
            model.addAttribute(&quot;subCourseList&quot;, subCourseList);
        }

        model.addAttribute(&quot;courses&quot;, courseDtos);
        model.addAttribute(&quot;count&quot;, coursePage.getTotalElements()); // 총 코스 개수
        model.addAttribute(&quot;categories&quot;, categories);

        model.addAttribute(&quot;totalPages&quot;, coursePage.getTotalPages()); // 총 페이지수
        model.addAttribute(&quot;currentPage&quot;, page); // 현재 페이지
        model.addAttribute(&quot;size&quot;, size); // 페이지 사이즈

        return &quot;course/courseList&quot;;
    }

// 2. findCoursesByFilter()메서드 구현부
    // 필터조건에 맞는 코스 리스트 반환
    @Override
    public Page&lt;Course&gt; findCoursesByFilters(Long categoryId, CourseFilter courseFilter,
                                             String sort, String search,
                                             Pageable pageable) {
        Specification&lt;CourseEntity&gt; specification = CourseSpecification.filterCourses(categoryId, courseFilter, sort, search);

        // Fetch join을 포함한 실제 쿼리
        Page&lt;CourseEntity&gt; courseEntityPage = courseJpaRepository.findAll(specification, pageable);

        return courseEntityPage.map(CourseConverter::toCourse);
    }

// 3. CourseSpecification.filterCourses 구현부
public class CourseSpecification {
    public static Specification&lt;CourseEntity&gt; filterCourses(
            Long categoryId,
            CourseFilter courseFilter,
            String sort,
            String search
    ) {
        return (root, query, criteriaBuilder) -&gt; {

            // query.getResultType()을 통해 현재 쿼리가 count 쿼리인지 확인
            if (CourseEntity.class.equals(query.getResultType())) { // count 쿼리가 아닐 때만 fetch join 적용
                // root.fetch()로 필요한 조인데이터
                root.fetch(&quot;bootcampEntity&quot;, JoinType.LEFT);
                root.fetch(&quot;categoryEntity&quot;, JoinType.LEFT);
                root.fetch(&quot;subCourseEntity&quot;, JoinType.LEFT);
                query.distinct(true);
            }

            List&lt;Predicate&gt; predicates = new ArrayList&lt;&gt;();

            // 모집중 필터
            predicates.add(criteriaBuilder.greaterThan(root.get(&quot;closingDate&quot;), LocalDateTime.now()));

            // 카테고리 필터
            if (categoryId != null) {
                predicates.add(criteriaBuilder.equal(root.get(&quot;categoryEntity&quot;).get(&quot;id&quot;), categoryId));
            }

            // 온라인/오프라인 필터
            String onlineOffline = courseFilter.getOnlineOffline();
            if (onlineOffline != null) {
                boolean isOnline = &quot;online&quot;.equalsIgnoreCase(onlineOffline);
                predicates.add(criteriaBuilder.equal(root.get(&quot;onlineOffline&quot;), isOnline));
            }

            // 지역 필터
            String location = mapLocation(courseFilter.getLocation());
            if (location != null) {
                predicates.add(criteriaBuilder.equal(root.get(&quot;location&quot;), location));
            }

            // 비용 필터
            String cost = courseFilter.getCost();
            if (cost != null) {
                if (&quot;free&quot;.equalsIgnoreCase(cost)) {
                    predicates.add(criteriaBuilder.equal(root.get(&quot;tuitionType&quot;), &quot;무료&quot;));
                } else if (&quot;paid&quot;.equalsIgnoreCase(cost)) {
                    predicates.add(criteriaBuilder.notEqual(root.get(&quot;tuitionType&quot;), &quot;무료&quot;));
                }
            }

            // 참여 시간 필터
            String participationTime = courseFilter.getParticipationTime();
            if (participationTime != null) {
                boolean isFullTime = &quot;full-time&quot;.equalsIgnoreCase(participationTime);
                predicates.add(criteriaBuilder.equal(root.get(&quot;participationTime&quot;),
                        isFullTime ? ParticipationTime.FULL_TIME.getDatabaseName() : ParticipationTime.PART_TIME.getDatabaseName()));
            }

            // 선발 절차 필터
            String selectionProcedure = courseFilter.getSelectionProcedure();
            if (selectionProcedure != null) {
                boolean isCodingTestExempt = true;
                if (&quot;easy&quot;.equalsIgnoreCase(selectionProcedure)) {
                    isCodingTestExempt = false;
                }
                predicates.add(criteriaBuilder.equal(root.get(&quot;codingTestExempt&quot;), isCodingTestExempt));
            }

            // subCourse 필터
            Long subCourseId = courseFilter.getSubCourse();
            if (subCourseId != null) {
                predicates.add(criteriaBuilder.equal(root.get(&quot;subCourseEntity&quot;).get(&quot;id&quot;), subCourseId));
            }

            // 검색어 필터
            if (search != null) {
                predicates.add(criteriaBuilder.like(root.get(&quot;name&quot;), &quot;%&quot; + search + &quot;%&quot;));
            }

            // 정렬 조건 추가
            if (sort != null) {
                switch (sort) {
                    case &quot;deadline&quot;:
                        query.orderBy(criteriaBuilder.asc(root.get(&quot;closingDate&quot;)));
                        break;
                    case &quot;startDate&quot;:
                        query.orderBy(criteriaBuilder.asc(root.get(&quot;startDate&quot;)));
                        break;
                    case &quot;lowCost&quot;:
                        query.orderBy(criteriaBuilder.asc(root.get(&quot;tuitionType&quot;)));
                        break;
                    case &quot;highCost&quot;:
                        query.orderBy(criteriaBuilder.desc(root.get(&quot;tuitionType&quot;)));
                        break;
                    case &quot;shortDuration&quot;:
                        query.orderBy(
                                criteriaBuilder.asc(criteriaBuilder.diff(root.get(&quot;endDate&quot;), root.get(&quot;startDate&quot;)))
                        );
                        break;
                    case &quot;longDuration&quot;:
                        query.orderBy(criteriaBuilder.desc(criteriaBuilder.diff(root.get(&quot;endDate&quot;), root.get(&quot;startDate&quot;)))
                        );
                        break;
                }
            }

            return criteriaBuilder.and(predicates.toArray(new Predicate[0]));
        };
    }

    // html 값 - DB 값 매핑함수
    private static String mapLocation(String location) {
        if (location != null) {
            switch (location) {
                case &quot;seoul&quot;:
                    return &quot;서울&quot;;
                case &quot;busan&quot;:
                    return &quot;부산&quot;;
                default:
                    return null;
            }
        }
        return null;
    }
}

// 4. 결국, jpaRepository에서 Page&lt;CourseEntity&gt;로 select절을 날렸기에, 
		// 앞서 말한 에러가 발생한 것..!

    // 필터조건에 맞는 코스 리스트 반환
    @Override
    public Page&lt;Course&gt; findCoursesByFilters(Long categoryId, CourseFilter courseFilter,
                                             String sort, String search,
                                             Pageable pageable) {
        Specification&lt;CourseEntity&gt; specification = CourseSpecification.filterCourses(categoryId, courseFilter, sort, search);

        // Fetch join을 포함한 실제 쿼리
        Page&lt;CourseEntity&gt; courseEntityPage = courseJpaRepository.findAll(specification, pageable);

        return courseEntityPage.map(CourseConverter::toCourse);
    }
    
    // jpaRepository
      Page&lt;CourseEntity&gt; findAll(Specification&lt;CourseEntity&gt; specification, Pageable pageable);
</code></pre>
</li>
</ul>
<p>이때, select절의 칼럼들을 DTO로 미리 받게끔 코드를 고치면 가독성도 좋고, 특히 성능개선에도 도움이 될 것이라 예상했다. 왜냐하면 1개의 데이터에서는 별다른 성능차이가 없겠지만, 10만건이상의 데이터셋이 있는 상황에서 동적쿼리로 select절을 날릴 때, 당연하게도 너무 많은 칼럼의 데이터를 조회하는 것보다는 where절로 걸러진 컬럼들 위주로 조회하는 것이 데이터개수를 줄여, 성능향상에 더 효과적일 것이기 때문이다!</p>
<p>그래서 나는, 컴파일 시점에 쿼리를 검증하고, 런타임 오류를 ‘미리’ 방지할 수 있는 강력한 도구인 <code>QueryDSL</code>을 사용하기로 했다!</p>
<p>QueryDSL에서는 Projections를 사용해, 필요한 필드만 선택해 DTO를 생성할 수 있으므로 성능을 향상시키며, 이뿐만 아니라 가독성도 훨씬 좋아진다.</p>
<ul>
<li>
<p>지피티 정리</p>
<h3>Criteria API vs. QueryDSL</h3>
<ol>
<li><strong>Criteria API</strong>:
<ul>
<li><strong>동적 쿼리 작성</strong>: Criteria API를 사용하면 동적 쿼리를 작성할 수 있지만, 조건에 따라 동적으로 select 절을 변경하는 것은 다소 복잡하고 가독성이 떨어질 수 있습니다.</li>
<li><strong>컴파일 시점 검증</strong>: Criteria API는 컴파일 시점에 쿼리의 정확성을 검증하지 않으므로, 런타임 오류가 발생할 수 있습니다. 이는 조건이 복잡하거나 많은 경우 오류를 찾기 어렵게 만듭니다.</li>
<li><strong>DTO 사용</strong>: Criteria API에서는 DTO를 사용해 필요한 필드만 가져오는 것이 어렵습니다. Criteria API는 보통 모든 필드를 조회하고, 후처리 과정에서 DTO로 변환합니다. 이로 인해 불필요한 데이터가 메모리로 로드될 수 있습니다.</li>
</ul>
</li>
<li><strong>QueryDSL</strong>:
<ul>
<li><strong>동적 쿼리 작성</strong>: QueryDSL은 <code>BooleanBuilder</code>와 같은 도구를 통해 동적 쿼리를 쉽게 작성할 수 있으며, 조건에 따라 쿼리를 유연하게 변경할 수 있습니다.</li>
<li><strong>컴파일 시점 검증</strong>: QueryDSL은 컴파일 시점에 쿼리를 검증하므로, 런타임 오류를 미리 방지할 수 있습니다. 쿼리가 잘못된 경우, 컴파일 단계에서 오류를 발견할 수 있습니다.</li>
<li><strong>DTO 사용</strong>: QueryDSL에서는 <code>Projections</code>를 사용하여 필요한 필드만 선택해 DTO를 생성할 수 있습니다. 이는 필요한 데이터만 가져와 성능을 향상시키며, 메모리 사용을 줄일 수 있습니다.</li>
</ul>
</li>
</ol>
</li>
</ul>
</li>
</ul>
<h3>어떤 방식으로 성능개선을 진행할지?</h3>
<p>제일 먼저 성능 비교를 위해, Course 테이블에 대량의 데이터셋을 넣을 것이다. (애초에 검색쿼리가 나갈 때 select 칼럼에 걸리는 테이블이 Course 테이블이기 때문에.)</p>
<p>다음과 같은 순서로, 성능개선을 진행하고 비교해보겠다.</p>
<ul>
<li>JMeter로, 아무런 성능개선을 하지 않았을 때의, 성능분석</li>
<li>방법1) 동적쿼리 → dto로 변환하는 querydsl 작성</li>
<li>방법2) 동적 &amp; 정적쿼리 → 최적의 index 적용 (읽기와 쓰기 작업에서의 index trade-off 비교)</li>
<li>각 방법1,2에서의 성능개선 비교</li>
<li>결과정리</li>
</ul>
<h3>Course테이블에 약 2만건의 데이터셋을 넣어보았다!</h3>
<p>성능개선 확인을 위해 course 테이블에 랜덤으로 데이터셋을 약 2만건을 넣을 것입니다.</p>
<ul>
<li>
<p>랜덤 데이터셋 코드 작성시, 고려한 사항</p>
<ul>
<li>Course 데이터 랜덤으로 10만건 넣기
<ul>
<li>
<p>bootcamp id - 기존 initializer 코드 다시 초기화해서, id는 1~7까지 존재함</p>
</li>
<li>
<p>category id 또한 1~9까지 존재</p>
</li>
<li>
<p>subCourse id 또한 1~33까지 존재</p>
<ul>
<li>이때, sub_course_id 1 ~ 4까지는 category_id가 1이어야 하고,</li>
<li>sub_course_id 5 ~ 7까지는 category_id가 2이어야 하고,</li>
<li>sub_course_id 8 ~ 11까지는 category_id가 3이어야 하고,</li>
<li>sub_course_id 12 ~ 15까지는 category_id가 4이어야 하고,</li>
<li>sub_course_id 16 ~ 19까지는 category_id가 5이어야 하고,</li>
<li>sub_course_id 24 ~ 26까지는 category_id가 7이어야 하고,</li>
<li>sub_course_id 27 ~ 29까지는 category_id가 8이어야 하고,</li>
<li>sub_course_id 30 ~ 33까지는 category_id가 9이어야 하고,</li>
</ul>
</li>
<li>
<p>각 필드는 랜덤값을 생성하되,</p>
<ul>
<li>
<p>날짜관련칼럼은 현재 이후의 날짜로,</p>
</li>
<li>
<p>외래키는 앞선 지정된 범위 내에서</p>
</li>
<li>
<p>온라인 필드(onlineOffline == true)일경우, location 필드는 null로,</p>
<p>오프라인 필드(onlineOffline == false)일 경우, location 필드는 서울 혹은 부산</p>
</li>
<li>
<p>tuitionType은 무료라면 “무료”로, 유료라면 만원이 생략된 금액 문자열 “10”과 같이 저장함 (물론 랜덤)</p>
</li>
<li>
<p>ParticipationTime은 enum 타입 - 물론 랜덤</p>
</li>
</ul>
<p>랜덤으로 생성하도록 한다.</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><code>약 2만건 랜덤데이터셋 코드</code></p>
<ul>
<li>
<p>준비코드</p>
<ul>
<li>
<p>BootcampInitData</p>
<pre><code class="language-java">@Component
public class BootCampInitData implements CommandLineRunner {

    @Autowired
    private BootCampJpaRepository repository;
    @Override
    public void run(String... args) throws Exception {
        BootCampEntity bootCamp = BootCampEntity.builder()
                .name(&quot;멋쟁이사자처럼&quot;)
                .description(&quot;IT분야의 TECH 인재를 키우는 교육 커뮤니티, 멋쟁이사자처럼!&quot;)
                .location(&quot;서울특별시 종로구 종로3길 17 D타워, 16~17층&quot;)
                .url(&quot;&lt;https://techit.education&gt;&quot;)
                .build();

        BootCampEntity bootCamp2  = BootCampEntity.builder()
                .name(&quot;코드잇&quot;)
                .description(&quot;교육에 진심인 코드잇의 밀착관리 부트캠프, 스프린트&quot;)
                .location(&quot;서울특별시 중구 청계천로 100 시그니쳐타워 동관 10층&quot;)
                .url(&quot;&lt;https://www.codeit.kr&gt;&quot;)
                .build();

        BootCampEntity bootCamp3  = BootCampEntity.builder()
                .name(&quot;패스트캠퍼스&quot;)
                .description(&quot;우리는 지금 누군가의 인생을 바꾸는 일을 하고 있습니다&quot;)
                .location(&quot;서울특별시 강남구 테헤란로 231, 센터필드 WEST 6층, 7층&quot;)
                .url(&quot;&lt;https://fastcampus.co.kr&gt;&quot;)
                .build();

        BootCampEntity bootCamp4  = BootCampEntity.builder()
                .name(&quot;넥스트러너스&quot;)
                .description(&quot;모두가 능동적으로 삶을 살아가는 세상&quot;)
                .location(&quot;서울특별시 서초구 강남대로99길 45 엠빌딩 6층&quot;)
                .url(&quot;&lt;https://nextrunners.co.kr/&gt;&quot;)
                .build();

        BootCampEntity bootCamp5  = BootCampEntity.builder()
                .name(&quot;더조은컴퓨터아카데미&quot;)
                .description(&quot;최고가 모여 대한민국 직업훈련 교육의 새로운 패러다임을 이끌어갑니다.&quot;)
                .location(&quot;서울특별시 마포구 신촌로 94, 7층(노고산동, 그랜드플라자)&quot;)
                .url(&quot;&lt;https://ic.tjoeun.co.kr/&gt;&quot;)
                .build();

        BootCampEntity bootCamp6  = BootCampEntity.builder()
                .name(&quot;팀스파르타&quot;)
                .description(&quot;누구나 큰일낼 수 있는 세상을 위한, 모두를 위한 SW교육&quot;)
                .location(&quot;서울특별시 강남구 테헤란로44길 8 12층&quot;)
                .url(&quot;&lt;https://spartacodingclub.kr/&gt;&quot;)
                .build();

        BootCampEntity bootCamp7  = BootCampEntity.builder()
                .name(&quot;제로베이스&quot;)
                .description(&quot;누구나 원하는 일을 할 수 있도록 제대로된 교육 서비스를 제공합니다.&quot;)
                .location(&quot;서울시 강남구 테헤란로 231, 6층 7층 (센터필드 웨스트)&quot;)
                .url(&quot;&lt;https://zero-base.co.kr/&gt;&quot;)
                .build();

        repository.save(bootCamp);
        repository.save(bootCamp2);
        repository.save(bootCamp3);
        repository.save(bootCamp4);
        repository.save(bootCamp5);
        repository.save(bootCamp6);
        repository.save(bootCamp7);

        // 확인용 로그
        System.out.println(&quot;Saved BootCampEntity: &quot; + bootCamp);
    };
}
</code></pre>
</li>
<li>
<p>CategoryInitData</p>
<pre><code class="language-java">@Component
public class CategoryInitData implements CommandLineRunner {

    @Autowired private CategoryJpaRepository repository;
    @Override
    public void run(String... args) throws Exception {
        CategoryEntity category = CategoryEntity.builder()
                .name(&quot;웹개발&quot;)
                .build();

        CategoryEntity category2 = CategoryEntity.builder()
                .name(&quot;모바일&quot;)
                .build();

        CategoryEntity category3 = CategoryEntity.builder()
                .name(&quot;데이터·AI&quot;)
                .build();

        CategoryEntity category4 = CategoryEntity.builder()
                .name(&quot;클라우드·보안&quot;)
                .build();

        CategoryEntity category5 = CategoryEntity.builder()
                .name(&quot;IoT·임베디드·반도체&quot;)
                .build();

        CategoryEntity category6 = CategoryEntity.builder()
                .name(&quot;게임·블록체인&quot;)
                .build();

        CategoryEntity category7 = CategoryEntity.builder()
                .name(&quot;기획·마케팅·기타&quot;)
                .build();

        CategoryEntity category8 = CategoryEntity.builder()
                .name(&quot;디자인·3D&quot;)
                .build();

        CategoryEntity category9 = CategoryEntity.builder()
                .name(&quot;프로젝트·취준·창업&quot;)
                .build();

        repository.save(category);
        repository.save(category2);
        repository.save(category3);
        repository.save(category4);
        repository.save(category5);
        repository.save(category6);
        repository.save(category7);
        repository.save(category8);
        repository.save(category9);
    }
}
</code></pre>
</li>
<li>
<p>SubCourseInitData</p>
<pre><code class="language-java">@Component
public class SubCourseInitData implements CommandLineRunner {
    @Autowired
    SubCourseJpaRepository subCourseRepository;

    @Autowired
    CategoryJpaRepository categoryRepository;
    @Override
    public void run(String... args) throws Exception {
        // 웹개발
        CategoryEntity webCategory = categoryRepository.findByName(&quot;웹개발&quot;);
        SubCourseEntity webSubCourse1 = SubCourseEntity.builder()
                .name(&quot;웹 풀스택&quot;)
                .categoryEntity(webCategory)
                .build();
        SubCourseEntity webSubCourse2 = SubCourseEntity.builder()
                .name(&quot;백엔드&quot;)
                .categoryEntity(webCategory)
                .build();
        SubCourseEntity webSubCourse3 = SubCourseEntity.builder()
                .name(&quot;프론트앤드&quot;)
                .categoryEntity(webCategory)
                .build();
        SubCourseEntity webSubCourse4 = SubCourseEntity.builder()
                .name(&quot;퍼블리싱&quot;)
                .categoryEntity(webCategory)
                .build();
        subCourseRepository.save(webSubCourse1);
        subCourseRepository.save(webSubCourse2);
        subCourseRepository.save(webSubCourse3);
        subCourseRepository.save(webSubCourse4);

// 모바일
        CategoryEntity mobileCategory = categoryRepository.findByName(&quot;모바일&quot;);
        SubCourseEntity mobileSubCourse1 = SubCourseEntity.builder()
                .name(&quot;안드로이드&quot;)
                .categoryEntity(mobileCategory)
                .build();
        SubCourseEntity mobileSubCourse2 = SubCourseEntity.builder()
                .name(&quot;iOS&quot;)
                .categoryEntity(mobileCategory)
                .build();
        SubCourseEntity mobileSubCourse3 = SubCourseEntity.builder()
                .name(&quot;앱개발&quot;)
                .categoryEntity(mobileCategory)
                .build();
        subCourseRepository.save(mobileSubCourse1);
        subCourseRepository.save(mobileSubCourse2);
        subCourseRepository.save(mobileSubCourse3);

// 데이터·AI
        CategoryEntity dataAICategory = categoryRepository.findByName(&quot;데이터·AI&quot;);
        SubCourseEntity dataAISubCourse1 = SubCourseEntity.builder()
                .name(&quot;DBA&quot;)
                .categoryEntity(dataAICategory)
                .build();
        SubCourseEntity dataAISubCourse2 = SubCourseEntity.builder()
                .name(&quot;데이터분석&quot;)
                .categoryEntity(dataAICategory)
                .build();
        SubCourseEntity dataAISubCourse3 = SubCourseEntity.builder()
                .name(&quot;데이터엔지니어링&quot;)
                .categoryEntity(dataAICategory)
                .build();
        SubCourseEntity dataAISubCourse4 = SubCourseEntity.builder()
                .name(&quot;AI/ML&quot;)
                .categoryEntity(dataAICategory)
                .build();
        subCourseRepository.save(dataAISubCourse1);
        subCourseRepository.save(dataAISubCourse2);
        subCourseRepository.save(dataAISubCourse3);
        subCourseRepository.save(dataAISubCourse4);

// 클라우드·보안
        CategoryEntity cloudCategory = categoryRepository.findByName(&quot;클라우드·보안&quot;);
        SubCourseEntity cloudSubCourse1 = SubCourseEntity.builder()
                .name(&quot;클라우드&quot;)
                .categoryEntity(cloudCategory)
                .build();
        SubCourseEntity cloudSubCourse2 = SubCourseEntity.builder()
                .name(&quot;데브옵스&quot;)
                .categoryEntity(cloudCategory)
                .build();
        SubCourseEntity cloudSubCourse3 = SubCourseEntity.builder()
                .name(&quot;인프라&quot;)
                .categoryEntity(cloudCategory)
                .build();
        SubCourseEntity cloudSubCourse4 = SubCourseEntity.builder()
                .name(&quot;보안&quot;)
                .categoryEntity(cloudCategory)
                .build();
        subCourseRepository.save(cloudSubCourse1);
        subCourseRepository.save(cloudSubCourse2);
        subCourseRepository.save(cloudSubCourse3);
        subCourseRepository.save(cloudSubCourse4);

// IoT·임베디드·반도체
        CategoryEntity iotCategory = categoryRepository.findByName(&quot;IoT·임베디드·반도체&quot;);
        SubCourseEntity iotSubCourse1 = SubCourseEntity.builder()
                .name(&quot;로보틱스&quot;)
                .categoryEntity(iotCategory)
                .build();
        SubCourseEntity iotSubCourse2 = SubCourseEntity.builder()
                .name(&quot;임베디드&quot;)
                .categoryEntity(iotCategory)
                .build();
        SubCourseEntity iotSubCourse3 = SubCourseEntity.builder()
                .name(&quot;IoT&quot;)
                .categoryEntity(iotCategory)
                .build();
        SubCourseEntity iotSubCourse4 = SubCourseEntity.builder()
                .name(&quot;반도체&quot;)
                .categoryEntity(iotCategory)
                .build();
        subCourseRepository.save(iotSubCourse1);
        subCourseRepository.save(iotSubCourse2);
        subCourseRepository.save(iotSubCourse3);
        subCourseRepository.save(iotSubCourse4);

// 게임·블록체인
        CategoryEntity gameCategory = categoryRepository.findByName(&quot;게임·블록체인&quot;);
        SubCourseEntity gameSubCourse1 = SubCourseEntity.builder()
                .name(&quot;메타버스&quot;)
                .categoryEntity(gameCategory)
                .build();
        SubCourseEntity gameSubCourse2 = SubCourseEntity.builder()
                .name(&quot;게임&quot;)
                .categoryEntity(gameCategory)
                .build();
        SubCourseEntity gameSubCourse3 = SubCourseEntity.builder()
                .name(&quot;블록체인&quot;)
                .categoryEntity(gameCategory)
                .build();
        SubCourseEntity gameSubCourse4 = SubCourseEntity.builder()
                .name(&quot;AR/VR&quot;)
                .categoryEntity(gameCategory)
                .build();
        subCourseRepository.save(gameSubCourse1);
        subCourseRepository.save(gameSubCourse2);
        subCourseRepository.save(gameSubCourse3);
        subCourseRepository.save(gameSubCourse4);

// 기획·마케팅·기타
        CategoryEntity planCategory = categoryRepository.findByName(&quot;기획·마케팅·기타&quot;);
        SubCourseEntity planSubCourse1 = SubCourseEntity.builder()
                .name(&quot;RPA&quot;)
                .categoryEntity(planCategory)
                .build();
        SubCourseEntity planSubCourse2 = SubCourseEntity.builder()
                .name(&quot;PM/기획&quot;)
                .categoryEntity(planCategory)
                .build();
        SubCourseEntity planSubCourse3 = SubCourseEntity.builder()
                .name(&quot;마케팅&quot;)
                .categoryEntity(planCategory)
                .build();
        subCourseRepository.save(planSubCourse1);
        subCourseRepository.save(planSubCourse2);
        subCourseRepository.save(planSubCourse3);

// 디자인·3D
        CategoryEntity designCategory = categoryRepository.findByName(&quot;디자인·3D&quot;);
        SubCourseEntity designSubCourse1 = SubCourseEntity.builder()
                .name(&quot;UXUI/디자인&quot;)
                .categoryEntity(designCategory)
                .build();
        SubCourseEntity designSubCourse2 = SubCourseEntity.builder()
                .name(&quot;영상&quot;)
                .categoryEntity(designCategory)
                .build();
        SubCourseEntity designSubCourse3 = SubCourseEntity.builder()
                .name(&quot;3D&quot;)
                .categoryEntity(designCategory)
                .build();
        subCourseRepository.save(designSubCourse1);
        subCourseRepository.save(designSubCourse2);
        subCourseRepository.save(designSubCourse3);

// 프로젝트·취준·창업
        CategoryEntity projectCategory = categoryRepository.findByName(&quot;프로젝트·취준·창업&quot;);
        SubCourseEntity projectSubCourse1 = SubCourseEntity.builder()
                .name(&quot;창업&quot;)
                .categoryEntity(projectCategory)
                .build();
        SubCourseEntity projectSubCourse2 = SubCourseEntity.builder()
                .name(&quot;노코드&quot;)
                .categoryEntity(projectCategory)
                .build();
        SubCourseEntity projectSubCourse3 = SubCourseEntity.builder()
                .name(&quot;프로젝트&quot;)
                .categoryEntity(projectCategory)
                .build();
        SubCourseEntity projectSubCourse4 = SubCourseEntity.builder()
                .name(&quot;취준멘토링&quot;)
                .categoryEntity(projectCategory)
                .build();
        subCourseRepository.save(projectSubCourse1);
        subCourseRepository.save(projectSubCourse2);
        subCourseRepository.save(projectSubCourse3);
        subCourseRepository.save(projectSubCourse4);

    }
}
</code></pre>
</li>
</ul>
</li>
<li>
<p><code>2만건 랜덤데이터셋 코드 (CourseInitData)</code></p>
<pre><code class="language-java">// 외래키 데이터 가져오기 (랜덤데이터셋)
        List&lt;BootCampEntity&gt; bootCamps = bootCampRepository.findAll();
        List&lt;CategoryEntity&gt; categories = categoryRepository.findAll();
        List&lt;SubCourseEntity&gt; subCourses = subCourseRepository.findAll();

        Random random = new Random();

// SubCourse와 Category 간의 매핑 규칙 설정
        Map&lt;Integer, Integer&gt; subCourseCategoryMap = Map.ofEntries(
                new SimpleEntry&lt;&gt;(1, 1),
                new SimpleEntry&lt;&gt;(2, 1),
                new SimpleEntry&lt;&gt;(3, 1),
                new SimpleEntry&lt;&gt;(4, 1),
                new SimpleEntry&lt;&gt;(5, 2),
                new SimpleEntry&lt;&gt;(6, 2),
                new SimpleEntry&lt;&gt;(7, 2),
                new SimpleEntry&lt;&gt;(8, 3),
                new SimpleEntry&lt;&gt;(9, 3),
                new SimpleEntry&lt;&gt;(10, 3),
                new SimpleEntry&lt;&gt;(11, 3),
                new SimpleEntry&lt;&gt;(12, 4),
                new SimpleEntry&lt;&gt;(13, 4),
                new SimpleEntry&lt;&gt;(14, 4),
                new SimpleEntry&lt;&gt;(15, 4),
                new SimpleEntry&lt;&gt;(16, 5),
                new SimpleEntry&lt;&gt;(17, 5),
                new SimpleEntry&lt;&gt;(18, 5),
                new SimpleEntry&lt;&gt;(19, 5),
                new SimpleEntry&lt;&gt;(24, 7),
                new SimpleEntry&lt;&gt;(25, 7),
                new SimpleEntry&lt;&gt;(26, 7),
                new SimpleEntry&lt;&gt;(27, 8),
                new SimpleEntry&lt;&gt;(28, 8),
                new SimpleEntry&lt;&gt;(29, 8),
                new SimpleEntry&lt;&gt;(30, 9),
                new SimpleEntry&lt;&gt;(31, 9),
                new SimpleEntry&lt;&gt;(32, 9),
                new SimpleEntry&lt;&gt;(33, 9)
        );

// subCourseId를 key로 하는 Category 리스트 매핑
        Map&lt;Integer, List&lt;SubCourseEntity&gt;&gt; categorizedSubCourses = subCourses.stream()
                .filter(sc -&gt; subCourseCategoryMap.containsKey(sc.getId().intValue()))
                .collect(Collectors.groupingBy(sc -&gt; subCourseCategoryMap.get(sc.getId().intValue())));

        for (int i = 0; i &lt; 25000; i++) { // 랜덤데이터셋 개수 설정 !!
            BootCampEntity randomBootCamp = bootCamps.get(random.nextInt(bootCamps.size()));

            // 랜덤 카테고리 선택 및 해당 카테고리에 속하는 SubCourse 선택
            int randomCategoryId = random.nextInt(9) + 1; // Category ID는 1~9 사이
            CategoryEntity randomCategory = categories.stream()
                    .filter(c -&gt; c.getId().intValue() == randomCategoryId)
                    .findFirst().orElse(null);

            List&lt;SubCourseEntity&gt; availableSubCourses = categorizedSubCourses.get(randomCategoryId);

            if (availableSubCourses == null || availableSubCourses.isEmpty()) {
                System.out.println(&quot;No available SubCourseEntity for Category ID &quot; + randomCategoryId);
                continue; // 해당 카테고리에 매핑된 SubCourse가 없으면 건너뜀
            }

            SubCourseEntity randomSubCourse = availableSubCourses.get(random.nextInt(availableSubCourses.size()));

            // 수업시작일
            LocalDate startDate = LocalDate.now().plusDays(random.nextInt(30)); // 현재시점으로부터 30일 내의 랜덤 날짜
            // 수업종료일
            LocalDate endDate = startDate.plusDays(30 + random.nextInt(30)); // 시작일 기준 30~60일 후 종료일 설정
            // 모집마감일 - 수업시작일 기준 1~7일 전으로 설정
            LocalDateTime closingDate = startDate.minusDays(1 + random.nextInt(7)).atStartOfDay();

            boolean isOnline = random.nextBoolean();
            String location = isOnline ? null : (random.nextBoolean() ? &quot;서울&quot; : &quot;부산&quot;);

            CourseEntity course = CourseEntity.builder()
                    .bootcampEntity(randomBootCamp)
                    .categoryEntity(randomCategory)
                    .subCourseEntity(randomSubCourse)
                    .name(&quot;Course &quot; + String.format(&quot;%05d&quot;, i))
                    .startDate(startDate)
                    .endDate(endDate)
                    .closingDate(closingDate)
                    .codingTestExempt(random.nextBoolean())
                    .cardRequirement(random.nextBoolean())
                    .onlineOffline(isOnline)
                    .location(location) // 온라인일 경우 null, 오프라인일 경우 Seoul 또는 Busan
                    .tuitionType(random.nextBoolean() ? String.valueOf(10 + random.nextInt(91)) : &quot;무료&quot;) // &quot;무료&quot; 혹은 10~100 사이의 금액
                    .summary(&quot;This is a randomly generated course.&quot;)
                    .participationTime(random.nextBoolean() ? ParticipationTime.FULL_TIME : ParticipationTime.PART_TIME)
                    .maxParticipants(random.nextInt(10) == 0 ? -1 : random.nextInt(100)) // 10% 확률로 모집 정원 없음 (-1)
                    .averageRating(BigDecimal.valueOf(random.nextDouble() * 5).setScale(2, RoundingMode.HALF_UP)) // 0.00 ~ 5.00 사이 평점
                    .build();

            courseRepository.save(course);

        }
</code></pre>
</li>
</ul>
</li>
</ul>
<p>select count(*) from courses 결과확인 !</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/3d7e40fe-89c7-46ba-89d2-7fbe2559583c/image.png" alt="코드중 continue로 인해, 25000건 전부가 들어가진 않았음"></p>
<p>코드중 continue로 인해, 25000건 전부가 들어가진 않았음</p>
<hr>
<h1>1-2. 성능개선 전, Jmeter로 성능 분석</h1>
<ul>
<li>
<p>JMeter 참고링크</p>
<p><a href="https://www.youtube.com/watch?v=1AyxqIePusA&amp;t=665s">https://www.youtube.com/watch?v=1AyxqIePusA&amp;t=665s</a></p>
<ul>
<li>JMeter 안 열림 이슈 <a href="https://stackoverflow.com/questions/10480042/how-to-resolve-the-error-unable-to-access-jarfile-apachejmeter-jar-errorlevel-1/51973791#51973791">https://stackoverflow.com/questions/10480042/how-to-resolve-the-error-unable-to-access-jarfile-apachejmeter-jar-errorlevel-1/51973791#51973791</a></li>
</ul>
<p><a href="https://velog.io/@idonymyeon/4%EA%B0%80%EC%A7%80-%EC%84%B1%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%8F%84%EA%B5%AC%EB%A1%9C-%EC%BF%BC%EB%A6%AC-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0-%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EA%B8%B0">https://velog.io/@idonymyeon/4가지-성능테스트-도구로-쿼리-성능-개선-테스트하기</a></p>
<p><a href="https://effortguy.tistory.com/164">https://effortguy.tistory.com/164</a></p>
<p><a href="https://stevenjsmin.tistory.com/207">https://stevenjsmin.tistory.com/207</a></p>
</li>
</ul>
<h2>JMeter 테스트 실행시 고려사항</h2>
<ul>
<li>
<p><code>JMeter 테스트 실행시 고려사항!</code></p>
<h3>JMeter</h3>
<ul>
<li>Apache에서 만든 자바로 만들어진 웹 어플리케이션 성능 테스트 오픈소스</li>
</ul>
<h3>JMeter 테스트 용어</h3>
<ul>
<li>
<p>Thread Group : 테스트에 쓰일 쓰레드 개수, 쓰레드 1개당 사용자 1명</p>
</li>
<li>
<p>Sampler : 사용자의 액션 (예: 로그인, 게시물 작성, 게시물 조회 등 )</p>
<p>→ 똑같은 쓰레드 그룹인데, Sampler(그중 Http request)여러개를 만들어, 동시접속가능</p>
</li>
<li>
<p>Listener : 응답을 받아 리포팅, 검증, 그래프 등 다양한 처리를 보여주는 결과 분석</p>
</li>
<li>
<p>Configuration : Sampler 또는 Listener가 사용할 설정값 (쿠키, JDBC 커넥션 등)</p>
</li>
<li>
<p>Assertion : 응답 확인 방법 (응답 코드, 본문내용비교 등)</p>
</li>
</ul>
<h3>Listener 분석 집중해야 할 부분</h3>
<ol>
<li>
<p>View Result tree</p>
<ul>
<li>
<p>1개의 request의 테스트 시작시간,응답속도</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/e5ee2602-ff21-4344-a703-07cb8afcaaff/image.png" alt="image.png"></p>
<ul>
<li>latency : 요청을 보낸 후 데이터를 받기 시작할 때까지 시간</li>
<li>Load time : 요청을 보낸 후, 응답이 완료되어 사용자화면에 표시될때까지의 시간, <code>일반적인 성능테스트 지표</code></li>
<li>think time : 하나의 요청에 응답을 수신하고, 다음 요청을 보낼 때까지의 시간</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Summary report</p>
<ul>
<li>Samples : 샘플 실행 수 (Number of Threads X Ramp-up period)</li>
<li><code>Average</code> : 평균 걸린 시간 (ms)</li>
<li>Min : 최소</li>
<li>Max : 최대</li>
<li>Std. Dev. : 표준편차</li>
<li>Received KB/sec : 초당 받은 데이터량</li>
<li>Sent KB/sec : 초당 보낸 데이터량</li>
<li>Avg. Bytes : 서버로부터 받은 데이터 평균</li>
<li><code>Throughout</code> : 단위시간당, 서버에서 처리하는 요청의 수
<ul>
<li>초당, 몇건의 요청을 처리하는가?</li>
<li>당연하게도 throughout 지표가 높으면 높을 수록 좋다!</li>
<li>하지만, 요청처리개수(throughout)과 함께 보면 좋은 지표가 있는데, error이다</li>
</ul>
</li>
<li><code>Error</code> : 에러율
<ul>
<li>처리하는 요청개수(throughout)이 높을수록, 에러(error)율도 높아질 수 있다.</li>
</ul>
</li>
</ul>
<p>→ 결국, Summary report에서 핵심적으로 볼 지표는 3가지이다!</p>
<ol>
<li>시간
<ul>
<li>Average : 평균걸린시간이 얼마나 짧은지</li>
</ul>
</li>
<li>처리량
<ul>
<li>Throughout 요청개수가 얼마나 많고, 그와 동시에 에러율(error)이 얼마나 낮은지</li>
<li>Throughout이 높다면, 많은 사용자를 동시에 처리할 수 있다는 능력이 있다는 뜻이다. 하지만, 처리량이 높을 때, 에러율이 높아지지 않는지 확인하는 것이 매우 중요하다!</li>
</ul>
</li>
</ol>
<p>→ 또한 추가로, 쓰레드 수 설정도 기준이 될 수 있다.</p>
<ul>
<li>초반에는 소수의 사용자를 설정하고, 점차 늘려가면서 부하를 가중시킨다.</li>
<li>예) 10명, 50명, 100명, 200명..</li>
</ul>
</li>
</ol>
</li>
</ul>
<h2>JMeter로 어떤 목적을 가지고 성능테스트를 하는가?</h2>
<ul>
<li>
<p>참고! 지피티 시나리오 정리</p>
<p>위의 코드와 테스트 요구 사항을 바탕으로 JMeter에서 성능 테스트를 진행하는 방법을 단계별로 설명드리겠습니다.</p>
<h3>1. <strong>기본 성능 테스트 (Criteria API 사용)</strong></h3>
<h3>목표:</h3>
<p>기존의 Criteria API를 이용한 동적 쿼리의 성능을 분석하는 것이 목표입니다.</p>
<h3>테스트할 URL:</h3>
<p><code>/boothouse/camps</code></p>
<h3>테스트 방식:</h3>
<ul>
<li><strong>JMeter에서 HTTP 요청을 생성</strong>하여 <code>/boothouse/camps</code> URL에 다양한 필터 조건을 넘겨줍니다.</li>
<li>페이지네이션을 이용한 다양한 페이지 조회 요청을 포함하여 성능을 측정합니다.</li>
</ul>
<h3>HTTP 요청의 파라미터:</h3>
<ul>
<li><strong>categories</strong>: 필터링할 카테고리 ID (<code>?categories=1</code> 등).</li>
<li><strong>sort</strong>: 정렬 기준 (<code>?sort=deadline</code>, <code>?sort=startDate</code> 등).</li>
<li><strong>search</strong>: 검색어 필터 (<code>?search=someKeyword</code>).</li>
<li><strong>page</strong>: 페이지 번호 (<code>?page=1</code>, <code>?page=2</code>).</li>
<li><strong>size</strong>: 한 페이지에 보여줄 항목 수 (<code>?size=10</code>, <code>?size=20</code>).</li>
</ul>
<h3>JMeter에서의 설정:</h3>
<ul>
<li><strong>Thread Group</strong>: 사용자 수를 점진적으로 증가시키며 부하를 가함 (예: 10, 50, 100명).</li>
<li><strong>HTTP Request</strong>: <code>/boothouse/camps</code>에 다양한 파라미터 조합으로 요청 전송.</li>
<li><strong>Response Time 측정</strong>: 각 요청의 응답 시간 및 성공/실패 여부를 기록.</li>
</ul>
<hr>
<h3>2. <strong>DTO 변환을 사용한 QueryDSL 성능 테스트</strong></h3>
<h3>목표:</h3>
<p>Criteria API 대신 QueryDSL을 사용하여 필요한 컬럼만 조회하는 성능 최적화를 비교합니다.</p>
<h3>테스트할 URL:</h3>
<p><code>/boothouse/camps</code> (변경된 QueryDSL 코드 적용)</p>
<h3>테스트 방식:</h3>
<ul>
<li><strong>JMeter에서 동일한 조건으로 HTTP 요청</strong>을 전송하되, QueryDSL을 적용한 DTO 변환이 포함된 API를 테스트합니다.</li>
<li>위의 기본 성능 테스트와 동일한 파라미터로 요청을 보냅니다.</li>
<li><strong>Projections를 사용한 성능 차이</strong>를 분석합니다.</li>
</ul>
<h3>HTTP 요청의 파라미터:</h3>
<p>동일하게 필터, 정렬, 검색, 페이지네이션 조건을 설정해 성능을 비교합니다.</p>
<hr>
<h3>3. <strong>인덱스 적용 후 성능 테스트</strong></h3>
<h3>목표:</h3>
<p>인덱스가 성능에 미치는 영향을 테스트하고, <strong>읽기 작업과 쓰기 작업</strong>에서의 성능 trade-off를 분석합니다.</p>
<h3>테스트할 URL:</h3>
<ul>
<li><strong>읽기 성능 테스트</strong>: <code>/boothouse/camps</code> (다양한 인덱스를 적용한 후 테스트).</li>
<li><strong>쓰기 성능 테스트</strong>: 새로운 데이터를 추가하는 API (예: <code>/boothouse/camps/create</code>).</li>
</ul>
<h3>인덱스 적용 전후의 비교:</h3>
<ul>
<li>인덱스가 추가된 경우와 추가되지 않은 경우의 성능 차이를 분석합니다.</li>
<li><strong>쓰기 작업의 성능 저하</strong>가 인덱스 추가로 인해 발생하는지 확인하기 위해 쓰기 API도 함께 테스트합니다.</li>
</ul>
<h3>HTTP 요청의 파라미터:</h3>
<p>읽기 작업은 앞선 테스트와 동일한 조건으로 진행하고, 쓰기 작업은 새로운 데이터를 추가할 때 필요한 파라미터들을 설정합니다.</p>
<hr>
<h3>4. <strong>JMeter 테스트 실행 시 고려 사항</strong></h3>
<ul>
<li><strong>측정 지표</strong>:
<ul>
<li>각 요청의 <strong>응답 시간</strong> (Response Time).</li>
<li><strong>Throughput</strong>: 초당 처리 요청 수.</li>
<li><strong>Error Rate</strong>: 요청 실패율.</li>
</ul>
</li>
<li><strong>스레드 수 설정</strong>: 초반에는 소수의 사용자를 설정하고, 점차 늘려가면서 부하를 가중시킵니다.
<ul>
<li>예: 10명, 50명, 100명, 200명.</li>
</ul>
</li>
<li><strong>테스트 결과 분석</strong>: 각 방법(기본, QueryDSL, 인덱스 적용) 간의 성능 차이를 그래프로 시각화하여 비교.</li>
</ul>
<h3>결론:</h3>
<p>이와 같은 방식으로 JMeter를 이용해 성능 테스트를 진행하면, 각 방법의 성능 차이(기본 동적 쿼리 vs. DTO 변환 vs. 인덱스 적용)를 정확히 비교할 수 있습니다.</p>
</li>
</ul>
<hr>
<h1>1-3. criteria api → querydsl로 // dto로 select필드개수 줄이기</h1>
<h2>기존 코드의 문제점과 개선방안</h2>
<p>수정전 코드에서는 Criteria API에서 동적쿼리를 처리할 때, DTO로 필요한 필드만 가져오지 않았다.</p>
<pre><code class="language-java">/* CourseController의 getOpenCourses()메서드 일부 */

// 모집중인 코스를 기준으로 필터링 (모집중 고려 O, 카테고리 고려 전, 필터링 기준 고려 O)
Page&lt;Course&gt; coursePage = courseService.findCoursesByFilters(categoryId, courseFilter, sort, search, pageable);

// 도메인을 dto로 변환
List&lt;CourseDto&gt; courseDtos = coursePage.getContent().stream()
        .map(course -&gt; new CourseDto(course))
        .collect(Collectors.toList());
</code></pre>
<p>즉, findCourseByFilters()메서드에서 <code>Criteria API</code>를 사용해 동적쿼리를 처리했는데, 이때 날라가는 쿼리문에서는 모든 필드(사용하지 않는 필드도, 심지어 fetch join시켜서 엄청 많음)를 조회하고, 후처리과정에서 DTO로 변환시켰다.</p>
<p>이로 인해, 불필요한 데이터가 메모리로 로드된다는 단점이 있었다.</p>
<p>그래서, <code>QueryDSL의 Projections</code>를 사용해 애초에 조회쿼리를 날릴 때부터 모든 필드가 아닌 필요한 필드(CourseDto)만 조회할 수 있도록 바꾸고자 한다.</p>
<p>이로 인해, 필요한 데이터만 가져와 성능향상을 기대해보았다.</p>
<h2>기존코드(Criteria API)일 때의 성능 테스트</h2>
<ul>
<li>
<p>기존에 Course 데이터셋에 약 2만건(22,189건)의 데이터가 들어가있는 것을 기억하자</p>
</li>
<li>
<p>Criteria API를 사용해 날린 동적쿼리 성능 분석이 목표</p>
<ul>
<li>
<p>Thread Group</p>
<p>| 설정값 | 요청 횟수 | 낮은 부하 | 중간 부하 | 높은 부하 |
| --- | --- | --- | --- |
| 사용자수 (no of users) | 10(명) | 50(명) | 100(명) |
| ramp-up period | 10(초) | 10(초) | 10(초) |
| loop count | 10(번) | 10(번) | 9(번) |
| 총요청횟수 | 600(번) | 3000(번) | 5400(번) |</p>
<ul>
<li>그런데, 하나의 쓰레드그룹에 등록한 HTTP request가 6개가 존재한다.</li>
<li>따라서, 총 요청횟수 = 사용자수 * loop count * HTTP request 개수 (6)</li>
</ul>
</li>
<li>
<p>Sampler</p>
<ul>
<li>낮은 부하, 중간부하, 높은 부하 모두 동일한 Sampler - Http Request를 적용할 것이다.</li>
<li>CourseController의 findCoursesByFilters()메서드에서는, 다양한 필터조건에 맞춘 동적쿼리를 날리기 때문에, 최대한 다양하게 필터링된 request를 만들어 테스트하고자 한다.</li>
<li>Http request 6개
<ol>
<li>카테고리만 선택한 쿼리
<ul>
<li>GET /boothouse/camps?categories=1</li>
</ul>
</li>
<li>courseFilter 필터링만 걸린 쿼리
<ul>
<li>GET <a href="http://localhost:8080/boothouse/camps?online-offline=online">/</a>boothouse/camps?onlineOffline=online</li>
</ul>
</li>
<li>courseFilter 필터링 1개, 정렬조건이 같이 걸린 쿼리
<ul>
<li>GET /boothouse/camps?onlineOffline=online&amp;sort=deadline</li>
</ul>
</li>
<li>카테고리랑, courseFilter 1개, 정렬조건이 같이 걸린 쿼리 (다중필터링)
<ul>
<li>GET /boothouse/camps?categories=1&amp;onlineOffline=online&amp;sort=deadline</li>
</ul>
</li>
<li>페이징 설정
<ul>
<li>GET /boothouse/camps?page=1</li>
</ul>
</li>
<li>페이징, 사이즈 설정
<ul>
<li>GET /boothouse/camps?page=1&amp;size=10</li>
</ul>
</li>
</ol>
</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/43347c3e-67c4-4d56-9c63-91a123fbf5c7/image.png" alt="쓰레드그룹(낮은부하)일 때, 6개의 Request 등록하고, 성능분석을 위해 쓰레드 그룹에 Listener 2개를 걸어두었다."></p>
<p>쓰레드그룹(낮은부하)일 때, 6개의 Request 등록하고, 성능분석을 위해 쓰레드 그룹에 Listener 2개를 걸어두었다.</p>
</li>
</ul>
</li>
<li>
<p>JMeter로 앞서 설정한 HTTP request 7개에 각각 낮은 부하, 중간 부하, 높은 부하를 주어, 성능을 측정해보자 (아직 기존코드; 즉 성능개선 전)</p>
<p>(하다가, 원래 boothouse DB가 터져서 새로운 데이터베이스인 boothouse DB2 만들었더니 됨)</p>
<ol>
<li>
<p>낮은 부하일 때, Summary Report</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/6f80d12f-59b3-4b11-a078-50f521ce788c/image.png" alt="image.png"></p>
<p>총 요청횟수(# Samples)은 의도했던대로 <code>600번</code>이 실행되었다.</p>
<p>처리시간과 처리량을 기준으로 성능분석을 해보면 다음과 같다.</p>
<p>처리시간(Average; 요청 1건이 처리되는 평균시간) : 약 <code>155</code>ms</p>
<p>처리량</p>
<p>Error는 0%일 때, Throughout(1초당 처리가능한 요청개수) : 약 <code>34.1</code>개</p>
</li>
<li>
<p>중간 부하일 때, Summary Report</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/ad6a2100-6c7a-49a6-95a4-0f6faddd3544/image.png" alt="image.png"></p>
<p>총 요청횟수(# Samples)은 의도했던대로 <code>3000</code>번이 실행되었다.</p>
<p>처리시간과 처리량을 기준으로 성능분석을 해보면 다음과 같다.</p>
<p>처리시간(Average; 요청 1건이 처리되는 평균시간) : 약 <code>866</code>ms</p>
<p>처리량</p>
<p>Error는 0%일 때, Throughout(1초당 처리가능한 요청개수) : 약 <code>48.0</code>개</p>
</li>
<li>
<p>큰 부하일 때, Summary Report</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/e20577e6-1c8c-4109-9223-203c92ea4102/image.png" alt="image.png"></p>
<p>총 요청횟수(# Samples)은 의도했던대로 <code>5400</code>번이 실행되었다.</p>
<p>처리시간과 처리량을 기준으로 성능분석을 해보면 다음과 같다.</p>
<p>처리시간(Average; 요청 1건이 처리되는 평균시간) : 약 <code>1830</code>ms</p>
<p>처리량</p>
<p>Error는 0%일 때, Throughout(1초당 처리가능한 요청개수) : 약 <code>48.7</code>개</p>
</li>
</ol>
</li>
<li>
<p>성능개선 전 (기존코드-Criteria api)에서의 성능테스트 해석결과</p>

  | 처리시간(Average) | 에러율 | 처리량(Throughout)
-- | -- | -- | --
낮은 부하 | 평균 155ms | 0% | 약 34.1개/초
중간 부하 | 평균 866ms | 0% | 약 48.0개/초
큰 부하 | 평균 1830ms | 0% | 약 48.7개/초


<ul>
<li>
<p>성능분석</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/82fe810a-faf3-4217-9a2e-22e3b5b33ad9/image.png" alt="image.png"></p>
<p>→ 결론</p>
<p>성능 개선 전후를 비교했을 때, 처리시간이 평균적으로 84.2% ~ 92.9%까지 크게 감소했다.</p>
<p>에러율은 항상 0%로 유지되었고, 처리량 또한 적게는 67.4% 증가 ~ 416.4%까지 크게 증가했다!</p>
<p>전체적으로 성능 개선에 성공했다 !!</p>
</li>
</ul>
<h1>1-4. (동적&amp;정적 쿼리) 적절한 인덱스 사용 // select - 쓰기작업에서의 trade-off 걱정</h1>
<h2>QueryDSL로의 리팩토링과 index 성능 개선의 핵심</h2>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/da9a003e-6628-4d74-ad4a-d3014bc5137c/image.png" alt="image.png"></p>
<ul>
<li>MySQL 서버 속에는 MYSQL 엔진 - 스토리지 엔진이 함께 있다.</li>
<li>Mysql 엔진 속, 옵티마이저가 쿼리 실행계획을 세워준다.
<ul>
<li>옵티마이저는 통계 정보를 바탕으로 여러 방법의 비용을 게산하고, 가장 비용이 적은 처리방식을 최종적으로 선택한다. 즉, 실행계획은, 옵티마이저가 쿼리를 어떻게 처리할 것인지, 계산해낸 결과</li>
<li>하지만, 옵티마이저가 세운 계획은 완벽하지 않을 수 있어서, SQL 튜닝 필요 !!</li>
</ul>
</li>
<li>그리고, 옵티마이저가 세운 실행계획을 바탕으로, 스토리지 엔진으로부터 데이터를 가져온다.
<ul>
<li>이때가 쿼리 튜닝의 핵심이다!
<ol>
<li>데이터를 찾기 쉽게 정리해놓고 ( → 인덱스에서는 ‘특정칼럼’기준으로 ‘정렬’을 미리 시킴 )</li>
<li>가져올 데이터 개수를 줄이는 것. ( → 인덱스 테이블의 칼럼 개수 ⬇️ )</li>
</ol>
</li>
<li>이 2가지 쟁점을 다루는 방법 중 하나가, 인덱스 이다 !!</li>
</ul>
</li>
</ul>
<h2>개선할 코드 찾기</h2>
<ul>
<li>
<p>인덱스 적용 칼럼 기준</p>
<ul>
<li>where절, join절에서 잦은 사용</li>
<li>낮은 수정 빈도, 그러나 많은 조회</li>
<li>카디널리티 수치가 높은</li>
</ul>
</li>
<li>
<p>어느 코드를 개선할지 찾아보자</p>
<p>인덱스 또한 하나의 데이터베이스 객체라, 데이터베이스 크기의 약 10%정도의 저장공간이 필요하다.</p>
<p>다시 말해, 테이블에 인덱스를 설정한다는 것은, 결국 그만큼의 리소스를 활용하기 때문에 200% 잘 활용해야 한다.</p>
<p>Boothouse 프로젝트에서 사용자들을 주로 어떤 Course가 존재하는지 정보를 가장 많이 조회할 것이기에, 해당 코드 부분 (/boothouse/camps) 부분을 튜닝하고자 정했다.</p>
<p>Course에는 마찬가지로 <code>22189개</code>의 데이터가 존재한다.</p>
</li>
</ul>
<h2>index 적용 및 성능 비교</h2>
<h3>정적쿼리에 index 적용</h3>
<p>정적쿼리는 동적쿼리와 달리, 쿼리 패턴이 고정되어 있어, 비교적 어느 칼럼에 인덱스를 적용할지 명확하다.</p>
<ul>
<li>
<p>CourseController - getOpenCourses()메서드 코드</p>
<pre><code class="language-java"> @GetMapping(&quot;/boothouse/camps&quot;)
    public String getOpenCourses(
            Model model,
            @RequestParam(required = false, name = &quot;categories&quot;) Long categoryId,
            @ModelAttribute CourseFilter courseFilter,
            @RequestParam(required = false, name = &quot;sort&quot;) String sort,
            @RequestParam(required = false, name = &quot;search&quot;) String search,
            @RequestParam(defaultValue = &quot;0&quot;) int page,

        List&lt;Category&gt; categories = categoryService.findAll();

        Pageable pageable = PageRequest.of(page, size);

        Page&lt;CourseDto&gt; courseQueryDSLPage = courseService.findCoursesByFiltersQueryDSL(categoryId, courseFilter, sort, search, pageable);
        List&lt;CourseDto&gt; courseDtos = courseQueryDSLPage.stream()
                .collect(Collectors.toList());

        // 카테고리 조건 추가 (모집중 고려 O, 카테고리 고려 O, 필터링 기준 고려 O)
        if (categoryId != null){
            Category category = categoryService.findById(categoryId);
            List&lt;SubCourse&gt; subCourseList = subCourseService.findSubCourseByCategoryId(categoryId);

            // 선택된 Category와 그에 맞는 SubCourse 모델에 추가
            model.addAttribute(&quot;selectedCategory&quot;, category);
            model.addAttribute(&quot;subCourseList&quot;, subCourseList);
        }

        model.addAttribute(&quot;courses&quot;, courseDtos);
        model.addAttribute(&quot;count&quot;, courseQueryDSLPage.getTotalElements()); // 총 코스 개수
        model.addAttribute(&quot;categories&quot;, categories);

        model.addAttribute(&quot;totalPages&quot;, courseQueryDSLPage.getTotalPages()); // 총 페이지수
        model.addAttribute(&quot;currentPage&quot;, page); // 현재 페이지
        model.addAttribute(&quot;size&quot;, size); // 페이지 사이즈

        return &quot;course/courseList&quot;;
    }
</code></pre>
</li>
</ul>
<p>위 코드에서 정적쿼리 후보 함수는 총 3가지였다.</p>
<p>결론부터 말하자면, 정적쿼리에서는 인덱스를 적용하지 않는 게 옳다고 판단되어, 적용하지 않았다 !!</p>
<p>왜 그런지 살펴보자.</p>
<ol>
<li>
<p><code>categoryService.findAll()</code></p>
<pre><code class="language-sql">[Hibernate] 
    /* &lt;criteria&gt; */ select
        ce1_0.category_id,
        ce1_0.last_modified_date,
        ce1_0.name,
        ce1_0.registration_date 
    from
        categories ce1_0
</code></pre>
</li>
<li>
<p><code>categoryService.findById(categoryId)</code></p>
<pre><code class="language-sql">// 여기선 쿼리가 안 나갔다!!!!

// 쿼리가 실행되지 않은 이유는, 영속성 컨텍스트와 관련된 1차 캐시 때문이다.

// 즉, categoryService.findAll()에서 모든 카테고리 데이터를 조회해서, 
// 영속성 컨텍스트에 저장하기 때문에, 이후 categoryService.findById()에서 
// 동일한 카테고리를 조회할 때 추가적인 쿼리가 발생하지 않았다 !!
</code></pre>
</li>
<li>
<p><code>subCourseService.findSubCourseByCategoryId(categoryId)</code></p>
<pre><code class="language-sql">[Hibernate] 
    /* select
        sc 
    from
        SubCourseEntity sc 
    where
        sc.categoryEntity.id = :categoryId */ select
            sce1_0.sub_course_id,
            sce1_0.category_id,
            sce1_0.last_modified_date,
            sce1_0.name,
            sce1_0.registration_date 
        from
            sub_courses sce1_0 
        where
            sce1_0.category_id=?
</code></pre>
</li>
</ol>
<h3>첫번째 쿼리 후보1</h3>
<pre><code class="language-sql">select *
from categories c ;
</code></pre>
<ol>
<li>
<p>실행시간</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/268117c8-eb40-4b66-9120-658cfaaa0dbe/image.png" alt="image.png"></p>
<p>소요시간을 보니 대략 30초 정도 걸린다.</p>
<p>그리고 실행계획 적용하기 전에, 위 select문에서 limit을 걸지 말지 고민했다.</p>
<p>Limit을 사용하면 Full Table Scan을 하더라도, 전체 데이터 개수 조회보다 그때그때 필요한 데이터 개수만큼만 조회해서 성능향상이 있을 것이라 기대되기 때문이다.</p>
<p>근데 애초에 Category 개수가 9개라서, 필요 없을 것 같다.</p>
</li>
<li>
<p>실행계획</p>
<pre><code class="language-sql">explain analyze select *
from categories c ;
</code></pre>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/830be893-0d9b-49b4-a6f1-5a1e8d67c6c2/image.png" alt="image.png"></p>
<p><code>Seq Scan</code> : PostgreSQL에서의 Full Table Scan과 동일한 개념이다.</p>
<p>하지만 <code>actual rows</code> 개수가 9개 (Category 개수) 이므로, 굳이 Limit를 적용하지 않을 것이다.</p>
</li>
</ol>
<h3>두번째 쿼리 후보2</h3>
<pre><code class="language-sql">select sub_course_id, category_id, last_modified_date, name, registration_date 
from sub_courses sc 
where sc.category_id = 1;
</code></pre>
<ol>
<li>
<p>실행시간</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/180bbf47-2af5-47c2-8d32-db86058ee33b/image.png" alt="image.png"></p>
<p>소요시간을 보니 대략 26초 정도 걸렸다.</p>
<p>실행계획 실행하기 전에 category_id에 인덱스를 걸지말지 고민했다.</p>
<ul>
<li>
<p>현재 Category, SubCourse 테이블 insert문 상태</p>
<pre><code>1. Category
순서대로 categoryId, name 칼럼이다.

1	웹개발
2	모바일
3	데이터·AI
4	클라우드·보안
5 IoT·임베디드·반도체
6	게임·블록체인
7	기획·마케팅·기타
8	디자인·3D
9	프로젝트·취준·창업

2. SubCourse
순서대로 categoryId, subCourseId, name 칼럼이다.
1	1	웹 풀스택
1	2	백엔드
1	3	프론트앤드
1	4	퍼블리싱
2	5	안드로이드
2	6	iOS
2	7	앱개발
3	8	DBA
3	9	데이터분석
3	10	데이터엔지니어링
3	11	AI/ML
4 12	클라우드
4	13	데브옵스
4	14	인프라
4	15	보안
5	16	로보틱스
5	17	임베디드
5	18	IoT
5	19	반도체
6	20	메타버스
6	21	게임
6	22	블록체인
6	23	AR/VR
7	24	RPA
7 25	PM/기획
7	26	마케팅
8	27	UXUI/디자인
8	28	영상
8	29	3D
9	30	창업
9	31	노코드
9 32	프로젝트
9	33	취준멘토링
</code></pre>
</li>
</ul>
<p>sub_courses테이블에 데이터 개수가 33개만 존재한다. 이때 <code>category_id에 인덱스를 적용하지 않았다면</code>, <code>33개</code>의 데이터 개수를 Full Table Scan을 한 뒤에, where절로 필터링을 할 것이다.</p>
<p>하지만 <code>만약 category_id에 인덱스를 조회한다면</code>, category_id로 정렬이 되어 있을테니 category_id가 1이 sub_courses테이블에 <code>4개</code> 존재할테니, 4개의 데이터 개수에 접근해, 해당 subCourse를 select할 것이다.</p>
<p>그렇다면 데이터 엑세스수를 33개 → 4개로 줄어들 것이라 예상해본다.</p>
</li>
<li>
<p>실행계획</p>
<pre><code class="language-sql">explain analyze select sub_course_id, category_id, last_modified_date, name, registration_date 
from sub_courses sc 
where sc.category_id = 1;

</code></pre>
<p><code>Seq Scan</code> on sub_courses sc  (cost=0.00..11.75 rows=1 width=548) (actual time=0.345..0.355 <code>rows=4</code> loops=1)
<code>Filter</code>: (category_id = 1)
<code>Rows Removed by Filter: 29</code>
Planning Time: 0.913 ms
Execution Time: 0.614 ms</p>
<ul>
<li>
<p>실행계획 해석</p>
<ul>
<li>거꾸로 읽어내면 된다.</li>
<li><code>Seq Scan</code>으로 sub_courses 테이블 전체를 풀 스캔(Full Table Scan)하며, 총 33개의 행을 읽었다. (33개 = 29 + 4)</li>
<li><code>필터링</code> : ‘where category_id = 1’에 의해 29개의 행이 필터링되어 제거되고, 조건에 맞는 4개의 행만 반환했다.</li>
</ul>
<p>→ 결국 33개의 행을 Full Table Scan해서 필터링을 거쳤으니, 비효율적이다. (데이터개수가 적긴 하지만)</p>
</li>
</ul>
</li>
<li>
<p>성능 개선을 위한 인덱스 추가</p>
<pre><code class="language-sql">-- sub_courses 테이블의 category_id 칼럼에 인덱스 생성
create index idx_categoryId on sub_courses (category_id);

-- sub_courses 테이블의 현재 index 종류 확인
select * from pg_indexes where tablename = 'sub_courses';
</code></pre>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/9edefd14-3001-43b5-af32-db8ed3f87de9/image.png" alt="image.png"></p>
<p>→ indexname을 보면 sub_courses 테이블에 총 2개의 인덱스가 존재하는 것을 확인할 수 있다.</p>
<p>→ sub_courses_pkey는 애초에 sub_courses 테이블의 PK가 클러스토링 인덱스니까 생성되어 있고, idx_categoryid는 내가 방금 생성한 인덱스다.</p>
<p>잘 만들어진 것을 확인했다.</p>
</li>
<li>
<p>실행계획 조회했더니, 여전히 Full Index Scan대신, Full Table Scan을 한다!</p>
<p><code>Seq Scan</code> on sub_courses sc  (cost=0.00..1.41 rows=1 width=548) (actual time=0.039..0.042 <code>rows=4</code> loops=1)
Filter: (category_id = 1)
<code>Rows Removed by Filter: 29</code>
Planning Time: 0.143 ms
Execution Time: 0.091 ms</p>
<p>인덱스를 생성했는데도 인덱스를 사용하지 않는 이유는, PostgreSQL의 쿼리옵티마이저에 달려있다.</p>
<p>PostgreSQL는 다양한 요소를 고려해서 쿼리 성능을 최적화한다.</p>
<p>그런데 데이터 양도 33개로 적은데, 굳이 새로 인덱스를 사용하려면, 인덱스 페이지를 읽고, 해당 페이지를 통해 다시 실제 데이터를 찾아야 한다.</p>
<p>즉, 데이터가 적을 때는 이 오버헤드가 전체 테이블 스캔보다 더 비효율적이라 판단한 쿼리옵티마이저가 인덱스를 사용하지 않은 것이다.</p>
<p>결국 해당 인덱스는 지웠다..</p>
<pre><code class="language-sql">drop index idx_categoryId;
</code></pre>
</li>
</ol>
<p>→ 결국 2가지 후보쿼리 모두에서 인덱스를 추가하지 않았다.</p>
<p>이유는 한마디로 말하자면, 데이터 개수가 9개, 33개로 적기 때문..</p>
<h3>동적쿼리에 index 적용</h3>
<p>동적쿼리에는 이미 Criteria API를 QueryDSL을 이용해서 DTO로 만들어, select절의 칼럼 개수를 줄여, 큰 성능 향상을 했다.</p>
<p>그런데 동적쿼리에 index를 적용하고자 하니, 생각할 거리가 많아졌다. 동적쿼리는 정적쿼리와 달리, 사용자의 입력이나 상황에 따라 쿼리의 구조가 계속 달라지므로, 인덱스 적용이 더 까다로웠다.</p>
<p>그래서 고민결과, 총 2가지 조건에 index를 적용하고자 한다.</p>
<ol>
<li>
<p>자주 사용되는 공통 조건 → 여기서는 ‘검색어’(<a href="http://CourseEntity.name">CourseEntity.name</a>)</p>
<ul>
<li>
<p>Course 108로 검색할 때 나간 쿼리문</p>
<pre><code class="language-sql">select
            c.course_id,
            c.name,
            sc.name,
            c.closing_date,
            c.tuition_type,
            c.online_offline,
            c.location,
            c.start_date,
            c.end_date,
            c.participation_time,
            c.coding_test_exempt 
        from
            courses c
        join
            sub_courses sc 
                on sc.sub_course_id=c.sub_course_id 
        where
            c.name like 'Course 10%' 
        order by
            c.closing_date 
        offset
            0 rows 
        fetch first 10 rows only;
</code></pre>
<ol>
<li>
<p>실행시간</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/c494362d-7427-4a2a-9b66-b0c828eda03d/image.png" alt="image.png"></p>
<p>대략 36ms 정도 걸린다.</p>
</li>
<li>
<p>실행계획</p>
<pre><code class="language-sql">explain analyze select
            c.course_id,
            c.name,
            sc.name,
            c.closing_date,
            c.tuition_type,
            c.online_offline,
            c.location,
            c.start_date,
            c.end_date,
            c.participation_time,
            c.coding_test_exempt 
        from
            courses c
        join
            sub_courses sc 
                on sc.sub_course_id=c.sub_course_id 
        where
            c.name like 'Course 10%' 
        order by
            c.closing_date 
        offset
            0 rows 
        fetch first 10 rows only;
</code></pre>
<p>인덱스 추가 전, 실행계획 결과가 이렇게 나왔다.</p>
<p>Limit  (cost=820.61..820.64 rows=10 width=577) (actual time=14.580..14.584 rows=10 loops=1)
-&gt;  <code>Sort</code>  (cost=820.61..822.29 rows=672 width=577) (actual time=14.561..14.564 rows=10 loops=1)
Sort Key: c.closing_date
Sort Method: top-N heapsort  Memory: 27kB
-&gt;  <code>Hash Join</code>  (cost=1.74..806.09 rows=672 width=577) (actual time=5.884..14.204 rows=869 loops=1)
Hash Cond: (c.sub_course_id = sc.sub_course_id)
-&gt;  <code>Seq Scan</code> on courses c  (cost=0.00..802.36 rows=672 width=69) (actual time=<code>5.612..13.701</code> <code>rows=869</code> loops=1)
<code>Filter</code>: ((name)::text ~~ 'Course 10%'::text)
<code>Rows Removed by Filter: 21320</code>
-&gt;  Hash  (cost=1.33..1.33 rows=33 width=524) (actual time=0.174..0.175 rows=33 loops=1)
Buckets: 1024  Batches: 1  Memory Usage: 10kB
-&gt;  <code>Seq Scan</code> on sub_courses sc  (cost=0.00..1.33 rows=33 width=524) (actual time=<code>0.088..0.101</code> <code>rows=33</code> loops=1)
Planning Time: 0.404 ms
Execution Time: 14.661 ms</p>
<ul>
<li>거꾸로 해석한다.</li>
<li><code>Seq Scan</code> on sub_courses sc  :
<ul>
<li>join으로 인해, subCourse Full Table Scan(<code>Seq scan</code>)을 한다. 이때 걸린시간은 <code>0.088 ~ 0.101 (0.013ms</code>), 데이터 엑세스수는 33개이다. (<code>rows=33</code>).</li>
<li>subCourse 자체 데이터가 33개이기에, 해당 테이블에는 굳이 인덱스를 걸지 않도록 한다. (그리고 소요시간도 0.013ms라서 개선하지 않아도 된다.)</li>
</ul>
</li>
<li><code>Seq Scan</code> on courses c :
<ul>
<li><code>Course Seq scan</code> : <code>Full Table scan</code>을 한 뒤에, where <a href="http://c.name">c.name</a> like ‘Course 10%’로 필터링을 거친다. 이때, 대략 2만개의 Course 테이블을 하나하나 조회하기에, 비효율적이다.</li>
<li>이때 걸린 시간도 갑자기 5.612..13.701 ms(약 8ms)로 훅 뛰었다.</li>
<li>필터링을 거친 이후, 869개의 행이 남는다.</li>
</ul>
</li>
<li>Hash Join
<ul>
<li>필터링 거친 후 남은 869개의 행에 join을 시킨다. 조인조건은 c.sub_course_id = sc.sub_course_id이다.</li>
</ul>
</li>
<li><code>sort</code> :
<ul>
<li>order by c.closing_date로 인해, 정렬을 수행해준다.</li>
<li>MySQL과 달리, PostgreSQL은 Limit가 있는 경우, 전체 결과(869개)를 정렬하지 않고, 필요한 만큼(limit 10이라면 10개) 정렬하는 최적화기법을 사용한다. 이를 <code>top-N heapsort</code>라고 한다.</li>
<li>소요시간도 14.561..14.564 ms (약 0.003ms)이기에 개선할 사항이 없다.</li>
</ul>
</li>
<li><code>limit</code> : 상위 10개의 row를 선택해준다.</li>
</ul>
</li>
<li>
<p>성능개선을 위한 인덱스 추가</p>
<pre><code class="language-sql">-- courses 테이블의 name 칼럼에 대한 인덱스 추가
create index idx_courses_name on courses (name);

-- 추가한 인덱스 확인
select * from pg_indexes where tablename = 'courses';

</code></pre>
</li>
<li>
<p>데이터 조회해서 성능 체크</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/25346f0d-67ba-408a-99f2-e6e7216bd628/800c957d-2f10-4693-a32a-597fbeb0bd28/image.png" alt="image.png"></p>
<ul>
<li>하지만 소요시간은 늘지 않았다.</li>
</ul>
</li>
<li>
<p>실행계획 조회해보기</p>
<p>Limit  (cost=820.61..820.64 rows=10 width=577) (actual time=6.648..6.653 rows=10 loops=1)
-&gt;  Sort  (cost=820.61..822.29 rows=672 width=577) (actual time=6.640..6.644 rows=10 loops=1)
Sort Key: c.closing_date
Sort Method: top-N heapsort  Memory: 27kB
-&gt;  Hash Join  (cost=1.74..806.09 rows=672 width=577) (actual time=2.979..6.319 rows=869 loops=1)
Hash Cond: (c.sub_course_id = sc.sub_course_id)
-&gt;  <code>Seq Scan on courses c</code>  (cost=0.00..802.36 rows=672 width=69) (actual time=2.737..5.888 rows=869 loops=1)
Filter: ((name)::text ~~ 'Course 10%'::text)
Rows Removed by Filter: 21320
-&gt;  Hash  (cost=1.33..1.33 rows=33 width=524) (actual time=0.111..0.112 rows=33 loops=1)
Buckets: 1024  Batches: 1  Memory Usage: 10kB
-&gt;  Seq Scan on sub_courses sc  (cost=0.00..1.33 rows=33 width=524) (actual time=0.051..0.055 rows=33 loops=1)
Planning Time: 1.106 ms
Execution Time: 6.812 ms</p>
<ul>
<li>Course테이블의 name에 인덱스를 걸었기에, Full Table Scan 대신 Index Range Scan이 발생하리라 예상했는데, 변화가 없이 Seq Scan이 실행되었다.</li>
<li>이는, Postgresql 쿼리옵티마이저가 인덱스 테이블 대신 풀 테이블 스캔하는 것이 더 효율적이라고 판단한 것이기 때문이다.</li>
<li>예상되는 여러가지 원인 중, join과 where절이 결합되어 복잡한 쿼리 계획이 필요한 경우, 데이터베이스는 인덱스를 사용하지 않고 seq scan를 할 가능성이 있었다.</li>
</ul>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p>고정된 정렬기준 → 여기서는 기본정렬 기준인 closingDate</p>
<p>closingDate 칼럼은 기본 정렬 기준으로 자주 사용되었다. 그러나, 이 칼럼에 대해 인덱스를 적용할 때 몇가지 고려할 점이 있었다.</p>
<ul>
<li>단순한 쿼리에서 성능 향상 기대 : 단순히 order by closingDate limit 10과 같은 조회에서는 성능향상을 기대했다.</li>
<li>복합 쿼리에서 성능 저하 가능성 : 그러나, 동적 쿼리에서 where절과 order by절이 동시에 적용되면, 인덱스 범위 스캔이 아닌 인덱스 풀 스캔이 발생할 수 있어, 성능저하의 가능성이 있었다.</li>
<li>PostgreSQL에서의 최적화 : 1번 결과에서, SQL과 달리 PostgreSQL은 order by절과 limit가 함께 사용될 때, top-N heapsort를 활용해 인덱스를 활용하지 않고도 효율적으로 정렬을 수행한 결과를 확인했다.</li>
</ul>
<p>따라서 이 경우에도 인덱스를 적용하지 않기로 결론을 내렸다.</p>
</li>
</ol>
<h3>인덱스 적용 결과</h3>
<p>정적/동적 쿼리에 인덱스를 적용해 성능향상을 시키려 했지만, 예상과는 달리 인덱스의 성능 개선 효과를 얻지 못했다. PostgreSQL에서는 정적/동적 쿼리에서 특정 조건 하에 인덱스 스캔보다 풀 테이블 스캔이 더 적합하다고 판단했기 때문이었다. 따라서, 인덱스를 제거하는 것이 더 나은 선택이라 판단되어, 인덱스 추가를 포기하고 기존의 동적쿼리최적화 방식만 유지하기로 했다.</p>
<p>이를 통해, 동적쿼리에서는 쿼리의 특성에 따라 인덱스가 항상 성능을 향상시키는 것이 아니며, 쿼리 옵티마이저의 판단에 따라 적절한 접근법을 선택하는 것이 중요함을 알게 되었다.</p>
<!-- notionvc: 387add8c-ddff-4c86-a005-67a16642a76e -->