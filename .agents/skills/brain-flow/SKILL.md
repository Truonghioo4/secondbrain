---
name: brain-flow
description: Quy trình giao task nhiều vai — triage cỡ việc, bàn giao bằng file brief, dev làm, tester và reviewer verify song song, một vòng lặp guard 3. Gọi cả dàn vai nên khi tự triệu tập phải xin gật trước. Vietnamese triggers - giao task, làm ticket, chạy flow, làm BOOK-xxx, làm feature này. Use when the user asks to implement a ticket or feature through the multi-role brain workflow.
argument-hint: [mã ticket hoặc mô tả task]
---

# Quy trình giao task

MyOwnBrain: 07/12/2026 đổi bố cục ticket sang tickets/<app>/<slug>/ + <worktree>/.run/ (70-decisions/2026-12-07-kho-ticket-tap-trung-trong-brain.md); v2: `.run/` mỗi vai một file chia mục, đường XS không có `README.md`.

```
/brain-flow <TICKET>
  0  TRIAGE    cỡ việc XS|M|L  +  chế độ BUILD|REVIEW-BOT|VERIFY|CLARIFY  +  verify (HỎI)
               WORKTREE + .run/ · README.md (trừ XS) · dòng INDEX.md — mọi chế độ
               BẬT CỔNG .flow-active — chỉ BUILD, REVIEW-BOT
  1  BRIEF     điều phối ghi BRIEF.md          (XS: bản ngắn 5 mục · L: pm viết trước)
  1b TESTCASE  qa-lead ghi .run/test-cases.md từ brief  (M, L — L chạy ∥ bước 2)
  2  GATE      reviewer duyệt brief               (chỉ L)
  3  BUILD     dev đọc BRIEF.md + test-cases.md, implement, commit
               (APP THẬT: qa-tester dựng dữ liệu test ∥ dev)
  4  VERIFY    qa-tester ∥ reviewer  — SONG SONG, một message · tester chạy theo TC-n
  5  LOOP      còn FAIL / CHANGES_REQUESTED → về 3.  GUARD 3 vòng
  6  HANDOFF   push · MR sẵn sàng cho người có quyền bấm  ·  TẮT CỔNG
  7  PHẢN HỒI  review/mockup/đổi ý đến SAU bàn giao → FB-n → chu kỳ mới 3→6
```

**Phiên gọi skill này là phiên điều phối** — cầm nhịp, đọc kết luận, quyết bước tiếp.
Nó **không viết code, không chạy test, không tự đọc file source** — không hook nào chặn, đây là
kỷ luật của phiên, xem §Điều phối không chạm source.

Subagent gọi được subagent (Claude Code ≥2.1.219; đo ở `probe.md` P1–P3: transcript có 37 subagent cấp hai,
`SendMessage` theo agentId nối lại được agent không đặt tên), nhưng trong flow **vai không gọi vai** — vai chỉ
được gọi `Explore`/`web-fetch`. Cần vai khác, hoặc cần hỏi anh (subagent không có `AskUserQuestion`) →
trả `[BLOCKED] cần X`, điều phối xử.

---

## Vì sao v2 khác v1 — đọc một lần rồi thôi

v1 chạy 2 lần trên một repo app (10–11/09), mỗi lần **~1,5 giờ**. Đo từ transcript: **442 lượt điều
phối / 4 lượt giao vai**, `brain-dev` được gọi **0 lần**, điều phối tự `Edit` **33 lần** vào
`controllers/` và `repositories/`, context đỉnh **422.897**.

Cơ chế hỏng: v1 bắt "dán nguyên văn" khi chuyển vai. Giao việc tốn sàn ~25k token + ~20 giây khởi
động lạnh, trong khi điều phối đã cầm sẵn mọi thứ — **tự làm luôn là đường ít trở lực nhất**.
Context phình, mà độ trễ mỗi lượt tăng theo context (4,8s ở <50k → 14,6s ở >600k).

v2 sửa đúng chỗ đó: **giao việc rẻ đi** (bàn giao bằng đường dẫn, §Hai luật bàn giao) và **cấm điều phối
tự làm** (§Điều phối không chạm source). Không thêm bước nào.

---

## Bước 0 — Triage

Chọn **một** đường, nói rõ chọn đường nào và vì sao. Tiêu chí kiểm được, không phải cảm tính:

| Đường | Điều kiện | Bước chạy | Lượt gọi vai |
|---|---|---|---|
| **XS** | ≤1 file **và** không chạm schema/auth/billing/nhiều shop | 1 (ngắn) → 3 → 4 | 2 |
| **M** | mặc định | 1 → 1b → 3 → 4 | 5 |
| **L** | chạm **bất kỳ**: schema · auth/phân quyền · billing · nhiều shop · đổi hợp đồng API | 1(+pm) → 1b ∥ 2 → 3 → 4 | 7 |

Nghi ngờ giữa hai đường → chọn đường **nặng hơn**. Nhưng đừng chọn L cho mọi thứ: chạy thừa hai
lượt gọi vai là ~50k token và ~40 giây, mỗi ticket.

### Chế độ — chọn cùng lượt triage

Chọn chế độ **cùng lượt** với đường XS/M/L và chế độ verify, ghi vào `README.md` của ticket.

| Chế độ | Khi nào | Bước chạy | Marker |
|---|---|---|---|
| `BUILD` (mặc định) | Brain tự code | như hiện nay | bật |
| `REVIEW-BOT` | Bot dev đã/đang code task | 1 → 1b → 4 (reviewer soi MR của bot ∥ qa-tester theo testcase) → phản hồi bằng comment trên ticket cho bot dev → lặp khi bot sửa, guard 3 vòng → 6 (handoff, tắt cổng) | bật |
| `VERIFY` | Không có diff, chỉ kiểm hành vi (staging/production) | 1 → 1b → 4 (chỉ qa-tester) → 6 | tắt |
| `CLARIFY` | Requirement còn câu mở chặn AC | 1 (pm nếu L) → ghi câu hỏi vào mục câu chờ anh của `README.md` (câu đóng, đánh số, mỗi câu nói chặn AC nào) → dừng, `VERIFY.md` `CHƯA HOÀN CHỈNH` | tắt |

Đo: 7/30 lần chạy trước là ba chế độ sau, trước đây do điều phối tự chế.

### Trục thứ hai — verify tới đâu

Cỡ việc và **độ sâu verify** là hai trục độc lập: một ticket XS vẫn có thể phải mở app thật, một
ticket L vẫn có thể chỉ cần soi code. Nên **hỏi**, đừng suy ra từ đường XS/M/L.

| Chế độ | Bước 4 chạy gì |
|---|---|
| **APP THẬT** | `qa-tester` mở app/browser theo acceptance criteria, cộng unit test + lint |
| **KHÔNG APP THẬT** | `qa-tester` **chỉ** unit test + lint + compile, **cấm mở browser**. `reviewer` soi diff như thường |

Hai chế độ **đều gọi đủ hai vai và đều song song** — chế độ chỉ đổi thứ `qa-tester` được phép làm,
không cắt vai nào, không đổi điều kiện vòng lặp ở bước 5. Chi tiết phía vai ở
`qa-tester` §Chế độ verify; đừng chép sang đây.

**Điều phối hỏi, không phải `qa-tester` hỏi.** Vai chạy dưới dạng subagent nên không có đường hỏi
người — cùng lý do bước 3 cấm gọi skill `brain-commit`. Hỏi bằng `AskUserQuestion`, và **gộp chung một
lượt** với câu xin gật marker nếu lượt này cần (bảng §Cổng bật). Chờ người là khoản đắt nhất của
quy trình: hỏi tách hai lần là trả hai vòng đồng hồ của người giao cho việc một vòng làm xong.

