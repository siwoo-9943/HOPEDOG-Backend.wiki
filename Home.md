## 프로젝트 이름 (팀명): 희멍의 집🐶 ( NEXT LEVEL )

### 📚프로젝트 주제 

- **현대 사회에서 반려동물의 비중**이 증가함에 따라, **유기견 문제**와 **동물 복지**에 대한 관심이 커지고 있습니다. 
- **유기견의 수**가 늘어나면서 **사회적 비용**과 **복지 문제**가 심화되고 있으며, 이에 따라 **봉사의 중요성**이 더욱 강조되고 있습니다.
- 이러한 배경에서 **유기견 보호 및 입양 지원 플랫폼**을 개발하여, 유기견들이 새로운 가정을 찾을 수 있도록 돕고,
  **입양과 기부 활동**을 촉진하는 **온라인 커뮤니티**를 구축하였습니다. 
- 이 플랫폼은 **유기견 입양을 장려**하고, **사회적 책임을 실현하는 웹 서비스**를 통해
-  유기견 보호와 관련된 참여를 활성화하는 것을 목표로 합니다.

# 🐶 기능소개

#### 기본 CRUD : 글 쓰기,글 상세, 글 수정, 글 삭제, 글 신고

#### 댓글 CRUD : 댓글 쓰기, 댓글 보기, 댓글 수정, 댓글 삭제, 댓글 신고

#### 검색 기능 : 게시글 제목,닉네임(일반회원,센터회원) 검색 가능

#### 추가 기능 : 조회수 증가, 페이징처리

# 🐶 CODE

※ 커뮤니티와 카풀 코드가 동일하여 커뮤니티 코드만 공유하겠습니다.
<details>
  <summary>커뮤니티</summary>
  
  <details>
    <summary>커뮤니티 게시글</summary>
  <details>
    <summary>controller</summary>
<pre>
@Controller
@RequiredArgsConstructor
@Slf4j
@RequestMapping("/commu") // localhost:8060/commu
public class commuController {
    private final CommuService commuService;

    //게시글 목록
    @GetMapping("/main") // /commu/list 경로로 GET 요청을 받을 때
    public String getCommuList(HttpSession session, Model model) {
        // 세션에서 memberNo와 centerMemberNo를 가져옴
        Long memberNo = (Long) session.getAttribute("memberNo");
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");

        // 서비스에서 게시글 목록을 가져옴
        List<CommuDTO> commuList = commuService.getCommuList(session);

        // commuList가 비어있는지 확인
        if (commuList.isEmpty()) {
            System.out.println("게시글 목록이 비어있습니다.");
        } else {
            // 각 게시글의 작성자 정보를 출력하여 확인
            for (CommuDTO commu : commuList) {
                System.out.println("게시글 작성자 ID: " + commu.getCommuWriter() +
                        ", 일반회원 닉네임: " + commu.getMemberNickname() +
                        ", 센터회원 이름: " + commu.getCenterMemberName());
            }
        }

        model.addAttribute("commuList", commuList); // 모델에 데이터 추가
        model.addAttribute("memberNo", memberNo);
        model.addAttribute("centerMemberNo", centerMemberNo);

        System.out.println("컨트롤러 글목록회원" + memberNo + ", 센터회원" + centerMemberNo);
        return "commu/commu-main"; // 뷰 이름을 반환
    }

    //카테고리 분류
    @GetMapping("/filter")
    public String filterCommu(@RequestParam("cate") String cate, Model model,HttpSession session) {

        List<CommuDTO> commuList = commuService.getCommuListByCate(cate);
        //commuService에 있는 commuList cate 가져옴
        Long memberNo = (Long) session.getAttribute("memberNo");
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        //session에서 회원no 가져옴
        //가져온 게시글 목록,회원정보 모델에 추가
        model.addAttribute("commuList", commuList);
        model.addAttribute("selectedCate", cate);
        model.addAttribute("memberNo", memberNo);
        model.addAttribute("centerMemberNo", centerMemberNo);

        // 콘솔에 출력
        System.out.println("Selected Category: " + cate);
        System.out.println("Posts Count: " + commuList.size());

        return "commu/commu-main"; // 뷰 이름 반환
    }

