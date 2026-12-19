# MyOwnBrain

Bộ não cá nhân cho Claude Code và Codex: luật làm việc, memory, skill `brain-*` và 9 vai agent.
Brain là một workspace riêng, **không cài vào** `~/.claude`, `~/.codex`, `~/.agents`: mở phiên bằng
`claude-brain` / `codex-brain` từ repo nào cũng được, gốc phiên là brain.

> Repo này là **GitHub public** (`Truonghioo4/secondbrain`). File nào không bị `.gitignore` chặn coi như đã
> công khai — secret chỉ để trong `private/` (xem `private/README.md`).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `AGENTS.md` · `CLAUDE.md` | Luật làm việc — **một nguồn** ở `AGENTS.md` (luật chung + phần riêng Claude Code + phần riêng Codex). `CLAUDE.md` chỉ import `@AGENTS.md` |
| `.agents/skills/` | Toàn bộ skill (22), dùng chung cho Claude và Codex. Skill riêng của brain mang tiền tố `brain-` (9 cái) |
| `.agents/agents/` | 9 vai `brain-*` (dev, qa-tester, reviewer, pm…), mỗi file chỉ phần riêng của vai |
| `.agents/rules/` | Rule tự nạp mọi phiên (`memory-protocol.md`). Claude đọc qua symlink `.claude/rules`, Codex qua hook `SessionStart` |
| `.claude/` | `skills`, `agents`, `rules` là **symlink** tới `.agents/`; `settings.json` |
| `.codex/` | `config.toml`, `hooks.json` (nạp rule + memory đầu phiên), định nghĩa vai `agents/*.toml` |
| `memory/` | Auto memory: `MEMORY.md` là mục lục, mỗi file một mẩu. Ghi qua skill `brain-memory` |
| `private/` | Kho secret `keys.json` + script `get-keys`. **Gitignore**, chỉ track khuôn và script |
| `.playwright/` | `cli.config.json` — config `playwright-cli` duy nhất; `profiles/` — profile Chrome (gitignore) |
| `tools/` | Script vận hành: `brain-shell.zsh`, `brain-sync.sh`, hook Codex, định dạng memory… (`tools/README.md`) |
| `00-inbox/` … `90-reference/` | Sổ tay của chủ brain (inbox, to-do, daily, họp, project, bài học, hướng dẫn, quyết định, người) |
| `ABOUT-ME.md` · `ROLE-GUIDE.md` · `SKILLS.md` | Con trỏ theo chuẩn brain gốc — trỏ về nội dung thật, không chép lại |

## Cài lên máy mới

Cần `git`, `zsh`, `jq` (`brew install jq`). Tuỳ chọn, chỉ khi test UI: Node + `npm i -g @playwright/cli`.

```bash
git clone https://github.com/Truonghioo4/secondbrain.git ~/Workspaces/MyOwnBrain
zsh ~/Workspaces/MyOwnBrain/install.sh
```

`install.sh` chạy lại bao nhiêu lần cũng được. Nó làm đúng sáu việc:

1. Thêm **một dòng** `source …/tools/brain-shell.zsh` vào `~/.zshrc` → có lệnh `claude-brain`, `codex-brain`.
2. Tắt auto memory cho phiên `claude` trơn; ghi đường dẫn memory tuyệt đối của máy này vào
   `.claude/settings.local.json` (gitignore) — `autoMemoryDirectory` không nhận đường dẫn tương đối.
3. Link `~/.local/bin/get-keys` → `private/get-keys`; nhắc nếu chưa có `private/keys.json`.
4. `chmod +x` cho script của skill và `tools/`.
5. Cho `~/.playwright/cli.config.json` thành symlink tới `.playwright/cli.config.json` (máy có config riêng
   thì thay luôn, không sao lưu); có `playwright-cli` thì cài Chrome for Testing đúng bản.
6. Nhắc nếu chưa bật auto-sync.

Sau đó:

- **Dựng kho secret** theo `private/README.md`. Clone về không có `keys.json` — `get-keys` trả rỗng là kho
  chưa dựng, không phải mất token.
- **Auto-sync** (tuỳ máy): `bash tools/brain-sync.sh install` — commit + push mỗi giờ. Chưa bật thì commit ở
  máy đó nằm lại local.
- **Đăng nhập trình duyệt** (nếu dùng Playwright): mở profile `--headed` rồi đăng nhập tay —
  `.playwright/profiles/README.md`.
- Clone ở đường dẫn khác hoặc dời chỗ clone thì chạy lại `install.sh`.

Kiểm sau khi cài (mở shell mới trước):

```bash
get-keys --list                     # nếu đã dựng kho secret
claude-brain                        # phiên Claude gốc ở brain
cd ~/Workspaces/MyOwnBrain && codex debug prompt-input | grep -o 'brain-[a-z0-9-]*:' | sort -u
                                    # 18 dòng: 9 skill + 9 vai (đo 18/12/2026)
```