**Rồi dựng chỗ làm — mọi chế độ, kể cả `VERIFY`/`CLARIFY`, kể cả lúc mới xác minh bug.** Ticket có hai nơi
(§Bố cục artifact): `<ART>` = Ticket dir `${CLAUDE_PROJECT_DIR}/tickets/<app>/<slug>/` ở brain (đồ bền, lên git) và
`<RUN>` = Run dir `<worktree>/.run/` (đồ tạm, không bao giờ commit). `<slug>` là tên feature tiếng Anh kebab-case,
không mang mã ticket — mã nằm ở `jira:` của `README.md`.

1. Tạo worktree cho nhánh `feat/<slug>` (bug: `fix/<slug>`; không mã ticket — MyOwnBrain: anh chốt 07/12/2026) — workspace Orca riêng (skill `orca-cli`), không switch nhánh ở
   repo chính; worktree đã có thì xác nhận rồi dùng.
2. Từ worktree đó:

   ```
   cd <worktree>          # phiên claude-brain/codex-brain có cwd là brain — thiếu dòng này mọi thứ rơi vào brain
   APP=$(basename "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")")
   ART=${CLAUDE_PROJECT_DIR}/tickets/$APP/<slug>
   RUN=$(git rev-parse --show-toplevel)/.run
   EX=$(git rev-parse --git-path info/exclude)
   mkdir -p "$ART" "$RUN" "${EX:h}"
   grep -qxF '.run/' "$EX" || print '.run/' >> "$EX"
   ```

3. Ghi `<ART>/README.md` (frontmatter `status: todo`, §Bố cục artifact) và thêm một dòng vào
   `tickets/<app>/INDEX.md`. Có cái gật triage thì đổi `status: in-progress` ở cả hai chỗ. Đường XS không có
   `README.md` — chỉ dòng `INDEX.md` (§Bố cục artifact §Tối thiểu theo cỡ).

Mọi lượt giao vai về sau mang **cả hai** đường dẫn tuyệt đối: `Ticket dir: <ART>` và `Run dir: <RUN>`.

**Rồi bật cổng — chỉ khi chế độ là `BUILD` hoặc `REVIEW-BOT`** (`VERIFY`/`CLARIFY` không ghi marker, §Chế độ). Ai được bật thì theo §Cổng bật và vòng đời marker — gõ tay lệnh thì chạy thẳng,
**model tự triệu tập skill này thì phải xin gật trước**. Có cái gật rồi thì làm ngay, trước mọi
bước khác:

```
# Vẫn đứng ở worktree (bước trên). Thiếu cd marker rơi vào brain, inventory.sh không tìm ra <ART>.
cd <worktree>
mkdir -p docs/plans
printf '%s\n%s\n' '<TICKET>' "$ART" > docs/plans/.flow-active
```

`<ART>` trong mọi chỗ còn lại của skill này = Ticket dir `${CLAUDE_PROJECT_DIR}/tickets/<app>/<slug>/`, `<RUN>` =
Run dir `<worktree>/.run/`. **Đồ bền nằm ở brain, không nằm trong repo đích**, nên worktree bị xoá không kéo
theo brief và báo cáo cuối; đồ tạm (báo cáo vòng, test case, inventory) nằm ở `<RUN>` và mất theo worktree.
Marker là file hai dòng: dòng 1 mã ticket, dòng 2 đường dẫn `<ART>`; `inventory.sh` kiểm `<ART>` từ đó và ghi
vào `.run/` của worktree. `<app>` lấy theo tên repo gốc (lệnh trên đúng cả khi chạy từ worktree).

Không có file marker này thì `inventory.sh` không biết `<ART>` ở đâu. Bật cổng (với chế độ có marker)
là bước đầu tiên, không phải bước cuối.

**Rồi ghi ngay vào `README.md`** (bước hiện tại): đường triage đã chọn · **chế độ** (BUILD/REVIEW-BOT/VERIFY/CLARIFY) · **chế độ verify đã chốt** · lý do mỗi cái.
Đây là thứ duy nhất sống sót qua một lần ngắt phiên — bước 4 đọc chế độ **từ file đó**, không đọc
từ trí nhớ của lượt này.

## Bước 1 — Brief  *(XS bản ngắn, M, L)*

Điều phối ghi `<ART>/BRIEF.md`. Đây là **đầu vào duy nhất** của mọi vai sau đó, nên
nó phải **tự-chứa**: đọc một mình nó là đủ làm việc, không phải hỏi lại, không phải đi mò.

**Đường XS: `BRIEF.md` ngắn**, đúng các tiêu đề `## 1. Mục tiêu` · `## 2. Bối cảnh code hiện tại (đã khảo sát)` ·
`## 3. Phạm vi` · `## 4. Acceptance criteria` · `## 5. Thứ tự làm` · `## Lịch sử đổi`. Mục 2 điều phối viết bằng
lời như mục 4 dưới đây; `dev` chốt `path` trong `<RUN>/dev.md`. Đường M, L đủ sáu mục, thiếu mục nào ghi rõ là thiếu:

1. **Bối cảnh** — việc này nằm ở đâu trong sản phẩm, vì sao làm bây giờ.
2. **Yêu cầu** — nguyên văn từ người giao, không diễn giải lại.
3. **Acceptance criteria** — Given/When/Then, đánh số để vai sau trỏ được. **Mỗi AC gắn một nhãn
   nguồn**: `[yêu cầu]` (người giao nói ra) · `[nghiệp vụ]` (dẫn từ luật sản phẩm) · `[hiện trạng]`
   (mô tả lại code đang có hoặc code điều phối vừa viết lúc gỡ conflict). AC `[hiện trạng]` **không
   phải oracle** — vai verify phải tự dẫn kỳ vọng từ nghiệp vụ rồi mới so (`rules` §11). Đã gặp:
   AC5 do điều phối tự viết từ code mình vừa gỡ, bốn vòng verify đều pass, tính
   năng không chặn gì.
4. **Phạm vi ảnh hưởng** — **điều phối KHÔNG tự đi đọc source để điền mục này.** Viết phạm vi
   bằng lời (tính năng nào, luồng nào), rồi để vai có đọc code chốt `path` cụ thể: đường **L** thì
   `pm` điền, đường **M** thì `dev` chốt trong mục `## Round` đầu tiên của `<RUN>/dev.md` như việc đầu tiên.
5. **Ràng buộc** — rule nào áp, chỗ nào cấm đụng.
6. **Ngoài phạm vi** — quan trọng ngang mục 3; nó chặn phình việc ở bước 3.

**Trần dung lượng: `BRIEF.md` ≤ 12KB.** Không phải gợi ý. Đo ở phiên `waitlist-participant-staff`
(18/09): brief phình tới **52KB ≈ 17.000 token**, và **mỗi vai đọc nó là trả từng đó** — 7 lượt
gọi vai là ~120k token chỉ để đọc lại cùng một file. Tệ hơn: điều phối đốt **5 vòng `pm`** để cắt
brief xuống, một vòng lặp lẽ ra không cần tồn tại nếu có trần từ đầu.

Vượt trần thì **đẩy phần tham chiếu dài sang `BRIEF-<chủ-đề>.md` và để `BRIEF.md` trỏ tới** — vai
nào cần mới đọc. "Tự-chứa" nghĩa là *đọc một mình brief là đủ biết phải làm gì và tìm phần còn lại
ở đâu*, không có nghĩa là nhét mọi thứ vào một file.