    //인기게시글
    @GetMapping("/good")
    public String getGoodCommuList(Model model, @SessionAttribute(name = "memberNo", required = false) Long memberNo,
                                   @SessionAttribute(name = "centerMemberNo", required = false) Long centerMemberNo) {
        List<CommuDTO> commuList = commuService.cateCommuGood();
        //commuService에서 조회수 많은 게시글 가져옴
        model.addAttribute("commuList", commuList);
        //모델에 추가

        // memberNo 또는 centerMemberNo가 있으면 글쓰기 버튼을 보이게
        model.addAttribute("memberNo", memberNo);
        model.addAttribute("centerMemberNo", centerMemberNo);

        return "commu/commu-main";
    }


    //검색
    @GetMapping("/main/search")
    public String search(@RequestParam(value = "searchType") String searchType,
                         @RequestParam(value = "keyword") String keyword,
                         Model model) {
        // 검색 조건에 맞는 결과 가져오기
        List<CommuDetailDTO> commuList = null;

        // 검색 조건에 따라 처리
        //검색 조건 - 제목, 센터회원이름 ,일반회원 닉네임
        if ("commuTitle".equals(searchType)) {
            commuList = commuService.commuSearch(keyword, null, null);  // 제목 검색
        } else if ("memberNickname".equals(searchType)) {
            commuList = commuService.commuSearch(null, keyword, null);  // 닉네임 검색
        } else if ("centerMemberName".equals(searchType)) {
            commuList = commuService.commuSearch(null, null, keyword);  // 센터명 검색
        }

        // 검색 결과 모델에 결과 추가
        model.addAttribute("commuList", commuList);
        model.addAttribute("searchType", searchType);
        model.addAttribute("keyword", keyword);

        return "commu/commu-main"; // 검색 목록페이지 반환
    }


    //게시글 상세
    @GetMapping("/post/{commuNo}")
    public String getCommuDetail(@PathVariable("commuNo") Long commuNo, Model model, HttpSession session) {

        // 조회수 증가
        CommuDTO commuDTO = new CommuDTO();
        commuDTO.setCommuNo(commuNo);
        commuService.commuGood(commuDTO); //commuService에서 조회수 증가 호출

        // 세션에서 memberNo 및 centerMemberNo 가져오기
        Long memberNo = (Long) session.getAttribute("memberNo");
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        System.out.println("컨트롤러 게시글 멤버 : " + memberNo);
        System.out.println("컨트롤러 게시글 센터:" + centerMemberNo);
        //commuDetailList에서 commuNo에 대한 정보 가져옴
        List<CommuDetailDTO> commuDetailList = commuService.selectCommuByNo(commuNo);
        System.out.println("컨트롤러리스트 :"+ commuNo);

        //댓글
        //게시글에 대한 댓글 목록 가져오기
        List<CommuCommentDTO> commuCommentList = commuService.getcommuComment(commuNo);
        System.out.println("컨트롤러 댓글 commuCommentList : " + commuCommentList);


        // model에 추가
        model.addAttribute("memberNo", memberNo);
        model.addAttribute("centerMemberNo", centerMemberNo);
        model.addAttribute("commuDetailList", commuDetailList);
        model.addAttribute("commuCommentList", commuCommentList);

        return "commu/commu-post"; // 게시글 상세 페이지로 이동
    }

    //글작성
    @GetMapping("/commuWrite")
    public String commuWrite(HttpSession session, Model model) {
        // 세션에서 centerMemberNo와 memberNo 가져오기
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo"); // 일반회원 ID 가져오기

        // 모델에 센터회원 번호와 일반회원 번호 추가
        model.addAttribute("centerMemberNo", centerMemberNo);
        model.addAttribute("memberNo", memberNo); // 일반회원 번호 추가
        System.out.println("컨트롤러 센터멤버" + centerMemberNo);
        System.out.println("컨트롤러멤버" + memberNo);

        return "commu/commu-post-write"; // 게시글 작성 페이지 템플릿 반환
    }