## Dùng

| Việc | Cách |
|---|---|
| Mở phiên có brain | Đứng ở repo nào cũng gõ `claude-brain` hoặc `codex-brain`. Repo đang đứng được thêm bằng `--add-dir` |
| Mở lại phiên cũ | `claude-brain --resume` — phiên lưu dưới project của brain, không phải của repo đích |
| Phiên sạch | `claude` / `codex` trơn: không có gì của brain |
| Gọi skill | Claude: `/brain-commit`. Codex: `$brain-commit`. Skill khác Claude tự gọi khi việc khớp mô tả |
| Gọi vai | Nói rõ "dùng subagent `brain-dev` để …". Viết `@brain-dev` **không** gọi vai — `@` là mention file |

**Đánh đổi đã chốt:** phiên gốc ở brain **không nạp** cấu hình cấp dự án của repo đích
(`.claude/settings*.json`, hook, `.mcp.json`, `.claude/agents|commands|skills`, `.codex/`) vì cả hai nền chỉ
đọc chúng ở gốc phiên. `claude-brain`/`codex-brain` in cảnh báo liệt kê thứ bị bỏ; việc cần guard, MCP hay
agent riêng của repo thì mở `claude`/`codex` trơn trong repo đó. `CLAUDE.md` của repo đích thì vẫn nạp
(`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`).

### Codex khác Claude Code

Codex đọc `AGENTS.md` (cùng file Claude import), thấy skill qua `.agents/skills/`, và nạp rule + mục lục memory bằng hook
`SessionStart` (`.codex/hooks.json` → `tools/codex-memory-hook.sh`). Mỗi `CODEX_HOME` phải trust hook một
lần: mở `codex-brain`, gõ `/hooks`, duyệt — chưa trust thì Codex bỏ qua im lặng. Trần `AGENTS.md` nâng lên
64 KiB trong `.codex/config.toml`.

| Khác | Brain bù thế nào |
|---|---|
| Vai `brain-*` | Codex có vai trong `.codex/agents/*.toml`; ngoài ra `spawn_agent` với message bảo đọc `.agents/agents/brain-<vai>.md` |
| `/brain-flow`, `/brain-fix` | **Chưa bù.** Hai quy trình gọi vai qua tool `Agent` của Claude; Codex thấy skill nhưng bước giao vai chưa chạy đúng |
| Rule có `paths:` | Chưa có đường nạp ở Codex (brain hiện không có rule nào như vậy) |
| Memory | Hook in `MEMORY.md` vào đầu phiên; memory native của Codex tắt. Ghi vẫn qua `$brain-memory` |
| `AskUserQuestion` | Codex chỉ có `request_user_input` trong Plan mode; ngoài đó skill in lựa chọn đánh số rồi dừng chờ |

## Rule và memory

Hai kênh tự chạy, không phải gõ lệnh. Thứ gì đi kênh nào: `.claude/rules/memory-protocol.md`.

**`.claude/rules/`** — ràng buộc luôn phải tuân.

- File không khai `paths:` nạp ở **mọi phiên** (`memory-protocol.md` cố ý vậy để cổng duyệt memory luôn có mặt).
- File khai `paths:` chỉ nạp khi chạm file khớp glob. Glob **chỉ nhận đường dẫn tương đối** tính từ gốc phiên,
  nên không khớp file của repo đích thêm bằng `--add-dir`.
- Viết rule bằng giọng quy ước, không viết như dữ kiện lạ ("mã bí mật là X") — Claude coi đó là nội dung chèn
  đáng ngờ. Tránh brace `{a,b}` trong `paths:`: vượt ngân sách pattern là khớp 0 file mà không báo lỗi.

**`memory/`** — điều về chủ brain và việc đang dở.

- Một thư mục phẳng dùng chung cho mọi repo mở qua `claude-brain`.
- `MEMORY.md` chỉ là mục lục, trần **200 dòng / 25 KB** — quá trần thì phần dư im lặng không được nạp.
- Ghi hay sửa memory phải qua cổng duyệt của skill `brain-memory`. Memory đi lên GitHub public cùng repo.

## Sửa nội dung

Sửa thẳng file trong repo. Mỗi tiến trình `claude`/`codex` mới đọc lại skill và vai từ đĩa; phiên tương tác
đang chạy thì nên mở phiên mới để chắc chắn thấy thay đổi.

## Gỡ

Xoá dòng `source …/tools/brain-shell.zsh` trong `~/.zshrc`. Muốn phiên trơn có lại auto memory thì bỏ
`"autoMemoryEnabled": false` trong `~/.claude/settings.json`. Tuỳ chọn: xoá symlink `~/.local/bin/get-keys` và
`~/.playwright/cli.config.json`.