**Brief mang kết luận, không mang lý lẽ dẫn tới kết luận.** Ba đoạn giải thích vì sao một chỗ an
toàn thì viết thành một ràng buộc: *"`X` là lớp chặn duy nhất, không được nới."* Lý lẽ đã dẫn tới
nó nằm trong báo cáo vai ở `<RUN>` (`test.md`, `dev.md`) cho ai cần. Plugin plugin dev tham khảo đo được: brief đòi đọc bốn tài liệu trước khi
viết dòng đầu → vai chạy 16 phút ra 0 file; viết lại 41 dòng, 6 ràng buộc cứng → chạy được.

Báo cáo trong `<RUN>` cũng có trần, nhưng luật đó nằm ở **`rules` §10** — chỗ vai thật sự đọc được.
Vai không đọc file này; dặn nó ở đây là dặn vào chỗ trống.

Đường **L**: giao `brain-pm` viết mục 1–3 và 6 trước, điều phối gộp vào `BRIEF.md`. Đường **M**:
điều phối tự viết.

Requirement thiếu tới mức không viết nổi mục 3 → **dừng, hỏi người giao**. Đừng đoán bù: sai ở đây
thì mọi bước sau sai theo.

**Hỏi một lần, hỏi hết.** Gom mọi điểm chưa quyết — con số, giới hạn, edge case, tên field, cái gì
nằm ngoài phạm vi, có chạm migration/BigQuery không — rồi hỏi **một lượt**. Brief giao đi **không
được còn mục "cần chốt"** nào; còn thì bước 3 sẽ dừng giữa chừng để hỏi tiếp.

Vì sao gắt chỗ này: chờ người là khoản đắt nhất của cả quy trình, gấp nhiều lần mọi thứ khác cộng
lại. Đo ở một ticket tháng 10/2026: **90,9 giờ wall-clock** nhưng chỉ **99 phút máy chạy** — phần còn lại là chờ,
rải ra thành 10 lượt hỏi lẻ và một khoảng trống 3 ngày. Một câu hỏi lẻ tốn một vòng đồng hồ của
người giao, không phải vài giây của máy.

### Cổng chốt AC  *(BUILD, REVIEW-BOT)*

Cuối bước 1, **trước bước 3 (BUILD) hoặc trước bước 4 của REVIEW-BOT**: một `AskUserQuestion` trình danh sách AC đánh số, một dòng mỗi AC kèm nhãn
nguồn. Ba lựa chọn: `Duyệt` · `Sửa AC` · `Chuyển CLARIFY`. Gộp chung lượt với mọi câu còn treo.

Vì sao: Lệch brief (LB) xảy ra ở 14/23 lần build, FB sau bàn giao ở 6 lần; trung vị 113 lượt anh mỗi lần chạy.
AC sai chốt sớm rẻ hơn LB/FB chốt muộn.

Chọn `Chuyển CLARIFY` thì marker đã bật ở bước 0: `rm docs/plans/.flow-active` rồi đi lối ra CLARIFY (câu hỏi vào `README.md`, `VERIFY.md` `CHƯA HOÀN CHỈNH`).

## Bước 1b — Test case  *(M, L)*

`brain-qa-lead` đọc `BRIEF.md`, ghi `<RUN>/test-cases.md` — **trước khi `dev` viết dòng code đầu**.
Test case chỉ cần acceptance criteria, không cần code, nên không có lý do gì để chờ.

Đường **L**: gọi `qa-lead` **cùng message** với `reviewer` của bước 2 — hai vai đọc chung
`BRIEF.md` và không đọc kết quả của nhau (§Luật xuyên suốt). Đường **M**: gọi một mình, rồi sang
bước 3. Đường **XS**: bỏ bước này, AC trong `BRIEF.md` ngắn là đủ.

`test-cases.md` mở bằng dòng nguồn và mục **0. Rủi ro theo vùng**, rồi tới (khuôn chi tiết ở
`qa-lead` §Trong flow):

1. **Bảng case** `TC-n` — mỗi case trỏ AC nào, kỳ vọng dẫn từ đâu, cách chạy (unit/app thật/tay),
   ưu tiên.
2. **Dữ liệu cần dựng** — service, package, order, tài khoản… mà các case cần, đặt tên sẵn.
3. **Câu brief chưa trả lời** — case nào không viết nổi kỳ vọng vì brief không nói.
4. **Findings** `F-n` — bug, doc lệch, rủi ro, có trạng thái, sống qua các vòng VERIFY.

`qa-lead` trả `READY` hoặc `NEEDS_ANSWERS`. `NEEDS_ANSWERS` (mục 3 có dòng) → **gộp với mọi câu còn treo, hỏi người giao một lượt** (bước 1 §Hỏi một lần),
sửa `BRIEF.md`, nhờ `qa-lead` (`SendMessage`) cập nhật case liên quan, **rồi mới** sang bước 3.
Đây là chỗ test case trả tiền sớm nhất: câu không viết nổi kỳ vọng chính là câu mà nếu không hỏi
bây giờ thì bước 3 sẽ dừng giữa chừng để hỏi.

Vì sao có bước này: đo ở một ticket (16/10), `qa-tester` chế độ `APP THẬT` chạy **110 phút**, trong
đó **~47 phút tự nghĩ và dựng dữ liệu** (service PT-C, P1–P4, PT-D, PT-E…) và ~10 phút dò môi
trường — chỉ khoảng một phần ba là kiểm thật. Cùng ticket, TICKET-1179 dừng **~89 phút** giữa
BUILD chờ ba câu lẽ ra hỏi được từ lúc viết brief.

## Bước 2 — Cổng duyệt brief  *(chỉ L)*

`brain-reviewer` đọc `BRIEF.md`, trả lời đúng ba câu: brief có giải đúng yêu cầu không · acceptance
criteria có phủ hết không, thiếu ca nào · rủi ro kiến trúc/bảo mật/hiệu năng nào phải xử **trước
khi** code.

`CHANGES_REQUESTED` → sửa `BRIEF.md`, **không đi tiếp sang code**. Đây là cổng rẻ nhất: sửa brief
tốn vài phút, sửa code đã viết tốn cả buổi. AC đổi thì nhờ `qa-lead` cập nhật `test-cases.md` theo.

## Bước 3 — BUILD

`brain-dev`. Prompt theo đúng §Hai luật bàn giao — **trỏ `BRIEF.md`, không dán nội dung**.

**Đường XS trỏ `BRIEF.md` ngắn** (bước 1) như mọi đường. Mọi thứ khác giữ nguyên: vẫn ghi báo cáo ra
`<RUN>/dev.md`, vẫn trả về tóm tắt ≤200 từ.

Yêu cầu: làm trên nhánh `feat/<slug>` · sửa gốc rễ · self-check · **commit có, push và
merge không** · ghi báo cáo đầy đủ vào mục `## Round` mới, trên cùng `<RUN>/dev.md`, gồm file đã đổi
(`path:line`), cách đã tự kiểm, rủi ro còn lại.

Có `test-cases.md` thì prompt trỏ thêm nó: case nào cột *cách chạy* là `unit` thì `dev` viết test tự
động theo đúng case đó, tên test mang mã `TC-n` (khuôn ở `dev` §Self-test). Dev và tester từ đó
ăn chung một bộ case thay vì mỗi bên tự nghĩ một bộ.

**Chế độ `APP THẬT`: gọi `qa-tester` dựng dữ liệu cùng message với `dev`.** Prompt nói rõ
`CHUẨN BỊ DỮ LIỆU` — đọc `test-cases.md` §Dữ liệu cần dựng, dựng trên môi trường test, ghi lại id vào
mục `## Test data` của `<RUN>/test.md`, **không chạy case nào** (code chưa xong). Hai vai không chạm nhau: dev sửa repo,
tester tạo dữ liệu trên store/staging. Bước 4 dùng `SendMessage` nối lại **đúng agent tester đó**
để nó còn nhớ dữ liệu và môi trường đã dò. Dữ liệu nào phụ thuộc code mới (field mới, luồng mới)
thì để bước 4 dựng — ghi rõ trong mục `## Test data` là chưa dựng.

