# Teardown · Cursor (Anysphere)

Họ tên: Bùi Mạnh Linh  
Mã học viên: 2A202603539 
Vì sao chọn sản phẩm này: Tôi dùng Cursor thường xuyên cho các task lập trình hằng ngày, gắn bó với nó từ những ngày đầu ra mắt, và gần đây đã chuyển phần lớn việc sang Claude Code. Chính trải nghiệm đó đặt ra câu hỏi của bài: khi hãng model tự làm công cụ code, lớp bọc của Cursor còn lại gì?

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
|---|---|---|---|---|
| 11/2024 | Mua lại Supermaven để làm lại model Tab (gợi ý code) | Cursor vừa gọi vốn Series A $60M do a16z dẫn (08/2024), đang cạnh tranh trực diện với GitHub Copilot; Claude 3.5 Sonnet đang là model code mạnh nhất | Lần đầu Cursor mua hẳn một đội làm model, chuyển từ "gọi model người khác" sang tự làm model cho phần gõ code hằng ngày | [Cursor blog](https://cursor.com/blog/supermaven) · [TechCrunch](https://techcrunch.com/2024/11/12/anysphere-acquires-supermaven-to-beef-up-cursor) |
| 06/2025 | Đổi giá: gói Pro $20 chuyển từ giới hạn số request sang giới hạn theo compute, thêm gói Ultra $200; sau đó phải xin lỗi và hoàn tiền | Model mới chạy agent dài, đốt nhiều token mỗi request; Anthropic đã ra Claude Code (02/2025), OpenAI ra Codex (05/2025) | Lộ rõ Cursor phụ thuộc chi phí model của hãng khác: giá model tăng thì biên lợi nhuận và lòng tin của người dùng đều bị ảnh hưởng | [Cursor blog](https://cursor.com/blog/june-2025-pricing) · [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/) |
| 10/2025 | Ra Cursor 2.0 cùng Composer, model code tự làm đầu tiên, và giao diện chạy nhiều agent song song | Claude Code và Codex đã thành đối thủ thật; giao diện "chat cạnh code" không còn là điểm khác biệt | Cursor đổi từ "editor có AI" sang "nơi điều phối agent", và giảm phụ thuộc vào model của Anthropic/OpenAI | [Cursor blog](https://cursor.com/blog/2-0) · [VentureBeat](https://venturebeat.com/ai/vibe-coding-platform-cursor-releases-first-in-house-llm-composer-promising) |
| 03/2026 | Ra Composer 2, được quảng bá là ngang hoặc hơn Claude Opus 4.6 trong một số bài đo code | Cursor vừa gọi vốn Series D $2.3B ở mức định giá $29.3B (11/2025); các hãng model liên tục ra model code mới | Model riêng trở thành trụ cột sản phẩm chứ không còn là thử nghiệm; Cursor cạnh tranh ở cả lớp model | [Cursor blog](https://cursor.com/blog/composer-2) · [VentureBeat](https://venturebeat.com/technology/cursors-new-coding-model-composer-2-is-here-it-beats-claude-opus-4-6-but) |
| 06–08/2026 | Bán công ty cho SpaceX với giá $60B bằng cổ phiếu (công bố 16/06, hoàn tất 14/08); đội Cursor nhập vào SpaceXAI (xAI cũ) để làm Grok | SpaceX vừa IPO; mảng AI của SpaceX (xAI) đang tụt sau các phòng lab lớn về code | Cursor từ "đứng trên model của người khác" thành một phần của hãng model, tức trả lời câu hỏi bài lab bằng cách gia nhập hãng model | [Cursor blog](https://cursor.com/blog/joining-spacex) · [TechCrunch](https://techcrunch.com/2026/06/16/spacex-to-acquire-cursor-for-60b-in-stock-days-after-blockbuster-ipo/) · [SEC 8-K](https://www.sec.gov/Archives/edgar/data/0001181412/000162828026066482/spaceexplorationtechnologi.htm) |

## §2. JTBD và bốn lực

**Người dùng chính:** lập trình viên làm task hằng ngày (sửa bug, thêm tính năng, refactor) trên một codebase có sẵn, không phải người không biết code muốn dựng app từ đầu.

**JTBD:** "Khi tôi nhận một task lập trình trên codebase đang có, tôi muốn mô tả việc cần làm bằng lời và để AI tự hiểu ngữ cảnh của cả repo rồi sửa thẳng vào nhiều file, để xong task nhanh hơn mà không phải tự gõ từng dòng hay copy-paste code qua lại."

**Cách cũ:** Trước Cursor, tôi không dùng AI agent nào (lúc đó chưa có). Cách làm là copy đoạn code sang ChatGPT, hỏi, rồi copy câu trả lời về editor và tự sửa cho khớp với phần còn lại của dự án. Người khác thì dùng VS Code kèm GitHub Copilot, nhưng Copilot lúc đó chủ yếu gợi ý từng dòng, không sửa được nhiều file theo một yêu cầu.

**Bốn lực (lúc chuyển từ cách cũ sang Cursor):**

| Lực | Cụ thể | Bằng chứng |
|---|---|---|
| Đẩy | Copy-paste với ChatGPT mất ngữ cảnh: ChatGPT không thấy các file khác, nên code trả về hay lệch tên biến, lệch cấu trúc; mỗi lần sửa phải dán lại từ đầu | Trải nghiệm của tôi |
| Kéo | AI nằm ngay trong editor, đọc được cả repo, sửa thẳng nhiều file và cho xem diff để duyệt; Tab gợi ý cả đoạn sửa tiếp theo. Là bản fork của VS Code nên giữ nguyên extension, phím tắt, giao diện | [Cursor 2.0](https://cursor.com/blog/2-0), [Supermaven / Tab](https://cursor.com/blog/supermaven) |
| Thói quen | Cả team tôi trước khi có Cursor đều tự gõ từng dòng code; gặp task chưa biết làm thì tự tra (Google, StackOverflow, tài liệu) rồi tự viết. Thói quen "tự viết thì mới yên tâm" giữ mọi người ở cách cũ | Quan sát team của tôi |
| Nỗi lo | AI sửa sai hoặc sửa tràn sang chỗ không liên quan; thời kỳ đầu "code tay còn nhanh hơn"; chi phí khó đoán sau đợt đổi giá 06/2025 (hết lượt, hoá đơn bất ngờ); gửi code của công ty lên cloud | Trải nghiệm của tôi; [Trustpilot 1 sao](https://www.trustpilot.com/review/cursor.com?page=1); [forum: hết quota sau 6 ngày](https://forum.cursor.com/t/feedback-on-cursor-pro-quota-reached-in-only-6-days/149308); [Cursor xin lỗi về giá](https://cursor.com/blog/june-2025-pricing) |

**Lực mạnh nhất: lực kéo.** Lúc Cursor ra đời, nó là chỗ đầu tiên đặt AI vào đúng nơi code đang nằm, nên lực kéo đủ thắng cả thói quen lẫn nỗi lo, dù thời kỳ đầu AI còn "không thông minh lắm".

**Điểm đáng chú ý: bốn lực này đang quay ngược lại Cursor.** Bản thân tôi đã chuyển phần lớn việc sang Claude Code:

| Lực | Từ Cursor sang Claude Code |
|---|---|
| Đẩy | Cursor hay sửa tràn, dễ hết lượt, giá khó đoán |
| Kéo | Claude Code dùng model mạnh nhất của chính Anthropic, làm task dài trơn tru hơn; nhiều người dùng mô tả cùng một model nhưng chạy trong Claude Code ít phải làm lại hơn ([Product Hunt](https://www.producthunt.com/p/general/cursor-or-claude-code), [DEV](https://dev.to/akromdev/cursor-vs-claude-code-why-i-switched-after-a-500-bill-33jp)) |
| Thói quen | Yếu: Claude Code chạy trong terminal hoặc ngay trong VS Code, nên không mất editor quen thuộc; nhiều người dùng cả hai ([Cursor forum](https://forum.cursor.com/t/cursor-vs-claude-code-which-ux-you-prefer-and-why/116334)) |
| Nỗi lo | Đắt hơn và tốn token hơn (trải nghiệm của tôi) |

Lực kéo vẫn mạnh nhất, nhưng giờ nó kéo người dùng **rời** Cursor, vì nó đến từ chất lượng model, thứ Cursor không sở hữu (Composer là nỗ lực giành lại lớp này, xem §3). Lực thói quen giữ người dùng ở lại thì yếu, vì Cursor xây trên VS Code, nên rời Cursor gần như không mất gì. Đây là cầu nối sang §3: những gì làm người dùng đến với Cursor lại chính là những gì hãng model chép dễ nhất.

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng |
|---|---|---|
| Model nền | Có, **lai**: thuê model mạnh nhất (Claude, Gemini, GPT, Grok) cho task khó; tự làm model nhỏ cho Tab (từ Supermaven) và model agent Composer / Composer 2 | [Supermaven](https://cursor.com/blog/supermaven), [Cursor 2.0 + Composer](https://cursor.com/blog/2-0), [Composer 2](https://cursor.com/blog/composer-2) |
| Giao diện và prompt | Có: fork của VS Code, ô chat/agent cạnh code, xem diff để duyệt, lập chỉ mục codebase để nhồi ngữ cảnh vào prompt | Dùng thử nhiều năm; [Cursor 2.0](https://cursor.com/blog/2-0) |
| Tab (gợi ý sửa tiếp theo) | Có: model riêng chạy trên mỗi thao tác gõ, hơn 400 triệu request/ngày | [Cursor blog: Tab online RL](https://cursor.com/blog/tab-rl) |
| Quy trình | Có, đang dày lên: nhiều agent chạy song song (git worktree / máy từ xa), BugBot review code, mua Graphite (stacked PR, review cho cả đội) | [Cursor 2.0](https://cursor.com/blog/2-0), [Graphite](https://cursor.com/blog/graphite), [TechCrunch](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal) |
| Tích hợp vào việc hằng ngày | Có nhưng mỏng: chính editor là nơi làm việc hằng ngày; Graphite nối vào GitHub. Nhưng editor là VS Code mà ai cũng fork được | [Graphite](https://cursor.com/blog/graphite) |
| Dữ liệu riêng của khách | **Một nửa**: codebase là của khách, công cụ nào cũng đọc được repo, nên không phải moat. Cái Cursor riêng có là dữ liệu tương tác: gợi ý nào được nhận hay bị từ chối, trên hàng trăm triệu lượt mỗi ngày | [Tab online RL](https://cursor.com/blog/tab-rl) |
| Cách đánh giá chất lượng | Có: Cursor tự định nghĩa "tốt" bằng hành vi người dùng thật (tỷ lệ nhận gợi ý: model Tab mới gợi ý ít hơn 21% nhưng tỷ lệ nhận cao hơn 28%) và bộ đo nội bộ khi làm Composer | [Tab online RL](https://cursor.com/blog/tab-rl), [Composer 2](https://cursor.com/blog/composer-2) |
| Kênh và lòng tin | Có: bắt đầu từ lập trình viên truyền miệng, sau đó vào doanh nghiệp; doanh thu năm vượt $2B (03/2026). Lòng tin từng sứt mẻ vì đợt đổi giá 06/2025 | [TechCrunch $2B ARR](https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue), [Cursor xin lỗi về giá](https://cursor.com/blog/june-2025-pricing) |
| Phụ thuộc model | Đổi model **dễ về kỹ thuật** (chọn model trong menu) nhưng **phụ thuộc về thương mại**: sau khi Cursor về SpaceX, OpenAI tuyên bố ngừng cấp model cho Cursor từ 12/11/2026; Anthropic vẫn ở lại | [CNBC](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html), [Technology.org](https://www.technology.org/2026/08/31/openai-cursor-model-access-cutoff-spacex/), [SpaceX mua Cursor](https://cursor.com/blog/joining-spacex) |

**Nối với §2:** Lớp giúp người dùng làm JTBD ("hiểu cả repo, sửa nhiều file") chính là **model nền + giao diện/prompt**. Đây cũng là hai lớp chép dễ nhất, và là lý do tôi chuyển sang Claude Code. Lớp tạo lực giữ mạnh nhất là **quy trình + kênh doanh nghiệp** (hợp đồng, review code cả đội), nhưng lực đó giữ *công ty*, không giữ *cá nhân*. Với cá nhân như tôi, thứ duy nhất còn giữ tôi dùng Cursor là gói free cho task đơn giản và làm phương án dự phòng khi Claude Code hết token.

### Bậc 2 và Bậc 3 · "Model ngày mai" và "chép trong 6 tháng"

| Lớp | Model ngày mai: lớp này còn giúp gì? | Nhãn | Chép trong 6 tháng |
|---|---|---|---|
| Thuê model mạnh (Claude, Gemini…) | Không còn gì riêng: model đó cũng có trong Claude Code, Antigravity | **Bù model yếu** (thực ra là giá trị của hãng model, Cursor chỉ bán lại) | Đã bị chép. Hãng model chỉ cần ra công cụ của mình: [Claude Code (02/2025)](https://www.anthropic.com/news/claude-3-7-sonnet), [OpenAI Codex (05/2025)](https://openai.com/index/introducing-codex/), [Google Antigravity (11/2025)](https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/) |
| Giao diện và prompt (chat, diff, nhồi ngữ cảnh) | Co lại mạnh: nhồi ngữ cảnh và chia nhỏ bước là để bù model có ngữ cảnh ngắn, hay lạc. Model mạnh tự đọc repo bằng công cụ, chỉ cần terminal. Bằng chứng: cùng model Claude mà tôi và nhiều người thấy chạy trong Claude Code tốt hơn trong Cursor | **Bù model yếu** | Chép ngay: VS Code mã nguồn mở; Antigravity chính là sản phẩm của đội Windsurf, một bản fork VS Code khác |
| Model Composer tự làm | Nếu model nền làm được hết, Composer chỉ còn lợi thế **nhanh và rẻ**, không phải thông minh hơn. Nó đang đua với hãng model trên sân của hãng model | **Nửa bền**: bền về chi phí (Cursor không trả biên lợi nhuận cho hãng khác), không bền về chất lượng | Hãng model không cần chép, họ có model tốt hơn. Đối thủ nhỏ thì khó chép vì cần dữ liệu và compute (nay có SpaceX chống lưng) |
| Tab + dữ liệu tương tác | Vẫn có ích: gợi ý trong vài trăm ms ngay lúc gõ cần model nhỏ, chuyên biệt, học từ việc người dùng nhận hay từ chối. Nhưng **giá trị co lại khi người dùng không còn tự gõ**: tôi dùng Claude Code thì gần như không gõ code nữa | **Bền về kỹ thuật, nhưng thị trường của nó đang co** | Khó: cần hàng trăm triệu tín hiệu mỗi ngày từ người dùng thật, và cần sẵn người dùng thì mới có dữ liệu. Chỉ GitHub Copilot có quy mô tương đương |
| Cách đánh giá chất lượng | Vẫn còn: "tốt" trong code hằng ngày được đo bằng việc lập trình viên có nhận đoạn sửa không, và bộ đo đó lấy từ chính traffic của Cursor | **Bền** | Khó chép rời vì nó dính với dữ liệu tương tác. Hãng model có bộ đo riêng nhưng đo trên benchmark, không phải trên editor |
| Quy trình (agent song song, BugBot, Graphite) | Vẫn còn: model giỏi đến mấy thì đội vẫn cần review, phân quyền, ghép PR. Model mạnh lên còn tạo ra nhiều code hơn để review | **Bền** | Chép được tính năng trong vài tháng (Claude Code và Codex đều đã chạy trên GitHub, mở PR). Khó chép là thói quen của cả đội đã dùng stacked PR của Graphite |
| Kênh doanh nghiệp và lòng tin | Vẫn còn: hợp đồng, kiểm tra bảo mật, đào tạo đội ngũ mất nhiều tháng, không phụ thuộc model | **Bền**, nhưng đang bị thử thách: về SpaceX làm mất OpenAI và có thể làm một số doanh nghiệp e ngại | Hãng model **đã có** kênh doanh nghiệp riêng (Anthropic bán Claude Code cho doanh nghiệp), nên đây không phải lợi thế độc quyền |
| Phụ thuộc model | Rủi ro **tăng lên** khi model mạnh lên: nhà cung cấp model đồng thời là đối thủ và có thể cắt nguồn (OpenAI đã làm vậy) | Lớp yếu, không phải giá trị | Không áp dụng |

**Các lớp có ghép khớp không?** Có một vòng lặp đang thành hình nhưng chưa khép kín:
dữ liệu tương tác (Tab, agent) → bộ đo chất lượng riêng → huấn luyện model riêng (Tab, Composer) → giảm chi phí model → giá tốt hơn cho doanh nghiệp → nhiều người dùng hơn → nhiều dữ liệu hơn.
Chép từng mảnh thì dễ, chép cả vòng thì cần cả người dùng lẫn compute. Nhưng vòng này mới bắt đầu từ cuối 2024 (Supermaven), và mắt xích "model riêng" vẫn chưa thay được Claude cho task khó, nên các lớp **chưa ghép chặt**.

### Bậc 4 · Kết luận

**Độ dày: vừa** (đi lên từ mỏng). Năm 2023–2024 Cursor gần như là lớp bọc mỏng: giá trị nằm ở giao diện quanh Claude/GPT. Từ cuối 2024, Cursor đã xây các lớp bền (dữ liệu Tab, model riêng, quy trình review, kênh doanh nghiệp), nhưng lớp người dùng cá nhân đến vì nó (agent sửa code bằng model mạnh) thì hãng model đã làm được, và chính tôi đã rời đi vì lớp đó.

> **"Lớp bọc của Cursor vừa, vì phần giao diện và agent mà người dùng đến vì nó đã bị Claude Code, Codex và Antigravity làm được, còn phần bền thật (dữ liệu hàng trăm triệu lượt tương tác mỗi ngày nuôi model riêng, quy trình review cho cả đội và kênh doanh nghiệp) mới ghép với nhau từ 2025 và vẫn phải dựa vào model Claude cho task khó. Kết luận này sai nếu trong 6–12 tháng tới phần lớn traffic của Cursor chạy trên model tự làm mà người dùng không bỏ đi (lớp bọc thực ra dày), hoặc nếu doanh thu doanh nghiệp của Cursor giảm khi khách chuyển sang Claude Code/Codex dù đã có Composer và Graphite (lớp bọc thực ra mỏng)."**

## §4. Dự đoán

**Dự đoán (đến khoảng 11/2027):** Cursor sẽ chuyển phần lớn traffic agent sang model của chính mình (dòng Composer, có thể huấn luyện chung với Grok của SpaceXAI), đặt model này làm mặc định, và đẩy các model bên ngoài như Claude thành tuỳ chọn trả thêm tiền hoặc tự mang API key. Từ đó Cursor không còn là "lớp bọc quanh model người khác" mà thành một sản phẩm model + công cụ trọn gói, cạnh tranh trực tiếp với Claude Code (Anthropic) và Codex (OpenAI).

**Dựa trên lớp nào ở §3:** đầu tư thêm vào lớp **model riêng + dữ liệu tương tác + cách đánh giá chất lượng** (vòng lặp dữ liệu → bộ đo → model riêng), và rút dần khỏi lớp **thuê model mạnh**, lớp đang bị hãng model làm thay và là điểm yếu ở mục **phụ thuộc model**.

**Lập luận:**
- **Các nước đi ở §1 đều đi theo một hướng:** mua Supermaven để có model Tab (11/2024) → Composer (10/2025) → Composer 2 (03/2026) → về với SpaceX, một hãng model có compute (08/2026). Mỗi bước đều giảm phần "đứng trên lưng người khổng lồ". Việc tự làm Composer thay vì chỉ dùng model có sẵn là bước chuẩn bị để Cursor có sản phẩm của riêng mình.
- **Phụ thuộc model đã thành rủi ro thật:** OpenAI tuyên bố cắt quyền dùng model của Cursor từ 12/11/2026 (chưa rõ đã thực hiện hay hai bên đã thoả thuận lại) ([CNBC](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html)). Anthropic vẫn ở lại, nhưng Anthropic đồng thời bán Claude Code, đối thủ trực tiếp. Không công ty nào muốn nguồn cung chính của mình nằm trong tay đối thủ.
- **Lực kéo ở §2:** người dùng như tôi rời Cursor vì lực kéo đến từ chất lượng model. Muốn giành lại lực kéo, Cursor phải sở hữu chính lớp tạo ra nó, tức là model. Ngoài ra, model riêng không phải trả biên lợi nhuận cho hãng khác, nên Cursor có thể làm giá dễ đoán hơn, sửa đúng nỗi lo về giá từ đợt 06/2025.

**Dấu hiệu để kiểm tra dự đoán:** Cursor công bố tỷ lệ traffic chạy trên model riêng; Composer 3 (hoặc model chung với Grok) thành mặc định ở chế độ agent; bảng giá tách model bên ngoài ra tính phí riêng. **Rủi ro làm dự đoán sai:** nếu Composer vẫn kém Claude ở task khó thì việc ép model riêng làm mặc định sẽ đẩy người dùng sang Claude Code nhanh hơn, và Cursor có thể phải quay lại giữ Claude làm mặc định.

## §5. AI log

Công cụ AI: Claude Code (model Claude Opus), làm việc theo từng bước cùng tôi trong một phiên.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Chọn sản phẩm (Cursor) | AI gợi ý 4 lựa chọn, **tôi chọn** | Chọn theo trải nghiệm dùng thật của tôi |
| Tìm nguồn và soạn bảng timeline §1 | AI (tìm web, soạn 5 hàng) | AI chạy script `curl` kiểm từng link: các link cursor.com đều trả 200. Tôi mở lại trên trình duyệt các link báo chí bị chặn bot (TechCrunch, VentureBeat, SEC) |
| Xác minh tin SpaceX mua Cursor ($60B) | AI | Kết quả tìm đầu tiên chỉ là blog tổng hợp, nên AI tìm thêm và đối chiếu với nguồn gốc: blog Cursor, TechCrunch, hồ sơ SEC 8-K, rồi mới đưa vào |
| Tin OpenAI cắt model của Cursor | AI | Link CNBC đầu tiên AI đưa ra sai URL (404); AI thay bằng DevOps.com và The Next Web nhưng khi tôi mở thì DevOps.com báo 404, The Next Web chặn truy cập. AI tìm lại, ra URL CNBC đúng và Technology.org, kiểm bằng `curl` đều trả 200 |
| Cách cũ, nỗi khó chịu, thói quen của team, việc chuyển sang Claude Code, việc chỉ còn dùng Cursor cho task đơn giản ở gói free | **Tôi** (trải nghiệm thật) | Không cần kiểm, đây là dữ liệu gốc của bài |
| Viết câu JTBD và bảng bốn lực §2 | AI soạn từ câu trả lời của tôi | Tôi đọc lại, sửa ô "thói quen" từ giả định thành ví dụ thật của team |
| Bóc lớp và tìm bằng chứng §3 | AI tìm nguồn (Tab RL, Graphite, ARR, Antigravity) | Tôi đối chiếu với trải nghiệm của mình (ví dụ: cùng model mà Claude Code chạy tốt hơn trong Cursor) |
| Gắn nhãn bền / bù model yếu, độ dày, câu "sai nếu" | AI đề xuất, **tôi duyệt** | Tự hỏi câu "model ngày mai" cho từng lớp. Ví dụ: lớp Tab tôi đồng ý là bền về kỹ thuật nhưng thị trường đang co, vì chính tôi không còn tự gõ code |
| Hướng dự đoán §4 và lập luận "không còn đứng trên lưng người khổng lồ" | **Tôi chọn hướng và đưa lập luận**, AI viết thành đoạn và gắn với §1, §2, §3 | Kiểm lại dự đoán có trỏ về một lớp ở §3 và về các nước đi ở §1 |

**Giới hạn:** các số liệu doanh thu và số người dùng do Cursor tự công bố hoặc báo chí trích lại, không phải số đã kiểm toán. Số "400 triệu request/ngày" và "+28% tỷ lệ nhận" lấy từ blog của chính Cursor.