    // 커뮤니티 글 등록 처리
    @PostMapping("/commurequestRegi")
    public String postCommuWrite(@SessionAttribute(name = "memberNo", required = false) Long memberNo,
                                 @SessionAttribute(name = "centerMemberNo", required = false) Long centerMemberNo,
                                 //세션에 저장된 memberNo,centerMemberNo 조회
                                 CommuDTO commuDTO) {
        //변수 writerNo으로 사용사 설정,centermemberNo또는 memberNo으로
        Long writerNo = memberNo != null ? memberNo : centerMemberNo;
        if (writerNo == null) {
            throw new IllegalArgumentException("로그인 상태가 필요합니다.");
        }

        commuDTO.setCommuWriter(writerNo);  // commuWriter에 세션에서 가져온 ID 설정
        System.out.println("컨트롤러 writerNo :" + writerNo);
        //commuService 글 작성 호출
        commuService.writePost(commuDTO);
        Long commuNo = commuDTO.getCommuNo();
        return "redirect:/commu/post/" + commuNo;
    }

    //글 수정페이지로 이동
    @GetMapping("/commuModify")
    public String commuModify(@RequestParam("commuNo") Long commuNo, HttpSession session,Model model){
        //commuNo에 해당하는 게시글 상세정보 가져오기
        List<CommuDetailDTO> commuDetailList = commuService.selectCommuByNo(commuNo);
        //session에서 센터회원 , 일반회원 가져오기
        Long centerMemberNo =(Long) session.getAttribute("centerMemberNo");
        Long memberNo =(Long) session.getAttribute("memberNo");
        System.out.println("컨트롤러 글 수정 :" + commuDetailList);

        //모델에 데이터 추가(뷰에서 사용할 데이터 전달)
        model.addAttribute("commuDetailList", commuDetailList);
        model.addAttribute("centerMemberNo",centerMemberNo);
        model.addAttribute("memberNo", memberNo);

        //글 수정 html 뷰 페이지 반환
        return "commu/commu-post-rewrite";
    }


    //커뮤니티 글 수정등록
    @PostMapping("/commuModifyRegi")
    public String commuModify(@DateTimeFormat(pattern = "yyyy-MM-dd") CommuDetailDTO commuDetailDTO){
        //수정된 게시글 정보를 commuService에 전달하여 처리
        commuService.commuModify(commuDetailDTO);
        // 글 등록 후 commuNo를 얻어와서 리다이렉트 URL에 포함시킴
        Long commuNo = commuDetailDTO.getCommuNo(); // commuDetailDTO에서 commuNo를 가져옴

        //수정 완료되면 커뮤니티 글 상세페이지로 이동
        return "redirect:/commu/post/"+ commuNo;

    }

    //글 삭제
    @DeleteMapping("/commuDelete/{commuNo}")
    public ResponseEntity<String> commuDelete(@PathVariable("commuNo") Long commuNo) {
        System.out.println("컨트롤러 글삭제:" + commuNo);

        //삭제할 commuNo을 DTO에 설정
        CommuDetailDTO commuDetailDTO = new CommuDetailDTO();
        commuDetailDTO.setCommuNo(commuNo);

        //commuService에서 삭제 처리
        boolean isDeleted = commuService.commuDelete(commuDetailDTO);  // 삭제 성공 여부 확인

        if (isDeleted) {
            return ResponseEntity.ok("삭제되었습니다.");
        } else {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body("삭제에 실패했습니다.");
        }
    }