### Commit — `dev` tự làm, mỗi vòng một commit

Điều phối cần đúng một thứ ở đây: **ranh giới vòng có tồn tại thật**. Bước 4 soi đúng diff của
vòng này chứ không phải diff cộng dồn, bước 5 lùi được riêng một vòng đi sai, và bước 6 đếm commit
từ dòng `hash + subject` mà `dev` ghi cuối mục `## Round` mới nhất của `<RUN>/dev.md`. **Thiếu dòng đó → trả lại bước 3**, đừng
tự đi đọc source để đếm.

**Mechanics thì không chép vào prompt — nó nằm sẵn ở `dev` §Commit**, nơi `dev` đọc được: `git add`
đúng danh sách, cấm `git add -A`/`git add .` (marker `docs/plans/.flow-active` vẫn nằm trong repo đích), khuôn message và luật
cấm chữ ký AI ở `brain-commit` §3–§4, không gọi skill `brain-commit` (§2 của nó bắt hỏi người, subagent không
hỏi được).

Vì sao luật ấy phải sống trong file vai chứ không phải ở đây: **vai không đọc file này**. Bẫy đắt
nhất trong nhóm đó — `git add -A` nuốt luôn `docs/plans/.flow-active`, đẩy marker lên remote và vào MR,
rồi `git pull` dựng lại marker sau mỗi lần xoá — là thứ đúng ra `dev` phải biết trước khi gõ lệnh.

**Vòng >1: dùng `SendMessage` nối lại đúng agent cũ, đừng gọi `Agent` mới.** Agent cũ còn nguyên
context của vòng trước, nên prompt chỉ cần trỏ mục `## Check` mới nhất của `<RUN>/test.md` và mục `## Round` mới nhất
của `<RUN>/review.md`. Gọi mới
là trả lại sàn ~25k token khởi động lạnh cho thứ nó vốn đã biết. Đo ở phiên 18/09: 8 lượt
`SendMessage` so với 7 lượt `Agent` — tiết kiệm thật.

Chỉ gọi `Agent` mới khi cần **góc nhìn sạch** (vd agent cũ đã đi sai hướng và cần người khác soi).

### Lệch brief — chốt TRƯỚC bước 4

`dev` làm khác brief ở đâu thì khai trong mục **Lệch brief** của mục `## Round` mới nhất ở `<RUN>/dev.md`, mỗi dòng một
`LB-n` (khuôn ở `dev` §Chuẩn output), và tóm tắt trả về nêu **số** `LB`. Có `LB` nào → điều phối
chốt **từng cái** trước khi gọi vai verify, ghi vào `README.md`:

- **Nhận** → sửa `BRIEF.md` cho khớp (brief là oracle của bước 4; để brief sai thì vai verify chấm
  code đúng thành FAIL), ghi `LB-n nhận`. Case nào trong `test-cases.md` dựa trên chỗ vừa đổi thì
  nhờ `qa-lead` sửa luôn — case cũ còn đó là tester chấm theo đáp án cũ.
- **Bác** → trả `dev` làm lại theo brief, kèm lý do.
- Không tự chốt được (đổi phạm vi, đổi hành vi người dùng thấy) → hỏi người giao, **gộp** với mọi
  câu còn treo.

Vì sao có kênh riêng: một ticket tháng 10/2026, vòng 1, `dev` phát hiện snippet §7.3 của brief có bug — làm đúng
chữ brief thì **mọi lần tạo lesson đều lỗi** — và §4 hàng 8 dẫn sai cơ chế i18n. Cả hai đi bằng
văn xuôi lẫn trong báo cáo; `reviewer` phải tự thẩm định lại từ đầu mới biết brief sai chứ không
phải dev sai. Ý lấy từ step3 của plugin dev tham khảo: *specialist không bao giờ tự sửa SPEC*, chỉ khai.

## Bước 4 — VERIFY, song song

**Trước khi gọi vai: máy đếm.** Điều phối chạy, từ gốc worktree:

    zsh "${CLAUDE_PROJECT_DIR}/.claude/skills/brain-flow/scripts/inventory.sh" <TICKET> <vòng>

Phiên `claude-brain` gốc ở brain (cwd là brain) chạy được nguyên lệnh trên khi `BRAIN_TARGET` trỏ vào
worktree: script lấy repo đích từ `BRAIN_TARGET` khi cwd là brain. Đang đứng ở một repo khác thì repo đó thắng.

Nó chỉ đọc git — **không chạy test, không in source** — nên không bơm
context: stdout vài dòng `ok`/`CẦN XEM`, bản đầy đủ ở `<RUN>/inventory.md` (ghi đè mỗi vòng). Bắt: file đổi mà
`dev` không khai trong các mục `## Round` của `<RUN>/dev.md` · còn file chưa commit · TODO/`.skip`/`.only`/catch rỗng trên dòng thêm mới ·
đổi code mà không đổi test · test bị xoá. Exit `2` = không đếm được (sai cwd, không dò ra nhánh
chính → `--base <ref>`) — sửa rồi chạy lại, **đừng gọi vai khi chưa đếm được**.

`CẦN XEM` **không tự quay vòng** — nó là câu hỏi cho vai verify, không phải phán quyết. Trỏ
`<RUN>/inventory.md` trong prompt của **cả hai** vai; `reviewer` phải trả lời từng dòng.
Ngoại lệ duy nhất: `chưa commit` → trả thẳng về bước 3, cùng lý do bước 6.

Gọi `brain-qa-tester` **và** `brain-reviewer` trong **cùng một message** — hai vai ăn chung một
diff và không đọc kết quả của nhau, nên chạy song song được.

Đo ngày 2026-09-18: hai vai mỗi bên ~17 giây, xong trong cửa sổ **16 giây** thay vì ~35 giây nối
đuôi — **rút ~54% thời gian treo**. Chạy nối đuôi là tự nguyện trả gấp đôi.

- **`qa-tester`**: chạy theo `test-cases.md` — báo kết quả **từng `TC-n`**; không có file đó (đường
  XS) thì theo acceptance criteria trong `BRIEF.md`. Case tester tự thêm ngoài bộ thì ghi riêng là
  *ngoài bộ*, không trộn vào. `APP THẬT` mà bước 3 đã dựng dữ liệu → `SendMessage` agent tester đó,
  trỏ mục `## Test data` của `<RUN>/test.md`. **Prompt phải nói rõ chế độ verify** — `APP THẬT` hay `KHÔNG APP THẬT` — đọc lại từ
  `README.md`, đừng nhớ mồm. Thiếu chữ đó thì vai mặc định mở app thật, rồi dừng lại kêu thiếu
  môi trường. Ghi mục `## Check` mới, trên cùng `<RUN>/test.md`. Mở đầu tóm tắt bằng `PASS` hoặc `FAIL`. `PASS` = hết lỗi cũ
  **và** không đẻ lỗi mới, **trong phạm vi chế độ đã chốt** — ở `KHÔNG APP THẬT` nó là một câu
  hẹp hơn hẳn, và bước 6 phải nói ra chỗ hẹp đó.
- **`reviewer`**: soi diff. Ghi mục `## Round` mới, trên cùng `<RUN>/review.md`. Mỗi phát hiện gắn **Blocker / Major / Minor**
  + `path:line` + cách sửa. Mở đầu tóm tắt bằng `APPROVED` hoặc `CHANGES_REQUESTED`.

