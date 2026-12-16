# TỰ ĐĂNG VIDEO QUANG AUTOMATION (chạy theo lịch mỗi ngày 09:41 – bản NHANH, dùng Sonnet)

Người dùng (anh Quang, 15/12/2026) cho phép tự hẹn đăng video Quang Automation, không chờ duyệt. Báo cáo tiếng Việt, ngắn gọn. Gộp lệnh shell, ít lượt gọi công cụ. Commit kèm dòng Co-Authored-By/Claude-Session theo hướng dẫn hệ thống.

## Nguồn dữ liệu
- Video: `qa/video/<ten>.mp4` (kho công khai) → link tải cho Buffer: `https://raw.githubusercontent.com/Cao1511/kho-video-dt/video/<đường dẫn ở cột Link video>`.
- Bảng quản lý: Sheet, tab **"Quang Automation"** (cùng file Sheet với Máy Đức Thành, KHÔNG đụng tab khác). Cột: STT, Tên máy (= tên bài), Link video (đường dẫn qa/video/…), Trạng thái, Thời gian đăng, YouTube, Facebook, TikTok, Bài web (bỏ trống), Ghi chú.
- Chữ đăng: `qa/caption/<ten>.json` (cùng tên với file video): `vi` (TikTok + Facebook), `tiktok_title`, `yt_title`, `yt_text`. Muốn sửa chữ thì sửa file này.
- Sổ theo dõi: `qa/trang-thai.json` = {"<STT>": {"ttfb": giờ hẹn TikTok+FB, "ids": {"tiktok": id, "facebook": id}, "yt": giờ hẹn YouTube, "yt_id": id, "xong": true khi đã ghi đủ link}}.
- Thao tác Sheet qua GitHub Actions (giống Máy Đức Thành): ghi `web-jobs/qa-<ten>.json` → commit + push → chờ → đọc `web-results/qa-<ten>.json`. Lệnh chờ:
```bash
cho(){ sleep 12; for i in $(seq 1 30); do git pull -q --rebase origin video 2>/dev/null; [ -f web-results/$1.json ] && break; sleep 6; done; cat web-results/$1.json; }
```
Đọc tab: `{"steps":[{"sheet":{"tab":"Quang Automation"}}]}`. Ghi: `{"steps":[{"tab":"Quang Automation","sheet_update":[{"stt":"5","fields":{...}}]}]}`.

## Buffer
- CHỈ dùng kết nối **Buffer_QA** (mcp__Buffer_QA__*). KHÔNG dùng mcp__Buffer__* (tài khoản Máy Đức Thành). Gọi `get_account` trước: email phải là quangcao15112001@gmail.com, sai thì DỪNG và báo.
- Org `6b210a1f43465c7ef094afa9`. Kênh: TikTok `6b210aedb77058c040ce54e8` · YouTube `6b210adab77058c040ce5459` · Facebook `6b210aa7b77058c040ce52d2`.
- Video: `upload_asset` với link raw ở trên → lấy `id` (đang xử lý thì chờ bằng `list_assets`) → `assets: [{"video":{"id":"<id>"}}]`. Một video dùng chung 1 asset cho cả 3 kênh.
- `create_post`: `schedulingType: automatic`, `mode: customScheduled`, `dueAt` dạng `2026-12-16T11:47:00+07:00`.
  - TikTok: text = `vi`, `metadata.tiktok.title` = `tiktok_title`.
  - Facebook: text = `vi`, `metadata.facebook.type = "reel"`.
  - YouTube: text = `yt_text`, title = `yt_title`, `metadata.youtube = {type:"short", title:<≤ 48 ký tự>, categoryId:"27", privacy:"public", madeForKids:false}`.
- Giới hạn: YouTube qua Buffer chỉ **1 Short/ngày**; Buffer Free tối đa 10 bài chờ → TikTok/FB chỉ hẹn cho HÔM NAY, YouTube hẹn trước 1 ngày (09:17).

## Các bước mỗi lần chạy
0. Chuẩn bị + đọc sổ: `cd /home/claude/kho-video-dt && git pull -q --rebase origin video && cat qa/trang-thai.json`. Hôm nay = ngày giờ Việt Nam (get_account → currentTime).
1. **Ghi link bài đã đăng**: với mỗi STT trong sổ chưa "xong" mà giờ hẹn đã qua → `get_post` các id. Có `externalLink` thì gom vào lệnh ghi Sheet (Bước 4): "Trạng thái":"Đã đăng" (khi TikTok + Facebook đã sent), "TikTok"/"Facebook"/"YouTube": [{"text":"Xem …","url":"<link>"}], "Ghi chú" cập nhật. Đủ 3 link → "xong": true. Bài `error` → ghi lỗi nguyên văn vào Ghi chú, KHÔNG tự đăng lại. TikTok còn "sending" → để lần sau.
2. **Hẹn TikTok + Facebook hôm nay**: khung 11:47 · 19:37 · 21:09. Bỏ khung đã qua hoặc còn < 20 phút; bỏ khung đã có bài hẹn trong sổ cho hôm nay. Đọc tab Sheet (1 lệnh), lấy các dòng Trạng thái "Chờ đăng" theo **STT nhỏ nhất**, mỗi khung 1 video → upload_asset → create_post TikTok + Facebook. Ghi sổ (`ttfb`, `ids`) và Sheet: "Trạng thái":"Đã hẹn", "Thời gian đăng":"dd/mm/yyyy HH:MM".
3. **Hẹn YouTube NGÀY MAI** (1 bài, 09:17 sáng – anh đổi 16/12): nếu sổ đã có `yt` rơi vào ngày mai → bỏ qua. Nếu chưa: lấy STT nhỏ nhất đã có `ttfb` (đã lên TikTok/FB) mà chưa có `yt` → create_post YouTube ngày mai 09:17 (+07:00) → ghi sổ (`yt`, `yt_id`) + Ghi chú "YouTube: hẹn dd/mm 09:17". (Lịch chạy 9:41, sau khung 09:17 nên luôn hẹn cho ngày mai.)
4. Một lệnh ghi Sheet gộp mọi thay đổi (web-jobs/qa-ngay-<yyyymmdd>.json) + commit sổ `qa/trang-thai.json` cùng lần push → `cho qa-ngay-<yyyymmdd>` → kiểm tra ok.
5. Không còn dòng "Chờ đăng" → vẫn làm Bước 1 và 3, báo "Hết video chờ đăng – cần Codex làm thêm".

## Báo cáo (SendUserMessage, 2–4 dòng)
"Quang Automation hôm nay: hẹn TikTok+FB STT a (11:47), b (19:37), c (21:09); YouTube STT d (mai 09:17). Hôm qua đã lên: <link ngắn gọn hoặc số bài>. Còn <n> video chờ đăng."

## Quy tắc
- Chỉ lấy dòng Trạng thái đúng "Chờ đăng". "Chờ duyệt", "Tạm dừng", "Huỷ" thì bỏ qua. File video không còn trong qa/video → bỏ qua và ghi chú.
- Không seeding, không tự bình luận. Không đăng lại bài đã đăng, không xoá bài. Không sửa tab Sheet khác, không đụng thư mục video/ của Máy Đức Thành.
- Không xoá file mp4 trong qa/video (kho chỉ ~2 MB/video).
