---
name: sync-brain
description: Đồng bộ brain với GitHub ngay — chạy tools/brain-sync.sh (commit + pull + push), đọc log, báo kết quả; cài lịch tự sync mỗi giờ nếu máy chưa có. Use when the user says "sync brain", "/sync-brain", "đẩy brain lên", "đồng bộ brain", hoặc trước khi đổi máy.
---

# /sync-brain

Brain là repo **GitHub public** `Truonghioo4/secondbrain` (nhánh `master`). Việc sync do
`tools/brain-sync.sh` làm: commit thay đổi, kéo bản remote về, đẩy lên — một lượt.

## Khi nào dùng

- Trước khi đổi máy, hoặc vừa sang máy khác và muốn kéo bản mới nhất.
- Máy chưa cài lịch tự sync (commit nằm lại local).
- Nghi sync bị kẹt (log có `stall`).

## Quy trình

1. Đứng ở thư mục brain (`$BRAIN_ROOT`). Có thao tác git đang dở (rebase, merge) thì dừng, báo anh.
2. Chạy một lượt: `bash tools/brain-sync.sh`
3. Đọc kết quả: `tail -5 ~/Library/Logs/brain-sync.log` · `git status -sb` · `git log --oneline -3`.
   Dòng log có `stall` hay `notify` thì đọc nguyên dòng đó cho anh — đó là việc cần người xử lý.
4. Máy chưa có lịch tự sync (`launchctl list | grep brain-sync` rỗng): nói rõ, đề nghị
   `bash tools/brain-sync.sh install` (LaunchAgent chạy mỗi giờ) — cài là việc của anh quyết.

## Script tự lo những gì

- **Giữ ở máy, không đẩy:** file giống secret, file quá 20MB, memory sai khuôn (`tools/memory-format.sh`).
  Có file bị giữ thì cả cụm `memory/` chờ theo, tới khi sửa xong.
- **Conflict:** giữ bản máy này, bản remote lưu cạnh thành `<file>.conflict-<host>-<giờ>.bak` — xem rồi gộp tay.
- **Không chạy** khi repo đang dở rebase/merge hay không ở nhánh `master`: ghi `stall` vào log rồi thoát.

## Lưu ý

- Mọi file không bị `.gitignore` chặn sẽ lên GitHub public. Soát trước khi sync nếu vừa tạo file lạ ở gốc brain.
- Lỗi xác thực khi push: `gh auth status`.