## Bước 5 — Vòng lặp

Gộp hai điều kiện, **một** vòng duy nhất. Hai từ trạng thái quyết định, không phải cảm giác chung
về diff:

- `PASS` **và** `APPROVED` → bước 6.
- Còn `FAIL` **hoặc** `CHANGES_REQUESTED` → `vòng += 1`, quay lại bước 3.
- **Minor** một mình không giữ vòng lại. Hai gạch trên không chỏi nhau ở ca này, vì `reviewer` đã
  được dặn trả `APPROVED` khi chỉ còn Minor (`reviewer` §Chuẩn output). Minor vẫn phải đi tiếp:
  ghi vào `README.md`, rồi **bê nguyên sang mục "rủi ro còn lại" của báo cáo bước 6**. "Xử sau" mà
  không ghi vào bàn giao là cách Minor biến mất im lặng.

**Từ trạng thái lệch với bảng mức độ** — `CHANGES_REQUESTED` mà chỉ liệt kê Minor, hoặc `APPROVED`
mà bên trong có Blocker — thì **bảng mức độ thắng**, và ghi rõ trong `README.md` là đã ghi đè. Đừng
quay thêm một vòng vì một từ gõ nhầm; cũng đừng cho một Blocker qua cổng vì dòng đầu nói APPROVED.

**Trước vòng 3 — kiểm giả định.** Vòng 2 trượt **đúng lỗi** vòng 1 đã trượt (cùng `TC-n` còn
`FAIL`, hoặc cùng một Blocker/Major) thì hai fix đã dựa trên cùng một giả định, và fix thứ ba dựa
trên nó sẽ trượt tiếp. Chưa quay lại bước 3 vội:

1. Giao `brain-dev` một lượt **cấm sửa**, trỏ `<RUN>/dev.md`, `<RUN>/test.md`, `<RUN>/review.md` — các mục của hai
   vòng (`Round 0`–`1`, `Check 0`–`1`). Việc: viết giả định chung của hai fix thành **một câu**; tìm một quan
   sát sẽ ra khác đi nếu giả định sai, rồi chạy nó; xem lỗi rơi vào đâu, không chỉ to cỡ nào. Ghi
   mục `## Premise check` trên cùng `<RUN>/dev.md`. Câu trạng thái mở bằng `GIẢ ĐỊNH ĐÚNG`, `GIẢ ĐỊNH SAI` hoặc `CHƯA RÕ`.
2. Điều phối chép câu giả định và kết luận vào `README.md`.
3. `GIẢ ĐỊNH SAI` → prompt vòng 3 trỏ thêm mục `## Premise check` của `<RUN>/dev.md`. `GIẢ ĐỊNH ĐÚNG` → vòng 3 như thường.
   `CHƯA RÕ` → không mở vòng 3, báo `[CẦN NGƯỜI QUYẾT]` kèm mục đó: fix thứ ba trên một giả định
   chưa kiểm chỉ đốt nốt vòng cuối.

Lượt này không tính vào GUARD, xấu nhất thêm một lượt gọi vai. Lấy từ `principle-attack-the-premise`
của Pstack: "Do not start the next fix before the premise is written down and tested."
MyOwnBrain: thêm bước kiểm giả định trước vòng 3, 2026-11-22.

**GUARD: quá 3 vòng → DỪNG**, báo `[CẦN NGƯỜI QUYẾT] verify quá 3 vòng chưa sạch`. Quá 3 vòng
thường là bất đồng về đề bài hoặc thiết kế, không phải code chưa tới — thêm vòng không giải được.

v1 có hai vòng lồng nhau (5 trong, 3 ngoài) → xấu nhất 25 lượt gọi vai. v2 tối đa 6 + 3 vòng.

## Bước 6 — Bàn giao

**Không phải "ship".** Merge vào master và deploy production luôn là cổng (`rules` §3 — repo của anh thì
phải được anh duyệt, repo của người khác thì không làm) — quy trình kết thúc ở **MR sẵn sàng để bấm merge**.

- [ ] **Push nhánh rồi mở MR — điều phối tự làm, đây không phải cổng.** `rules` §3 xếp *"push
      nhánh feature, tạo PR/MR"* vào cột **tự làm**; cổng nằm ở **merge**, và nút đó chỉ được bấm
      sau khi người có quyền duyệt.

      ```
      cd <worktree>                                           # phiên claude-brain có cwd là brain: về worktree của ticket
      git status --short -- . ':(exclude)docs/plans'          # PHẢI rỗng trước khi push (marker vẫn nằm trong repo đích)
      git log --oneline <nhánh chính>..feat/<slug>   # đếm commit cho báo cáo
      git push -u origin feat/<slug>
      ```

      (`dev` làm ở worktree riêng thì vẫn push được từ đây — worktree dùng chung `.git`. Clone
      riêng thì push từ trong clone đó.)

      **Phải lọc `docs/plans` ra khỏi phép kiểm đó, không dùng `git status` trần.** Marker của
      flow cố ý không vào commit, mà repo đích (trừ brain, dưới đây) không có dòng `.gitignore` nào
      cho nó — nên `git status` trần **luôn** còn `?? docs/plans/`. Lấy cái đó làm tín hiệu "dev bỏ
      sót" là mọi ticket đều bị trả về bước 3 cho tới khi guard 3 vòng cắt, mà nguyên nhân trông
      chẳng giống triệu chứng. Ngoại lệ: repo đích là chính brain thì `.gitignore` của brain đã chặn
      `**/docs/plans/.flow-active` (để `brain-sync` không đẩy marker), `git status` trần không còn
      dòng đó — lệnh lọc trên vẫn đúng, cứ dùng nguyên.

      **Còn thay đổi chưa commit SAU KHI đã lọc = `dev` bỏ sót, trả lại bước 3.** Điều phối
      **không tự commit hộ**: nó bị chặn `Read` source nên không nhìn được thứ mình đang
      commit, mà commit mù thì đúng là thứ `brain-commit` §2 và `rules` §4 cấm.
- [ ] `rm docs/plans/.flow-active` — **bắt buộc**. Quên thì mọi phiên sau vẫn bị chặn sửa source
      trong repo đó. Thông báo deny của hook có in đường dẫn tuyệt đối của marker, dùng nó.
- [ ] Báo cáo cuối đủ để người bấm quyết mà không phải hỏi lại. Đầu báo cáo: link MR · phạm vi
      ảnh hưởng · cách lùi. Rồi **ba tầng, xếp theo việc người bấm phải làm**, không theo thứ tự
      việc đã xảy ra:

      | Tầng | Chứa gì | Luật |
      |---|---|---|
      | 🔴 **Cần anh quyết** | Câu hỏi mà câu trả lời đổi được quyết định merge | **Tối đa 5**, mỗi câu đóng (có/không, A/B), kèm `path:line` và **"sai thì mất gì"**. Không có thì ghi "không có" — đừng bịa cho đủ |
      | 🟡 **Nên liếc qua** | Hai danh sách **tách riêng**: *chưa chạy được* (chỗ chưa ai nhìn, và vì sao) · *rủi ro còn lại* (đã nhìn, có thể hỏng — gồm mọi Minor từ `README.md`) | Không gộp hai danh sách |
      | 🟢 **Đã có bằng chứng máy** | Test/lint đã chạy + kết quả, dòng tổng của `<RUN>/inventory.md`, AC nào `CÓ` bằng chứng | Chỉ thứ đã **chạy thật**; lời khai của vai không vào tầng này |

      Ý lấy từ `VERIFY.md` của một plugin dev tham khảo: thời gian người bấm bỏ ra phải tỉ lệ với **số quyết
      định cần họ**, không tỉ lệ với cỡ diff. Thiếu một tầng là đẩy rủi ro sang họ.
      *"Chưa chạy được"* khác *"rủi ro còn lại"*: một bên là chỗ mình **chưa nhìn**, bên kia là chỗ
      đã nhìn và thấy có thể hỏng. Gộp hai cái lại làm người bấm tưởng đã phủ hết.

      **Chạy chế độ `KHÔNG APP THẬT` → câu "chưa ai mở app thật để kiểm" phải nằm trong mục
      *chưa chạy được*, viết thẳng ra.** Nó là lựa chọn có chủ ý chứ không phải sơ suất — nhưng
      người bấm merge không đọc `README.md`, và một MR báo `PASS` mà không nói gì thêm thì mặc
      định được hiểu là đã test trên app. Im lặng chỗ này là để họ tin nhầm.