    //글 신고
    @GetMapping("/commuReport")
    public String postCommuReport(@RequestParam("commuNo") Long commuNo, //게시글 번호
                                  @RequestParam("reportContent") String reportContent, //신고내용
                                  //@RequestParam -commuNo을 쉽게 파라미터에 전달할 수 있게 해줌
                                  HttpSession session, //회원 세션 정보
                                  RedirectAttributes redirectAttributes) { //리다이렉트 후 속성 추가하는 객체

        //세션에서 로그인 된 사용자 정보 가져오기
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo");

        System.out.println("확인" + reportContent);
        System.out.println("확인" + commuNo);

        // 신고 DTO 생성 및 필드 설정
        CommuReportDTO commuReportDTO = new CommuReportDTO();
        commuReportDTO.setReportWriter(centerMemberNo != null ? centerMemberNo : memberNo); // 작성자 제외 모든 회원이 신고 가능하도록
        commuReportDTO.setReportContent(reportContent);//신고내용 설정
        commuReportDTO.setReportContentNo(commuNo); // 신고 대상 글 번호 설정

        // 신고 서비스 호출
        commuService.commuReport(commuReportDTO);

        // 게시글 신고 메시지를 플래시 속성으로 추가
        redirectAttributes.addFlashAttribute("ContentreportSuccess", true);

        return "redirect:/commu/post/" + commuNo; //게시글 상세페이지로 이동

    }
</pre>
  </details>
<details>
    <summary>service</summary>
<pre>
@Service
@Transactional
@RequiredArgsConstructor
public class CommuService {

    private final CommuMapper commuMapper;

    //목록 조회 메서드
    public List<CommuDTO> getCommuList(HttpSession session) { //mapper의 getCommuList 메서드 호출
        List<CommuDTO> commuList = commuMapper.commuCatalog();
        //List<CommuDTO>에 저장

        // 세션에서 로그인한 회원 정보를 가져옴
        Long memberNo = (Long) session.getAttribute("memberNo");
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");

        // 각 게시글 작성자 확인
        for (CommuDTO commu : commuList) {
            Long writerNo = commu.getCommuWriter(); // 작성자 ID

            if (writerNo % 2 == 0) { // 작성자 ID가 짝수일 때
                // 센터회원인 경우 작성자 센터회원 정보 조회
                CenterMemberDTO centerMember = commuMapper.commuCenterMemberByNo(writerNo);
                if (centerMember != null) { // 센터회원 정보가 존재할 때
                    // 센터회원 이름 보여주기
                    commu.setCenterMemberName(centerMember.getCenterMemberName());
                    commu.setCenterMemberNo(writerNo); // 센터회원 번호 설정
                }
            } else { // 작성자 ID가 홀수일 때
                // 일반회원으로
                MemberDTO member = commuMapper.commuMemberByNo(writerNo);
                if (member != null) { // 일반회원 정보가 존재할 때
                    commu.setMemberNickname(member.getMemberNickname());
                    commu.setMemberNo(writerNo); // 일반회원 번호 설정
                }
            }
        }

        return commuList;
    }

    //게시글 클릭시마다 조회수 +1
    public void commuGood(CommuDTO commuDTO) {
        commuMapper.commuGood(commuDTO);
    }


    //인기 게시글 따로 보여주는
    public List<CommuDTO> cateCommuGood() {
        return commuMapper.findCateByGood(); // 인기 게시글을 조회하는 메서드로 수정
    }

    // 카테고리별 게시글 조회
    public List<CommuDTO> getCommuListByCate(String cate) {
        List<CommuDTO> commuList = commuMapper.findCate(cate); // 카테고리별 게시글 조회

        // 각 게시글 작성자 확인
        for (CommuDTO commu : commuList) {
            Long writerNo = commu.getCommuWriter(); // 작성자 ID

            if (writerNo % 2 == 0) { // 작성자 ID가 짝수일 때
                // 센터회원인 경우 작성자 센터회원 정보 조회
                CenterMemberDTO centerMember = commuMapper.commuCenterMemberByNo(writerNo);
                if (centerMember != null) { // 센터회원 정보가 존재할 때
                    // 센터회원 이름과 번호 세팅
                    commu.setCenterMemberName(centerMember.getCenterMemberName());
                    commu.setCenterMemberNo(writerNo); // 센터회원 번호 설정
                }
            } else { // 작성자 ID가 홀수일 때
                // 일반회원으로
                MemberDTO member = commuMapper.commuMemberByNo(writerNo);
                if (member != null) { // 일반회원 정보가 존재할 때
                    commu.setMemberNickname(member.getMemberNickname());
                    commu.setMemberNo(writerNo); // 일반회원 번호 설정
                }
            }
        }

        return commuList; // commuList 반환
    }

