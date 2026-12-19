---
type: guide
status: active
---

# Sync Guide — Brain Folder

> **MyOwnBrain: đừng làm theo phương án auto-sync ở đây.** Brain này ở `~/Workspaces/MyOwnBrain`,
> remote `origin` = GitHub (`Truonghioo4/secondbrain`, public, từ 14/12/2026), nhiều phiên cùng commit một lúc — `-X theirs` sẽ đè mất việc của
> phiên khác. Auto-sync 1 tiếng dùng `tools/brain-sync.sh` (cài: `bash tools/brain-sync.sh install`):
> conflict giữ cả hai bản, file dính secret/sai khuôn giữ ở máy. Lý do chỉnh so với prompt của chủ brain
> ghi ở đầu script.

Sau khi setup xong, folder `~/my-brain/` đang nằm trên máy local. Guide này hướng dẫn sync lên cloud để dùng được ở nhiều máy.

---

## 1. Tại sao cần sync

- Dùng được ở nhiều máy (Mac văn phòng, laptop, máy ở nhà) — mở folder ở đâu là data mới nhất.
- Backup tự động — mất máy không mất notes.
- Lịch sử commit là journal cá nhân — biết mình đã làm gì, khi nào.

---

## 2. Tạo remote repo (bắt buộc private)

> **QUAN TRỌNG:** Repo PHẢI private — folder chứa note nội bộ, quyết định, context công việc của bạn.

Dùng 1 trong 2:
- Github.com
- Gitlab.com

Tạo cron tự động sync 2 chiều với git repo (cron/launchd)

## 3. Bảo mật

- `.gitignore` đã có sẵn: `private/`, `.env`, `.state/` — không bao giờ tự nhiên bị commit.
- Repo PHẢI private — không để public dù là "chỉ để test".
- Không paste API key, token, password vào daily note hay inbox — để vào `private/` nếu cần lưu.
- **Nếu lỡ commit secret:** revoke ngay trên service đó (GitHub token, API key...). Force-push xoá lịch sử không đủ — remote đã có bản sao. Revoke là bước bắt buộc, không thể bỏ qua.