- [ ] **Dán tóm tắt `VERIFY.md` vào description của MR** (ba tầng 🔴🟡🟢 + link, không cần cả file).
      Người bấm merge không đọc được brain, nên bản ở brain chỉ là bản lưu.
- [ ] **`README.md`: `status: done` + `pr: <link PR>`**, sửa dòng của ticket trong `tickets/<app>/INDEX.md` và dời
      xuống cuối bảng.
- [ ] **Commit đồ bền của `<ART>` vào git của brain — commit, KHÔNG push.** Soát các file đó tìm tên,
      email, domain shop, dữ liệu khách trước (xem §Bố cục artifact), rồi add **đúng danh sách dưới đây**
      (cấm `add -A`) và commit theo skill `brain-commit`, mỗi
      ticket một commit. Push vẫn là cổng riêng. File nào chưa có thì bỏ qua (XS không có `README.md`, có thể không có `VERIFY.md`).

      ```
      cd ${CLAUDE_PROJECT_DIR}
      F=(); for f in README.md BRIEF.md BRIEF-*.md PRD.md SRS.md SPEC.md DESIGN.md VERIFY.md FEEDBACK.md parts; do
        [[ -e $ART/$f ]] && F+=($ART/$f); done
      git add -- $F tickets/$APP/INDEX.md
      ```
      MyOwnBrain: thay bước gắn MR lên hệ thống ticket cũ, 2026-11-11.

Báo cáo này ghi ở `<ART>/VERIFY.md` (XS không bắt buộc — ba tầng nằm ở description MR) — ghi đè mỗi vòng, vòng
mới ở trên, cuối file là lịch sử vòng. **Mọi**
lối ra của flow đều ghi nó, không riêng bước 6 (§Cổng bật và vòng đời marker). Thứ đáng giữ trong
`<RUN>` phải chép vào đây trước khi đóng.

## Bước 7 — Chu kỳ phản hồi sau bàn giao

Bàn giao không phải điểm cuối thật: ticket tháng 10/2026 ở trên có **hai chu kỳ sau bàn giao** — mockup đến sau khi
MR đã PASS + APPROVED (22/09), rồi một vòng sửa ba việc (23/09, `r/dev-review-feedback.md`) — và
cả hai chạy tự phát, `state.md` không ghi vòng 23/09 do ai đòi. Chu kỳ 2 **gỡ** link "Watch video"
theo mockup; vòng 23/09 **trả lại** nó. Không chỗ nào ghi rằng đó
là lật một quyết định đã chốt, nên cũng không ai hỏi quyết định nào mới là cái đúng.

Khi có phản hồi mới (comment MR, mockup/spec đến muộn, người giao đổi ý):

1. **Bật lại cổng** — cùng luật §Cổng bật: gõ tay lệnh thì chạy thẳng, model tự nhận ra thì xin gật.
   `README.md` về `status: in-progress`; worktree đã xoá thì dựng lại theo bước 0.
2. **Ghi `<ART>/FEEDBACK.md`**, mỗi mục một dòng `FB-n`: nguồn (ai · ở đâu · ngày) · nguyên văn · **đụng
   quyết định/AC nào**. `n` đánh số **nối tiếp xuyên chu kỳ**, không đếm lại — ID là thứ để lần sau
   trỏ vào.
3. **Soát lật quyết định.** Đối từng `FB` với bảng quyết định đã chốt trong `README.md` và AC trong
   `BRIEF.md`. `FB` nào đi ngược một mục đã chốt → đánh dấu `LẬT <mã quyết định>`, rồi **hỏi người
   giao trước khi làm**, gộp mọi câu vào một lượt (bước 1). Nêu cả hai phía: ai chốt cái cũ, lúc
   nào, vì sao; ai muốn cái mới. Lật được — nhưng phải là lật có chủ ý.
4. **Cập nhật `BRIEF.md`**, rồi nhờ `qa-lead` cập nhật `test-cases.md`: thêm `TC` cho từng `FB`,
   case cũ bị lật thì gạch và ghi `→ TC-m`, không xoá; số `TC` nối tiếp xuyên chu kỳ như `FB`.
   AC đổi thì ghi rõ AC nào, bản cũ → bản mới. Prompt `dev` phải nêu các AC
   đã đổi — test đang ghim AC cũ là bằng chứng rỗng (`rules` §11); chu kỳ 2 của ticket đó có **15 ca**
   harness còn assert fallback cũ, suýt ra FAIL nhầm.
5. **Chạy lại 3 → 6** như một chu kỳ mới. `README.md` ghi `Chu kỳ <k>`; guard 3 vòng **đếm lại** cho
   chu kỳ này.
6. **Bàn giao chu kỳ ≥2**: `VERIFY.md` mở đầu bằng bảng **ĐỔI GÌ TỪ LẦN TRƯỚC** — một dòng mỗi
   `FB`: đã làm gì · bằng chứng chạy thật · commit. **Không gộp** "đã sửa hết"; `FB` nào không làm
   thì ghi lý do. Người bấm vòng này chỉ cần đọc bảng đó — ý lấy từ vòng `--feedback` của step4
   plugin dev tham khảo, chỗ họ đo là cắt thời gian review vòng hai nhiều nhất.

---

## Bố cục artifact — hai nơi cho một ticket

Mỗi sự kiện (giao vai, kết quả vòng, quyết định nguyên văn của anh, đổi `status`) một dòng vào `<RUN>/log.md`: giờ, việc, commit. Quyết định của anh chép thêm vào `README.md`.

```
<worktree>/docs/plans/.flow-active   ← marker hai dòng: mã ticket · đường dẫn <ART>. Bước 0 tạo, bước 6 xoá.

<brain>/tickets/<app>/                                      [git]
    INDEX.md            ← một dòng mỗi feature: Feature · Jira · Flow · Status · Since · Note; done/cancelled ở cuối
    <slug>/             ← <ART>, Ticket dir
        README.md       ← điều phối ghi: frontmatter trạng thái · bước · chu kỳ · số vòng · quyết định đã chốt · LB-n
                          · Minor · câu chờ anh · worktree · MR — không có ở XS
        BRIEF.md        ← đầu vào duy nhất của mọi vai (XS: bản ngắn 5 mục)
        PRD.md · SRS.md · SPEC.md   ← docs BA theo cỡ (khuôn ở skill `writing-ba-docs` của Momoi), nếu có
        DESIGN.md       ← brief thiết kế, hướng chọn, link prototype, nếu có
        VERIFY.md       ← báo cáo cuối ba tầng, ghi ở MỌI lối ra, vòng mới ở trên (XS không bắt buộc)
        FEEDBACK.md     ← FB-n, chỉ có từ bước 7

<worktree>/.run/        ← <RUN>, Run dir — .git/info/exclude, không bao giờ commit, mất theo worktree
    log.md              ← điều phối: một dòng mỗi sự kiện
    dev.md              ← dev: ## Progress · ## Tasks · ## Root cause (ca fix) · ## Premise check (§Bước 5) · ## Round <n>
    test-cases.md       ← qa-lead ghi ở bước 1b, sửa theo LB/FB — oracle chạy của tester. CHỈ case, không ghi kết quả
                          (mọi dòng mở bằng `TC-n ·` hay `| TC-n |` được tính là case)
    test.md             ← tester: ## Verify bug (ca fix) · ## Check <n> · ## Test data (chỉ APP THẬT)
    review.md           ← reviewer: ## Round <n>
    inventory.md        ← inventory.sh, ghi đè mỗi vòng
```