    //검색
    public List<CommuDetailDTO> commuSearch(String commuTitle, String memberNickname, String centerMemberName) {
        //커뮤니티 제목,작성자(작성자-일반회원,센터회원 닉네임 가져옴)
        return commuMapper.commuSearch(commuTitle, memberNickname, centerMemberName);
    }








    //게시글 상세
    public List<CommuDetailDTO> selectCommuByNo(Long commuNo) { //커뮤no 조회
        return commuMapper.selectCommuByNo(commuNo);
    }

    //댓글 불러오기
    public List<CommuCommentDTO> getcommuComment(Long commuNo) {
        return commuMapper.commuComment(commuNo);
    }



    // 게시글 작성
    public void writePost(CommuDTO commuDTO) {
        // 작성자 ID가 null인지 확인
        if (commuDTO.getCommuWriter() == null) {
            throw new IllegalArgumentException("작성자 ID가 필요합니다.");
        }

        // 작성자가 일반회원인지 센터회원인지 확인
        Long writerNo = commuDTO.getCommuWriter(); // writerNo 변수 선언

        if (writerNo % 2 == 0) { // 짝수일 때 센터회원
            CenterMemberDTO centerMember = commuMapper.commuCenterMemberByNo(writerNo);
            if (centerMember != null) { //센터회원 정보가 존재하는 경우
                commuDTO.setCenterMemberName(centerMember.getCenterMemberName());
            }
        } else { // 홀수일 때 일반회원
            MemberDTO member = commuMapper.commuMemberByNo(writerNo);
            if (member != null) {
                commuDTO.setMemberNickname(member.getMemberNickname());
            }
        }

        // 작성 날짜 및 수정 날짜 설정
        //현재 날짜 생성 후 게시글 등록일과 수정일에 설정
        Date now = new Date();
        commuDTO.setCommuRegiDate(now); //등록날짜 설정
        commuDTO.setCommuUpdateDate(now);//수정날짜 설정

        // DB에 게시글 저장
        commuMapper.insertWrite(commuDTO);
    }

    //게시글 수정
    public void commuModify(CommuDetailDTO commuDetailDTO){ //commuDetailDTO사용
        commuMapper.commuModify(commuDetailDTO); //commuMapper 호출
    }

    //게시글 삭제
    public boolean commuDelete(CommuDetailDTO commuDetailDTO) {
        commuMapper.commuDelete(commuDetailDTO);

        return true;
    }

    //게시글 신고
    public void commuReport(CommuReportDTO commuReportDTO) {
        commuMapper.commuReport(commuReportDTO);
    }
</pre>

  </details>

  </details>


  <details>
    <summary>커뮤니티 댓글</summary>
  <details>
    <summary>controller</summary>
<pre>
//댓글 등록
    @PostMapping("/commuCommentRegi")
    public String commuComentWrite(HttpSession session, CommuCommentDTO commuCommentDTO) {
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo");

        commuCommentDTO.setCommuCommentWriter(centerMemberNo != null ? centerMemberNo : memberNo);

        Long commuNo = commuCommentDTO.getCommuNo();

        commuService.commuCommentRegi(commuCommentDTO);
        return "redirect:/commu/post/" + commuNo;
    }

    //댓글 수정
    @PostMapping("/commuCommentModi")
    public String commuCommentModi(HttpSession session, CommuCommentDTO commuCommentDTO,
                                   @RequestParam("commuNo") Long commuNo) {
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo");

        // 댓글 작성자 설정
        commuCommentDTO.setCommuCommentWriter(centerMemberNo != null ? centerMemberNo : memberNo);

        // 댓글 수정 서비스 호출
        commuService.commuCommentModi(commuCommentDTO);

        // 댓글 수정 후 상세페이지로 리디렉션 (댓글 수정 후 댓글 목록을 갱신하려면 redirect가 아닌 새 댓글을 가져오는 방식도 고려)
        return "redirect:/commu/post/" + commuNo;
    }

