# CODEX: ĐƯA VIDEO QUANG AUTOMATION VÀO HÀNG CHỜ ĐĂNG

Làm xong mỗi video (đã đạt chuẩn trong D:\QUANG_AUTOMATION\AGENTS.md) thì làm các bước dưới. Không hỏi anh Quang; lỗi thì ghi vào D:\QUANG_AUTOMATION\06_SO_LIEU\TRANG_THAI.md.

## Lần đầu (1 lần)
```powershell
cd D:\QUANG_AUTOMATION
git clone --filter=blob:none --no-checkout -b video https://github.com/Cao1511/kho-video-dt kho-github
cd kho-github
git sparse-checkout set qa web-jobs web-results
git checkout video
```
Nếu `git push` đòi đăng nhập: Windows sẽ mở cửa sổ đăng nhập GitHub (tài khoản Cao1511) – ghi vào TRANG_THAI.md để anh đăng nhập 1 lần.

## Mỗi video
0. Đọc và làm đúng `qa/QUY_CHUAN_VIDEO_QA.md` (bản chuẩn cao nhất, 1080×1920, mô phỏng isometric như QA-Lime; mã dựng D:\QUANG_AUTOMATION\07_MAU_CHUNG\QA-Lime-FHD). Video phẳng 2D/sơ sài thì KHÔNG đưa vào hàng chờ.
1. Đặt tên `<yyyymmdd>-<ten-khong-dau>` (vd `20261218-thang-may-3-tang`). Video theo quy chuẩn AGENTS.md mục 4: 1080×1920, 20 fps, 24 giây, không nhạc nền, không giọng đọc, chỉ tiếng thiết bị; ≤ 50 MB.
2. Chép video vào `kho-github\qa\video\<ten>.mp4` (giữ bản gốc ở 04_SAN_SANG_DANG).
3. Viết `kho-github\qa\caption\<ten>.json`:
```json
{"ten":"Tên bài tiếng Việt","file":"qa/video/<ten>.mp4","tiktok_title":"Tên bài | PLC",
 "vi":"<câu hỏi mở đầu>\n\n<2–3 câu giải thích logic>\n\n<câu hỏi mời bình luận> Bình luận bên dưới nhé.\n\nMô phỏng minh họa – kiểm tra kỹ trước khi dùng trên máy thật.\n\n#plc #ladder #tudonghoa #automation #dienconghiep #<chủ đề> #quangautomation",
 "yt_title":"<tiêu đề tiếng Anh ≤ 45 ký tự, kết thúc #PLC>",
 "yt_text":"<câu hỏi tiếng Anh>\n\n<2–3 câu giải thích>\n\n<câu hỏi mời bình luận>\n\nIllustrative simulation - verify carefully before using on a real machine.\n\n#PLC #LadderLogic #IndustrialAutomation #Automation #Shorts"}
```
   Không emoji, không link, không số điện thoại.
4. Viết lệnh thêm dòng Sheet `kho-github\web-jobs\qa-<ten>.json`:
```json
{"steps":[{"tab":"Quang Automation","sheet_update":[{"stt":"moi","fields":{
 "Tên máy":"<Tên bài tiếng Việt>","Link video":"qa/video/<ten>.mp4","Trạng thái":"Chờ đăng"}}]}]}
```
5. Đẩy lên (1 lệnh):
```powershell
git pull --rebase origin video; git add qa web-jobs; git commit -m "QA: them video <ten>"; git push origin video
```
6. Sau ~1 phút kiểm tra `web-results\qa-<ten>.json` (git pull): `"ok": true` là xong – dòng mới đã vào Sheet, lịch tự đăng sẽ lo phần đăng. Ghi STT nhận được vào TRANG_THAI.md.

## Không được
- Không sửa/xoá gì ngoài `qa/` và file `web-jobs/qa-*.json` của mình. Không đụng `video/`, `_tools/`, `.github/` (của Máy Đức Thành).
- Không tự đăng lên mạng xã hội.