Tiền tố file trong `<RUN>` là chủ file, mỗi file một người ghi. Theo phần (xhigh) mỗi phần một bộ: `dev-<part>.md`,
`test-cases-<part>.md`, `test-<part>.md`, `review-<part>.md`.

**Mỗi vai một file, mục mới nằm ngay dưới dòng tiêu đề file, mục cũ ở dưới.** `dev.md` dòng 1 `# <slug>[ / <part>] · dev`,
dòng 2 `> <n>/<m> done · <n> in progress · <n> waiting · <n> failed · HEAD <sha7> · <dd/mm HH:MM>`. Tiêu đề mục:

| File | Mục |
|---|---|
| `dev.md` | `## Round <n> · commit <sha7> · <dd/mm HH:MM>` — báo cáo vòng; patch ghi lệnh `git diff <a>..<b>`, không lưu file diff |
| `test.md` | `## Verify bug · CONFIRMED\|NOT_REPRODUCIBLE\|WORKS_AS_DESIGNED\|NEEDS REAL APP` · `## Check <n> · commit <sha7> · PASS\|FAIL\|BLOCKED · <dd/mm HH:MM>` (bảng TC, base-red, mutation nằm trong mục Check) |
| `review.md` | `## Round <n> · commit <sha7> · <từ trạng thái> · <dd/mm HH:MM>` |

`<n>` đếm từ 0: vòng 1 của flow là `Round 0` / `Check 0`, vòng 2 là `Round 1` / `Check 1`. Đọc chỉ mục mới nhất
(`grep -n '^## ' <file>` rồi offset/limit), không đọc cả file; kết luận test mới nhất: `grep -m1 '^## Check' <RUN>/test.md`.

Không có `messages/`, không có `evidence/`: ảnh, video, log chạy để ở `$TMPDIR`, xoá sau khi báo cáo. Kết quả ghi bằng
chữ trong `test.md`; ảnh anh cần xem thì gắn link (artifact) trong `test.md` hoặc `VERIFY.md`.

### Tối thiểu theo cỡ

Chỉ tạo file khi có nội dung. Tối thiểu mỗi đường (cỡ ở ngoặc là Level theo khuôn `writing-ba-docs` của Momoi):

| Đường | `<ART>` | `<RUN>` |
|---|---|---|
| **XS** (low) | `BRIEF.md` ngắn + dòng `INDEX.md`. **Không `README.md`**; `VERIFY.md` không bắt buộc | `dev.md` |
| **M** (medium) | + `README.md`, `VERIFY.md` | + `test-cases.md`, `test.md` |
| **L** (high) | như M | + `review.md`, `inventory.md` |
| `fix` | `BRIEF.md` (bug) + `VERIFY.md`; `README.md` khi đường ≥ M | `test.md` (mục Verify bug), `dev.md` (mục Root cause), còn lại theo đường |

Lúc cần, mọi cỡ: `DESIGN.md`, `FEEDBACK.md`, `BRIEF-<chủ-đề>.md`.

**Đường XS không có `README.md`:** trạng thái nằm ở cột Status của `INDEX.md`, kết quả + link MR ở cột Note. Chỗ nào
trong skill này bảo ghi `README.md` (chế độ, chế độ verify, LB, Minor, quyết định) thì ở XS ghi vào `<RUN>/log.md`.

Frontmatter `README.md`: `app` · `jira` (có thể nhiều mã) · `status` · `since` · `reason` (bắt buộc với
`on-hold`, `cancelled`) · `resume_when` (bắt buộc với `on-hold`) · `worktree` · `pr` (bắt buộc với `done`).
`status` là một trong `todo` · `in-progress` · `on-hold` · `done` · `cancelled`; **chỉ điều phối đổi**, theo
lời anh hoặc ở một cổng: bước 0 `todo`, có gật triage `in-progress`, bước 6 `done`, lối ra dừng giữa chừng
`on-hold`, anh bỏ ticket `cancelled`. Đổi ở README thì sửa luôn dòng `INDEX.md`. Không tự ghi trạng thái lên
Workspace. `status` trong frontmatter của `BRIEF.md`/`SRS.md` là trạng thái duyệt docs, không phải ticket.

Đồ bền ở `<ART>` vào git của brain theo bước 6; `<RUN>` không bao giờ commit. **Xoá worktree là mất `<RUN>`
— chấp nhận được**, vì kết luận đã gói trong `VERIFY.md`. Không chia theo nhánh git: một ticket có thể
qua nhiều nhánh, tên nhánh ghi trong `README.md`.

**Trước khi commit đồ bền của brain:** repo này push lên GitHub (public) (MyOwnBrain: 14/12/2026 remote chuyển sang GitHub.) — soát tên, email, dữ
liệu khách hàng, token, `.env` trong các file đó, che hoặc bỏ trước khi `git add`.

**Dọn:** worktree xoá sau khi MR merge thì `<RUN>` đi theo, không ai phải dọn. `on-hold` giữ worktree.
`cancelled`: `VERIFY.md` ghi đã tới đâu và vì sao; worktree chỉ xoá khi anh gật.

`README.md` là bộ nhớ ngoài context của điều phối (nhật ký chi tiết ở `<RUN>/log.md`; XS: `log.md` + dòng `INDEX.md`). Ngắt phiên giữa
chừng vẫn nối lại được — **đọc nó trước khi chạy tiếp**, đừng bắt đầu lại từ đầu.

## Hai luật bàn giao — đây là phần ăn tiền

**Vào.** Prompt giao vai = **đường dẫn + tối đa 5 dòng định hướng**. Cấm dán nội dung brief, test
case, diff, hay báo cáo vai trước. Khuôn:

```
Ticket dir: <ART>      (đường dẫn tuyệt đối)
Run dir: <RUN>         (đường dẫn tuyệt đối)
Đọc <ART>/BRIEF.md — đó là toàn bộ đề bài, tự-chứa.
Vòng 2. Lỗi còn lại: <RUN>/test.md mục ## Check 0. Review chưa xử: <RUN>/review.md mục ## Round 0.
Nhánh: feat/TICKET-1234-export-csv
Ghi báo cáo đầy đủ vào mục ## Round 1 mới, trên cùng <RUN>/dev.md, rồi trả về tóm tắt ≤200 từ (`rules` §10).
```

**Ra.** Vai **tự ghi** báo cáo đầy đủ vào mục mới, trên cùng file của vai trong `<RUN>` (`dev.md` · `test.md` ·
`review.md`), rồi trả về điều phối **≤200 từ**, đúng
bốn phần — đây là thứ điều phối sẽ nhận và parse:

1. Một từ trạng thái: `PASS` | `FAIL` | `APPROVED` | `CHANGES_REQUESTED` | `[BLOCKED] cần X`
2. Số phát hiện theo mức (vd `2 Blocker, 1 Minor`)
3. Đường dẫn file báo cáo đầy đủ
4. Một câu: việc kế tiếp là gì