    //댓글 삭제
    @PostMapping("/commuCommentDelete")
    public String commuCommentDelete(HttpSession session, CommuCommentDTO commuCommentDTO,
                                    @RequestParam("commuNo")Long commuNo,
                                    @RequestParam("commuCommentNo") Long commuCommentNo) {
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo");

        //댓글작성자설정
        commuCommentDTO.setCommuCommentWriter(centerMemberNo != null ? centerMemberNo : memberNo);
        commuCommentDTO.setCommuCommentNo(commuCommentNo);

        commuService.commuCommentDelete(commuCommentDTO);

        return "redirect:/commu/post/" + commuNo;
    }

    //댓글 신고
    @GetMapping("/commuCommentReport")
    public String commuCommentReport(HttpSession session, CommuReportDTO commuReportDTO,
                                    @RequestParam("commuCommentNo") Long commuCommentNo,
                                    @RequestParam("commuNo") Long commuNo,
                                    @RequestParam("reportComment") String reportComment,RedirectAttributes redirectAttributes) {
        Long centerMemberNo = (Long) session.getAttribute("centerMemberNo");
        Long memberNo = (Long) session.getAttribute("memberNo");

        commuReportDTO.setReportWriter(centerMemberNo != null ? centerMemberNo : memberNo);
        commuReportDTO.setReportComment(reportComment);
        commuReportDTO.setReportCommentNo(commuCommentNo);
        commuReportDTO.setReportContentNo(commuNo);

        commuService.commuCommentReport(commuReportDTO);

        // 게시글 신고 메시지를 플래시 속성으로 추가
        redirectAttributes.addFlashAttribute("ContentreportSuccess", true);

        return "redirect:/commu/post/" + commuNo; // 상세페이지로 이동
    }

}
</pre>
  </details>
  <details>
    <summary>service</summary>
<pre>
//댓글 등록
    public void commuCommentRegi(CommuCommentDTO commuCommentDTO) {
        commuMapper.commuCommentRegi(commuCommentDTO);
    }

    //댓글 수정
    public void commuCommentModi(CommuCommentDTO commuCommentDTO) {
        commuMapper.commuCommentModi(commuCommentDTO);
    }

//    댓글 삭제
    public void commuCommentDelete(CommuCommentDTO commuCommentDTO) {
        commuMapper.commuCommentDelete(commuCommentDTO);
    }

    //댓글 신고
    public void commuCommentReport(CommuReportDTO commuReportDTO){
        commuMapper.commuCommentReport(commuReportDTO);
    }

</pre>
  </details>
  </details>
<details>
    <summary>TestCode</summary>
<details>
    <summary>mapper</summary>
<pre>
@SpringBootTest // 모든 빈을 로드하여 통합 테스트 환경을 구성
@Transactional // 각 테스트 종료 시 데이터베이스 상태를 원래대로 롤백
@Slf4j // 로깅 기능을 제공하는 Lombok 애노테이션
class CommuMapperTest {

    @Autowired
    CommuMapper commuMapper;

    @Test
    void commuCatalogTest() { //게시글 목록
        List<CommuDTO> commuList = commuMapper.commuCatalog();
        assertThat(commuList).isNotNull();
        assertThat(commuList.size()).isGreaterThan(0);

        CommuDTO firstCommu = commuList.get(0);
        assertThat(firstCommu.getCommuTitle()).isNotEmpty();
        assertThat(firstCommu.getMemberNickname()).isNotNull();

        log.info("첫 번째 게시글: {}", firstCommu);
    }

    @Test
    void findCateTest() { //카테고리별 게시글 조회 테스트
        String category = "봉사후기"; // 테스트할 카테고리
        List<CommuDTO> commuList = commuMapper.findCate(category);

        assertThat(commuList).isNotNull();
        assertThat(commuList.size()).isGreaterThan(0);

        // 카테고리가 올바르게 필터링되었는지 확인
        for (CommuDTO commu : commuList) {
            assertThat(commu.getCommuCate()).isEqualTo(category);
        }

        log.info("카테고리별 게시글 조회: {}", commuList);
    }

