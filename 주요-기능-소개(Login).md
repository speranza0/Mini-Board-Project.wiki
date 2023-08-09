## 📌 Login
#### ✔️ 로그인
- 로그인 시 입력된 ID로 DB에 저장된 ID와 PW를 가져와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
- 샘플 계정 로그인 시 샘플 ID와 PW로 DB에 저장된 ID와 PW를 가져와 로그인 허용
- 로그인 성공 시 Session 생성 및 메인 페이지로 이동
#### 💻 code
<details>
<summary>UserController.java</summary>

```
@Slf4j
@Controller
@RequestMapping("/user")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping("/login")
    public String loginView(Model model, @RequestParam(value = "redirectURL", required = false) String redirectURL) {
        model.addAttribute("redirectURL", redirectURL);
        log.info("Get redirectURL = {}", redirectURL);
        return "user/login";
    }

    @PostMapping("/login")
    public String login(@ModelAttribute @Valid LoginParam.Request loginRequest, BindingResult bindingResult, @RequestParam(defaultValue = "/") String redirectURL, RedirectAttributes redirectAttributes, Model model, HttpServletRequest request) {

        try {
            UserVO loginUser = userService.login(loginRequest.getId(), loginRequest.getPassword());
            userService.updateLatestLogin(loginUser.getIdx());
            HttpSession session = request.getSession();
            session.setAttribute("loginUser", loginUser);
            log.info("redirectURL = {}", redirectURL);
            return "redirect:" + redirectURL;
        } catch (RuntimeException e) {
            model.addAttribute("exception", e.getMessage());
            return "user/login";
        }
    }

    @RequestMapping("/adminLogin")
    public String adminLogin(HttpServletRequest request) {
        UserVO admin = userService.login("admin", "123456");
        userService.updateLatestLogin(admin.getIdx());
        HttpSession session = request.getSession();
        session.setAttribute("loginUser", admin);
        return "redirect:/";
    }

    @RequestMapping("/testerLogin")
    public String testerLogin(HttpServletRequest request) {
        UserVO tester = userService.login("tester", "123456");
        userService.updateLatestLogin(tester.getIdx());
        HttpSession session = request.getSession();
        session.setAttribute("loginUser", tester);
        return "redirect:/";
    }

    @GetMapping("/logout")
    public String logout(HttpServletRequest request) {
        HttpSession session = request.getSession(false);
        if(session != null) {
            session.invalidate();
        }
        return "redirect:/";
    }
}
```
</details>