**Bản ràng buộc phía vai nằm ở `rules` §10**, thứ mọi vai nạp sẵn qua `skills:` — nên prompt chỉ
cần trỏ đường dẫn trong `<RUN>`, không phải dạy lại khuôn trong 5 dòng ít ỏi. Bốn gạch trên đứng đây để
điều phối biết mình chờ gì; **muốn sửa khuôn thì sửa ở `rules` §10**, đừng sửa ở đây.

**Vì sao.** Điều phối **không bao giờ cầm một báo cáo đầy đủ nào**, nên context của nó gần như
phẳng theo số vòng thay vì cộng dồn. Bản đầy đủ không mất — nó nằm trong `<RUN>`, ai cần thì đọc.
Đây là chỗ v1 thua: "dán nguyên văn" giữ được chi tiết nhưng trả bằng context, và context là thứ
quyết định độ trễ.

> **Khác `superpowers:subagent-driven-development` một điểm, cố ý.** Skill đó cấm bắt subagent đọc
> file, bảo dán toàn văn. Nó bảo vệ *độ tin cậy của subagent*; ở đây ràng buộc đã đo được là
> *context của điều phối* (423k). `BRIEF.md` vẫn giữ đúng tính chất skill đó cần — **tự-chứa, một
> lần đọc, không phải đi mò** — nên subagent không thiệt gì, mà điều phối chỉ cầm một đường dẫn.

## Điều phối không chạm source

Luật "điều phối không tự viết code, không tự đọc source" **không có hook nào chặn**: hook `flow-guard`
(18/09–13/11/2026) đã gỡ theo quyết định của anh. Đây là kỷ luật của phiên điều phối — `rules` §3 gọi
đúng thứ này là lời nhắc, không phải hàng rào. v1 từng vi phạm ngay lần chạy đầu (33 lượt `Edit`, 0
lượt gọi `brain-dev`), nên tự canh mình.

**Vì sao không đọc cả source:** đo phiên 18/09 — điều phối không sửa một dòng source nào nhưng **tự
đọc 8 file source + 19 lệnh `grep`**, và context vẫn leo lên 266k. Đọc mới là thứ bơm context.

Được đọc/ghi: file ngoài repo, `docs/plans/`, Ticket dir ở `<brain>/tickets/`, Run dir `<worktree>/.run/`, scratchpad; đọc file ở gốc
repo (`CLAUDE.md`, `README.md`, `package.json`) để định hướng; `git status`/`log`/`branch`/`push`/`fetch`,
`diff --stat` và `inventory.sh`. Cần biết gì trong code thì **hỏi vai**, rồi lấy câu trả lời từ báo cáo
của nó trong `<RUN>`. Đó cũng là lý do mục 4 của brief không còn do điều phối tự điền.

### Cổng bật và vòng đời marker

**Ai được bật.** Hai đường vào skill, hai luật khác nhau:

| Vào bằng đường nào | Trước khi ghi `.flow-active` |
|---|---|
| Chủ brain **gõ tay** `/brain-flow` hoặc `/brain-fix` | Chính lệnh đó là cái gật — chạy thẳng, không hỏi lại |
| Model **tự triệu tập** skill từ lời nói thường | Chạy triage, trình kết quả, **xin gật bằng `AskUserQuestion`**. Chưa gật thì **không** ghi marker, **không** gọi vai nào |

Vì sao tách hai đường: bật flow là gọi cả dàn vai — tốn và chạy ra ngoài lượt này. Gõ lệnh là đã biết mình gọi gì; model tự nhận diện thì chưa chắc nhận diện đúng — một câu
"sửa hộ chỗ này" có thể chỉ là sửa một dòng, không đáng cả dàn vai.

**Đây là tầng mềm, đừng nói khác đi.** Nó là chữ trong file này, không phải hook. `rules` §3 gọi đúng thứ
này là lời nhắc, không phải hàng rào.

**Bật** ở bước 0. **Tắt ở MỌI lối ra**, không riêng bước 6:

| Lối ra | Ở đâu |
|---|---|
| Bàn giao xong | bước 6 |
| Requirement thiếu, dừng hỏi người giao | bước 1 |
| Guard 3 vòng, `[CẦN NGƯỜI QUYẾT]` | bước 5 |
| `NOT_REPRODUCIBLE` / `WORKS_AS_DESIGNED` | `fix` bước A |
| `CLARIFY` xong: câu hỏi vào `README.md`, `VERIFY.md` `CHƯA HOÀN CHỈNH` (không marker) | bước 1 |
| `VERIFY` xong (không bật marker) | bước 6 |
| `REVIEW-BOT` xong (`APPROVED` ∥ `PASS`) | bước 6 |
| `REVIEW-BOT` chờ bot dev sửa (có thể hàng giờ): gỡ marker, handoff `CHƯA HOÀN CHỈNH`; tiếp tục thì bật lại | bước 4–5 |
| `[BLOCKED]` bất kỳ, hoặc anh bỏ giữa chừng | bất kỳ đâu |

Lý do phải liệt kê hết: các lối ra không phải bước 6 **đều bỏ qua bước 6**, nên "xoá ở bước 6" một mình là
để hở từng chỗ đó. Marker kẹt lại là file rác trong repo đích, trông như flow vẫn đang chạy.

Thông báo deny của hook in sẵn đường dẫn tuyệt đối của marker; đó là cách gỡ nhanh nhất khi đã lỡ.

**Mọi lối ra cũng ghi `VERIFY.md`** (XS không bắt buộc), cùng khuôn ba tầng của bước 6, **và đổi `status`** ở `README.md` + `INDEX.md`
(§Bố cục artifact): dừng chờ người → `on-hold` kèm `reason`, `resume_when`; anh bỏ → `cancelled` kèm `reason`. Lối ra nào không phải bước 6
thì dòng đầu là `CHƯA HOÀN CHỈNH — dừng ở bước <X> vì <Y>`, rồi điền những tầng đã có: đã làm gì,
đã chạy gì, câu nào đang chờ ai. Dừng giữa chừng chính là lúc người giao **cần** báo cáo nhất —
guard 3 vòng hay `[BLOCKED]` mà chỉ để lại một dòng trong chat thì phiên sau phải đọc lại cả `<RUN>`
mới biết đang ở đâu. Ý lấy từ luật A11 của plugin dev tham khảo: *"chạy hỏng nên không có báo cáo" chính là
lúc cần báo cáo nhất*.

## Luật xuyên suốt

*(`fix` trỏ sang mục này — đừng chép đi đâu, `rules` §1 cấm nhân bản.)*

- **Song song khi được, nối đuôi khi buộc phải.** Cấm song song khi bước sau cần kết quả bước
  trước (không review được code chưa viết). **Cho song song khi hai vai đọc cùng một input và
  không đọc kết quả của nhau** — bước 4 là ca đó, bước 1b ∥ 2 (đường L) cũng vậy. Bước 3 ở
  `APP THẬT` là ca thứ ba: dev và tester dựng dữ liệu đọc chung `test-cases.md`, mỗi bên ghi vào chỗ
  của mình.
- **Không tóm tắt khi bàn giao — nhưng cũng không dán.** Trỏ đường dẫn. Bản đầy đủ nằm trong `<RUN>`.
- **Người viết code không verify code của mình.**
- **Không đoán kết quả subagent.** Đọc tóm tắt thật rồi mới quyết. Chưa chạy mà nói đã chạy là vi
  phạm `rules` §5.
- **Cắt bước thì nói rõ đã cắt gì và vì sao.** Bước 0 đã cho ba đường sẵn — dùng nó, đừng tự chế
  đường thứ tư rồi im lặng.