    @Test
    void commuGoodTest() { //클릭시 조회수 +1
        CommuDTO commuDTO = new CommuDTO();
        commuDTO.setCommuNo(1L); // 테스트할 게시글 번호
        commuMapper.commuGood(commuDTO);

        // 게시글 조회 후 조회수가 증가했는지 확인 (단, 실제 데이터베이스 상태를 체크하려면 추가 로직 필요)
        CommuDetailDTO updatedCommu = commuMapper.selectCommuByNo(1L).get(0);
        assertThat(updatedCommu.getCommuGood()).isGreaterThan(0);

        log.info("게시글 조회수 증가 후: {}", updatedCommu);
    }

}
</pre>
</details>
<details>
    <summary>service</summary>
<pre>
@SpringBootTest
@Slf4j
class CommuServiceTest {

    @MockBean
    private CommuMapper commuMapper;

    @Autowired
    private CommuService commuService;

    private MockHttpSession session;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
        session = new MockHttpSession();
    }

    @Test
    void getCommuListTest() {
        // 1. 테스트용 게시글 데이터 준비
        List<CommuDTO> mockCommuList = new ArrayList<>();
        CommuDTO commu1 = new CommuDTO();
        commu1.setCommuWriter(1L); // 일반 회원 작성
        commu1.setCommuTitle("일반회원 작성 글");
        mockCommuList.add(commu1);

        CommuDTO commu2 = new CommuDTO();
        commu2.setCommuWriter(2L); // 센터 회원 작성
        commu2.setCommuTitle("센터회원 작성 글");
        mockCommuList.add(commu2);

        // 2. Mock Mapper 반환값 정의
        when(commuMapper.commuCatalog()).thenReturn(mockCommuList);

        // 3. 일반 회원 정보 반환 Mock 설정
        MemberDTO mockMember = new MemberDTO();
        mockMember.setMemberNickname("일반회원 닉네임");
        when(commuMapper.commuMemberByNo(1L)).thenReturn(mockMember);

        // 4. 센터 회원 정보 반환 Mock 설정
        CenterMemberDTO mockCenterMember = new CenterMemberDTO();
        mockCenterMember.setCenterMemberName("센터회원 이름");
        when(commuMapper.commuCenterMemberByNo(2L)).thenReturn(mockCenterMember);

        // 5. 서비스 호출
        log.info("시작");
        List<CommuDTO> resultList = commuService.getCommuList(session);

        // 6. 결과 디버깅 출력
        log.info("결과");
        for (CommuDTO commu : resultList) {
            log.info("Title: {}, Writer: {}, MemberNickname: {}, CenterMemberName: {}",
                    commu.getCommuTitle(),
                    commu.getCommuWriter(),
                    commu.getMemberNickname(),
                    commu.getCenterMemberName());
        }

        // 7. 검증
        assertThat(resultList).isNotNull();
        assertThat(resultList).hasSize(2);

        // 첫 번째 게시글 검증 (일반 회원 작성)
        CommuDTO result1 = resultList.get(0);
        assertThat(result1.getCommuTitle()).isEqualTo("일반회원 작성 글");
        assertThat(result1.getMemberNickname()).isEqualTo("일반회원 닉네임");
        assertThat(result1.getCenterMemberName()).isNull(); // 센터 회원 정보가 없어야 함

        // 두 번째 게시글 검증 (센터 회원 작성)
        CommuDTO result2 = resultList.get(1);
        assertThat(result2.getCommuTitle()).isEqualTo("센터회원 작성 글");
        assertThat(result2.getCenterMemberName()).isEqualTo("센터회원 이름");
        assertThat(result2.getMemberNickname()).isNull(); // 일반 회원 정보가 없어야 함

        // Mapper 호출 횟수 검증
        verify(commuMapper, times(1)).commuCatalog();
        verify(commuMapper, times(1)).commuMemberByNo(1L);
        verify(commuMapper, times(1)).commuCenterMemberByNo(2L);
        
    }
}

</pre>
</details>
<details>
    <summary>controller</summary>
<pre>
@WebMvcTest(CarController.class)  // 테스트하려는 컨트롤러 클래스를 지정
class CarControllerTest {

    @Autowired
    private MockMvc mockMvc;  // MockMvc는 Spring MVC 컨트롤러를 테스트하는 데 사용

    @MockBean
    private CarService carService;  // CarService를 모킹하여 의존성 주입

    @MockBean
    private HttpSession session;  // HttpSession을 모킹하여 세션을 테스트

    private List<CarDTO> carList;  // 테스트 데이터로 사용할 CarDTO 리스트

    @BeforeEach
    void setUp() {
        // 테스트 실행 전마다 호출되어 Mock 데이터를 준비
        CarDTO car1 = new CarDTO();
        car1.setCarWriter(1L);  // car1의 carWriter를 Long 타입으로 설정
        car1.setMemberNickname("닉네임1");
        car1.setCenterMemberName("센터이름1");

        CarDTO car2 = new CarDTO();
        car2.setCarWriter(2L);  // car2의 carWriter를 Long 타입으로 설정
        car2.setMemberNickname("닉네임2");
        car2.setCenterMemberName("센터이름2");

        carList = Arrays.asList(car1, car2);  // car1과 car2를 리스트에 추가
    }

    @Test
    @WithMockUser  // 인증된 사용자로 모의 처리
    void carListTest_WithData() throws Exception {
        // carService.getCarList를 호출했을 때 carList가 반환되도록 설정
        when(carService.getCarList(any(HttpSession.class))).thenReturn(carList);

        // "/car/main" URL로 GET 요청을 보내고 세션에 memberNo와 centerMemberNo를 추가
        mockMvc.perform(get("/car/main")
                        .sessionAttr("memberNo", 1L)  // 세션에 memberNo 추가
                        .sessionAttr("centerMemberNo", 100L)  // 세션에 centerMemberNo 추가
                        .contentType(MediaType.TEXT_HTML))  // HTML 형식으로 요청
                .andExpect(status().isOk())  // HTTP 상태 코드 200(OK)을 예상
                .andExpect(view().name("volun/car/volun-car-main"))  // 반환되는 뷰 이름을 확인
                .andExpect(model().attributeExists("carList"))  // carList 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("carList", carList))  // carList 속성 값이 carList와 일치하는지 확인
                .andExpect(model().attributeExists("memberNo"))  // memberNo 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("memberNo", 1L))  // memberNo 속성 값이 1L과 일치하는지 확인
                .andExpect(model().attributeExists("centerMemberNo"))  // centerMemberNo 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("centerMemberNo", 100L));  // centerMemberNo 속성 값이 100L과 일치하는지 확인
    }

    @Test
    @WithMockUser  // 인증된 사용자로 모의 처리
    void carListTest_NoData() throws Exception {
        // carService.getCarList를 호출했을 때 빈 리스트를 반환하도록 설정
        when(carService.getCarList(any(HttpSession.class))).thenReturn(Collections.emptyList());

        // "/car/main" URL로 GET 요청을 보내고 세션에 memberNo와 centerMemberNo를 추가
        mockMvc.perform(get("/car/main")
                        .sessionAttr("memberNo", 1L)  // 세션에 memberNo 추가
                        .sessionAttr("centerMemberNo", 100L)  // 세션에 centerMemberNo 추가
                        .contentType(MediaType.TEXT_HTML))  // HTML 형식으로 요청
                .andExpect(status().isOk())  // HTTP 상태 코드 200(OK)을 예상
                .andExpect(view().name("volun/car/volun-car-main"))  // 반환되는 뷰 이름을 확인
                .andExpect(model().attributeExists("carList"))  // carList 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("carList", Collections.emptyList()))  // carList 속성 값이 빈 리스트와 일치하는지 확인
                .andExpect(model().attributeExists("memberNo"))  // memberNo 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("memberNo", 1L))  // memberNo 속성 값이 1L과 일치하는지 확인
                .andExpect(model().attributeExists("centerMemberNo"))  // centerMemberNo 속성이 모델에 존재하는지 확인
                .andExpect(model().attribute("centerMemberNo", 100L));  // centerMemberNo 속성 값이 100L과 일치하는지 확인
    }
}

</pre>
</details>
</details>


