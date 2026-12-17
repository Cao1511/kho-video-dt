# QUANG AUTOMATION • Quy chuẩn sản xuất video PLC

**Bản chốt ngày 15/12/2026 · QA-Lime Full HD · 5 bài song ngữ Việt–Anh**

Dùng tài liệu này cùng mã trong `D:\QUANG_AUTOMATION\07_MAU_CHUNG\QA-Lime-FHD`. Mốc đối chiếu là năm video Ladder xanh lá mạ. Khán giả chưa học PLC phải nhìn thấy nguyên nhân và kết quả trên máy. Người học PLC phải lần được đường tín hiệu đến đúng điều kiện quyết định đầu ra.

## 1. Bản giao và thông số khóa

| STT mới | Tên tệp trong D:\QUANG_AUTOMATION\04_SAN_SANG_DANG | Mẫu cũ, WAV | Nội dung cần giữ |
|---|---|---|---|
| 001 | 001-bai-do-xe-tu-dong.mp4 | QA-2, 2.wav | Bãi 5 chỗ, ban đầu 3 xe, CTUD |
| 002 | 002-hai-bom-luan-phien.mp4 | QA-1, 1.wav | Đổi lượt sau khi cấp xong, P1 lỗi thì P2 tiếp quản |
| 003 | 003-cua-truot-tu-dong.mp4 | QA-3, 3.wav | PIR, tia chắn, cửa hai cánh và TOF 3 s |
| 004 | 004-dem-du-5-hop-thi-dung.mp4 | QA-4, 4.wav | CTU đủ 5, dừng băng, đèn nháy, reset |
| 005 | 005-loc-nhieu-khi-dem-hop.mp4 | QA-5, 5.wav | TON 200 ms trước CTU, đủ 5 vẫn chạy |

**Chú ý hoán đổi 001 và 002.** Lệnh dựng nhận số mới. Bộ dựng tự đổi sang chỉ số nguồn. Tuyệt đối không đổi tên WAV hoặc tráo mô hình thủ công.

- Dọc 9:16, **1080 × 1920 px**, pixel vuông, 20 fps cố định. Một khung dài 0,05 s. Phim dài 24,000 s, đúng 480 khung đánh số 0–479. Thời điểm khung k là k/20. Khung cuối bắt đầu tại 23,95 s.
- MP4 H.264, libx264, yuv420p, CRF 14, preset veryfast, 4 luồng, faststart. AAC stereo 48 kHz, đặt 192 kbps. Hai thứ tiếng cùng khung. Không đánh số tập trên tiêu đề. Số 01–03 tại thẻ Ladder là số nhánh.
- Bảo toàn nội dung, trạng thái và nhịp âm thanh. Dựng từ hình học, chữ, logo gốc và WAV. Không dùng video cũ làm đầu vào hình. MP4 cũ chỉ dùng đối chiếu sau xuất.

## 2. Bố cục Full HD

Gốc tọa độ ở góc trên trái. Các khoảng sau tính cả hai đầu, không chồng dòng. Đơn vị là pixel thành phẩm.

| Dòng ảnh | Cao | Thành phần và cách đặt |
|---|---:|---|
| 0–134 | 135 | Nền navy. Logo QA trái tại x 31,5, y 39, rộng 408, cao 51. Tên Việt và Anh căn phải x 1045,5, tâm y 45 và 93, cỡ 39 và 25,5, rộng tối đa 576. |
| 135–863 | 729 | Mô phỏng rộng 1080, nền sáng lưới mờ. Đặt thẻ trạng thái sát thiết bị, chừa đường chuyển động. |
| 864–923 | 60 | Thanh navy, PLC / LADDER bên trái, chấm xanh và MÔ PHỎNG bên phải. |
| 924–1529 | 606 | Ba thẻ Ladder. Góc trái x 21, mép phải x 1059. Đỉnh y 936, 1131, 1326. Khoảng cách hai đỉnh 195. Tâm dây ngang y 1065, 1260, 1455. |
| 1530–1661 | 132 | Bốn tín hiệu theo lưới 2 × 2. Gốc x 27 và 547,5. Gốc y 1530 và 1588,5. Mỗi ô 504 × 51. Có đèn, địa chỉ, tên và 0/1. |
| 1662–1919 | 258 | Việt vàng đậm cỡ 42, tâm (540, 1731), tối đa 996. Anh trắng thường cỡ 31,5 ≈ 32, tâm (540, 1800), tối đa 990. Tiến trình x 48–1032, y 1866, nét danh nghĩa 4,5. |

**Quy tắc nhân 1,5.** Tất cả vị trí, lề, bán kính, chữ, logo và độ dày nét từ hệ tọa độ thiết kế 720 × 1280 đều nhân 1,5 đúng một lần. Mã giữ tọa độ thiết kế để không phải sửa từng điểm. Vẽ ở 3× rồi thu 1/2 bằng INTER_AREA. Khung trung gian 2160 × 3840, cảnh 2160 × 1458. Hệ số thực 3/2. Dùng tọa độ dưới pixel cho kích thước lẻ, làm tròn khi raster hóa. Thanh tiến trình vẽ trực tiếp trên bản đích có khử răng cưa. Không nhân thêm 1,5 trong models.py.

Segoe UI Bold cho nhãn và tiêu đề, Segoe UI thường cho dòng Anh, Consolas Bold cho địa chỉ PLC. Tên nhánh 27 px, nhãn tiếp điểm 28,5 px, cuộn dây 30 px, Q ON/OFF 22,5 px, tên tín hiệu 25,5 px. Rút gọn câu trước khi giảm cỡ. Không để logo, chữ, số hoặc nhãn che điểm cảm biến.

## 3. Màu và đường dẫn Ladder

| Công dụng | Màu |
|---|---|
| Navy, chữ đậm, chữ phụ | #0D2238, #122E46, #47647B |
| Cyan, vàng, đỏ cảnh báo | #39D9F7, #FFBF43, #DC423D |
| Nền mô phỏng, lưới, nền vùng PLC | #F4F8FA, #E6EEF3, #E7EEF4 |
| Xanh lá mạ đang dẫn, nền nhánh bật, tên nhánh bật | #01F601, #E6FAEF, #00542F |
| Dây chưa dẫn, nhãn tắt, thẻ nghỉ | #A6B5C3, #526980, #FFFFFF |
| Ô theo dõi bật, tắt | #D2EDE7, #DBE5ED |

1. Đánh giá tín hiệu theo thứ tự thực thi. Tiếp điểm thường mở cho qua nếu bit là 1, thường đóng cho qua nếu bit là 0. Đầu ra mỗi tiếp điểm bằng điều kiện tại chỗ VÀ đường vào. Với mạch song song, tính từng đường từ cùng điểm cấp, ghép bằng HOẶC tại điểm nối. Mã mẫu chỉ vẽ chuỗi nối tiếp, điều kiện gộp dùng bit trung gian. Nếu vẽ nhánh song song mới phải bổ sung hình học và kiểm thử riêng.
2. Dây đang dẫn màu #01F601 dày 12 px, dây tắt 4,5 px. Vạch tiếp điểm dẫn 10,5 px, tắt 4,5 px. Gạch chéo thường đóng dẫn 7,5 px, tắt 4,5 px. Tô từ trái sang phải và dừng ngay tại điểm chặn. Nhãn đang dẫn chữ #122E46 trên nền xanh lá mạ.
3. Đầu ra thật sự bật thì thẻ xanh nhạt, viền trái xanh, Q ON, chấm đặc giữa cuộn dây. Đầu ra tắt dùng Q OFF. Cuộn dây bật nét 10,5 px, tắt 4,5 px. Một phần đường dẫn xanh vẫn có thể đi cùng Q OFF.
4. Với timer và counter, Q là đầu ra của khối, độc lập với trạng thái tức thời ở chân vào. Hiện ET/PT hoặc CV/PV theo bài. CTU đếm cạnh lên, CTUD cộng và trừ theo xung hợp lệ. TON cần tín hiệu liên tục, TOF giữ sau khi tín hiệu mất. F_TRIG chỉ phát xung ở cạnh xuống. Không biến một bit đúng thành toàn nhánh sáng.
5. Chọn đúng 4 tín hiệu giúp giải thích biến cố. Giữ tên và địa chỉ nhất quán giữa vật thể, bảng và Ladder. Dùng chữ, giá trị và hình dạng cùng màu để xem được cả khi khó phân biệt màu.

### 3b. Ladder ĐẦY ĐỦ và CUỘN theo đoạn (anh chốt 17/12/2026 – THẮNG quy định "ba thẻ Ladder" ở mục 2)
1. Viết Ladder ĐÚNG và ĐỦ như chương trình chạy được trên máy thật, không cắt cho vừa 3 network. Có đủ: Start/Stop, tự giữ, dừng khẩn/rơ le nhiệt (nếu bài có động cơ), khoá chéo, timer/counter, reset. Ví dụ khởi động sao–tam giác phải có: nút Start/Stop + rơ le nhiệt + tự giữ KM, T1 sao→tam giác, T2 khoảng nghỉ, khoá chéo KY/KΔ.
2. Số network tuỳ bài (thường 4–10). Vùng Ladder vẫn là khung 606 px hiện 3 network cùng lúc, nhưng là CỬA SỔ CUỘN trên một cột network dài.
3. Cửa sổ tự CUỘN (trượt dọc mượt 0,4 s, ease-in-out) đến network đang thay đổi trạng thái tại thời điểm đó; network vừa đổi được viền vàng #FFBF43 trong 1 s. Nhiều network đổi cùng lúc → cuộn đến network có đầu ra quan trọng nhất của cảnh.
4. Mỗi network có số thứ tự + chú thích ngắn VI/EN; thanh PLC/LADDER hiện vị trí "03/07" và thanh cuộn mỏng bên phải.
5. Bảng 4 tín hiệu phía dưới và hình máy vẫn khớp từng khung với Ladder. Cuộn không được nhảy giật: tối thiểu 1,2 s giữa hai lần cuộn.
6. Kiểm tra: đọc lại toàn bộ Ladder như một chương trình (không chỉ các network đang hiện) và chạy thử logic bằng bảng thời gian trước khi xuất.

## 4. Mô phỏng kỹ thuật và thư viện thiết bị

Phong cách isometric 3D, góc nhìn nghiêng từ trên xuống khoảng 30–45° khi phù hợp. Đây là đồ họa chiếu song song từ các tọa độ 3 chiều bằng Python. Góc chiếu được chỉnh theo từng cảnh. Không cần Blender để tái dựng năm bài. Bồn dùng mặt cắt nhìn thẳng để thấy mực nước. Máy chiếm phần lớn vùng mô phỏng. Chừa chỗ cho các trạng thái biên, xe ngoài cổng, cửa mở hết và thùng qua mắt.

- Hàm P chiếu điểm theo x màn hình = ox + sx·x − sy·y và y màn hình = oy − dx·x − dy·y − z. Vẽ từ xa đến gần. Dùng ba sắc độ mặt khối, cạnh sáng, bóng tiếp xúc, kính, kim loại, bánh xe, ray và chân đỡ. Thêm chi tiết khi nó giúp đọc trạng thái.
- Một trạng thái tại thời điểm t cấp dữ liệu cho hình máy, Ladder, bảng và âm thanh. Đặt biến cố theo khoảng nửa mở [bắt đầu, kết thúc). Không chạy đồng hồ riêng cho từng lớp. Nếu rút gọn sơ đồ, mô tả rõ giả định.
- Băng chạy thì dấu trên băng, con lăn, thùng và tiếng máy cùng chạy. Khi thùng chắn tia, đèn đổi, bộ đếm chỉ tăng ở cạnh hợp lệ và hiện +1 nếu phù hợp. Đủ lô thì hành vi tùy bài. 004 ngắt băng, 005 chỉ bật đèn.
- Bơm hoạt động phải có chuyển động cánh bơm, dấu dòng chảy và mực nước. Cửa hiển thị trạng thái cảm biến và phần trăm mở. Bãi xe phải có chỗ đánh số, vạch, xe chờ và barie phân biệt làn.

| Nhóm | Thành phần đã có hoặc cần bổ sung khi làm bài mới |
|---|---|
| Hình học dùng chung | studio.py có P, L, plane, cube, shadow, pin, badge, cable, carton, base, setview. |
| Băng tải, cảm biến, sản phẩm | makebelt, belt, beltdyn, data_belt, thùng đánh số, tia quang, motor, khung chân. Bổ sung chai, kiện, cảm biến tiệm cận khi cần. |
| Cơ điện và chất lỏng | models.py có tube, motor, makepump, pumps, psim, pdata. Mở rộng hộp giảm tốc, quạt, van, piston, xi lanh và khí nén. |
| Công trình, người và xe | makedoor, door, human, doorsim, doordata, car, barrier, makepark, parking, parkstate, parkdata. Có thể mở rộng cửa cuốn, thang máy, xe nâng, xe tải. |
| Điều khiển | Có đèn và bảng trạng thái. Thêm nút nhấn, bàn tay, công tắc, còi khi bài yêu cầu. Không tự chèn vào năm bản đối chiếu. |

## 5. Kịch bản và mốc kiểm tra

Khung gợi ý cho bài mới: 0–3 s đặt một câu hỏi, 3–12 s cho thấy hoạt động thường, 12–20 s tạo biến cố hoặc chạm ngưỡng, 20–24 s cho thấy kết quả. Không ép thời gian đặt hoặc thay kịch bản gốc để vừa khuôn. Mỗi cảnh dùng một câu Việt và một câu Anh cùng nghĩa. Không thêm quảng cáo, nhạc, câu kêu gọi hay đoạn kết vào bản tái dựng.

| Bài | Các mốc tính từ giây 0 | Phần giản lược |
|---|---|---|
| 001 | 0 có 3/5 xe. 3,40 và 8,40 nhận xe, đủ 5. 16,40 một xe ra. 21,40 xe chờ vào, đầy lại. | Một xung hợp lệ cho mỗi xe. Ladder hiển thị quyền vào, không bao quát chu trình barie. |
| 002 | 2 mức 20%, chạy P1. 7 mức 80%, chọn P2. 11 chạy P2. 16 chọn lại P1. 20 chạy P1. 21,30 P1 lỗi, P2 tiếp quản. | CALL tự giữ giữa 20–80%. P2 giả định sẵn sàng. Đổi lượt không bảo đảm bằng giờ chạy. |
| 003 | 1 PIR bật. 3 mở hết. 4,30 chắn tia. 5,45 cả hai hết. 8,45 bắt đầu đóng, 10,45 đóng hết. 11 mở lại. 13,20 chắn tia. 17,65 hết yêu cầu. 20,65 đóng, 22,65 đóng hết. | REQ = PIR hoặc chắn tia. TOF 3 s, không thay thế hệ thống bảo vệ cửa thật. |
| 004 | 1 chạy. Các cạnh đếm ở 5,25 / 7,85 / 10,50 / 13,10 / 15,75. Đủ 5 dừng và nháy 2 Hz. 17 reset. 18,35 tia thông. 19,60 và 22,25 đếm lô mới. | Bỏ qua quán tính. RUN còn bật khi reset. Không đếm lại hộp cũ đang che tia. |
| 005 | 2,00–2,10 nhiễu 100 ms bị loại. 5,25 chắn thật. 5,45 TON đủ 200 ms. 15,95 đếm 5. 18,55 đếm 6. 23,80 đếm 8. | Ngưỡng minh họa. Nếu sản phẩm che tia quá ngắn sẽ bị loại. Không có lệnh dừng ở hộp 5. |

## 6. Âm thanh

**Không nhạc nền, không lời thoại mặc định.** Nghe tiếng máy phải nhận ra lúc chạy, dừng và báo lỗi. Dùng mẫu thu có quyền sử dụng khi phù hợp. Năm bài này dùng âm thanh tổng hợp từ hàm sound trong studio.py. Để tái dựng đúng, dùng các WAV gốc đã đóng gói, không tự thay bằng tiếng khác.

| Thiết bị | Âm và thời điểm |
|---|---|
| Nút, contactor, relay | Click nhấn và nhả, tiếng đóng cơ khí khi hút, tiếng tạch nhẹ lúc nhả. Không phát liên tục khi bit giữ. |
| Động cơ, băng tải | Khởi động, tiếng quay ổn định, con lăn và giảm tốc phù hợp chuyển động. Ngắt khi dừng. |
| Cảm biến và bộ đếm | Bíp ngắn tùy bài tại cạnh xác nhận. Không bíp ở mọi vòng quét hoặc mọi lần đổi bit. |
| Bơm, đường nước | Tiếng động cơ, nước chảy hoặc va nhẹ đúng nhánh đang cấp. |
| Van, xi lanh | Click cuộn van, khí xả, chuyển động piston, chạm cuối hành trình. |
| Cửa, barie, xe | Motor và ray trượt, nâng hạ, tiếng xe gần hoặc xa theo chuyển động. |
| Sự cố và hoàn tất | Còi ngắt quãng dễ nhận biết, tiếng ting ngắn khi đạt mốc. Không chồng nhiều cảnh báo một lúc. |

Giữ một lớp máy chính, thêm tiếng thao tác ở cạnh thay đổi. Hạ tiếng nền cơ khí khi còi cần nổi bật. Giữ khoảng lặng tự nhiên. Kiểm tra loa điện thoại và nghe lại khi gộp mono. Tránh vỡ tiếng và cắt đuôi âm.

- Nguồn 1.wav–5.wav là PCM mono 24 kHz. Giữ nguyên sự kiện, dùng aformat chuyển sang stereo 48 kHz, không tạo hiệu ứng không gian giả. WAV cũ không có thêm chi tiết tần cao khi đổi tần số.
- Đo loudnorm hai lượt. Đích −15 LUFS, LRA 9, TP ban đầu −1,7 dBTP. Dùng measured_I, measured_TP, measured_LRA, measured_thresh và offset của lượt đo. Sau lọc, resample 48000, apad và atrim tới 24 giây. Riêng 004 có alimiter ngưỡng 0,70, attack 5 ms, release 60 ms, tắt bù gain tự động, bù độ trễ.
- Mã hóa AAC stereo 48 kHz với `-b:a 192k`. Đây là tốc độ mục tiêu. AAC có thể dùng ít bit hơn ở khoảng lặng. Không thêm nhiễu để nâng số báo cáo. Đo lại file AAC đã giải mã. Chấp nhận loudness tích hợp **−16 đến −14 LUFS** và **True Peak ≤ −1 dBTP**. Đọc input_i và input_tp của lần đo MP4, không lấy output_i hoặc output_tp.

## 7. Quy trình sáu bước

1. Chọn một ứng dụng có thật. Viết câu hỏi mà người xem có thể trả lời sau 24 giây và kết quả cần quan sát.
2. Lập bảng I/O, bit nhớ, điều kiện ban đầu, trình tự quét, điều kiện chạy, dừng, lỗi, reset, timer và counter. Ghi các giả định. Viết trước kết quả mong đợi tại từng mốc.
3. Dựng ảnh hoàn chỉnh ở trạng thái thường và trạng thái dễ che khuất nhất. Đặt máy và cảm biến trước, sau đó đặt bảng trạng thái và Ladder.
4. Duyệt ảnh ở kích thước điện thoại. Kiểm tra phối cảnh, độ nổi vật thể, chữ, vùng che bởi giao diện mạng xã hội và khả năng phân biệt tín hiệu. Sửa trước khi dựng hàng loạt.
5. Lập trình một dòng thời gian cho chuyển động, tín hiệu, chú thích và âm thanh. Kiểm tra trước, tại và sau cạnh thay đổi. Xuất video từ mã nguồn và đo âm thanh sau mã hóa.
6. Duyệt thành phẩm theo mục 9. Giữ bản nguồn và báo cáo. Chỉ chép bản đạt vào thư mục sẵn sàng đăng, không ghi đè bản gốc. Ghi một dòng kết quả cho quản lý.

## 8. Cách dựng thực tế và lệnh chạy lại

### Thư mục và vai trò từng tệp

- Bộ dựng Full HD độc lập: `D:\QUANG_AUTOMATION\07_MAU_CHUNG\QA-Lime-FHD`. Giữ toàn bộ tệp trong cùng thư mục. Chạy bằng Windows PowerShell, Python 3.12.10, Pillow 12.2.0, NumPy 2.4.6, OpenCV 4.13.0, FFmpeg và ffprobe 8.1. Có phông segoeui.ttf, segoeuib.ttf, consolab.ttf tại C:\Windows\Fonts.
- Thư mục lịch sử: `C:\Users\ADMIN\Documents\Codex\2026-12-15\em-i-anh-mu-n-x\work\reel`. Bản tham chiếu: `C:\Users\ADMIN\Documents\Codex\2026-12-15\em-i-anh-mu-n-x\outputs\QA-Lime`. Thư mục này chứa QA-1.mp4 đến QA-5.mp4 theo thứ tự cũ.
- `studio.py` định nghĩa hình học, camera, chữ, bảng, đồ họa băng tải, bộ tạo trạng thái, âm thanh và giao diện ban đầu. `models.py` bổ sung ba cảnh bơm, xe, cửa và đăng ký trong other. Mỗi cảnh tách bốn hàm dựng nền, vẽ chuyển động, tính dữ liệu giao diện và sinh trạng thái.
- Quy trình cũ tạo ảnh và tiếng bằng studio.run, sau đó lime.py thay vùng Ladder. `render.py` là **đầu vào duy nhất để xuất Full HD**. Nó đọc mã studio, áp dụng hệ số vẽ trước khi nạp models, lấy phần định dạng của lime.py trước hàm do, hiệu chỉnh cung cuộn dây và dựng thẳng toàn bộ 480 khung. Không chạy riêng lime.py, studio.run hoặc đoạn ghép 720×404 của bản cũ.
- Bộ dựng dùng các phép thay chuỗi trong mã. Giữ nguyên tên, khoảng trắng và phiên bản của ba tệp nền khi tái dựng. Sao chép sang thư mục công việc trước khi phát triển phiên bản khác. Sau thay đổi kiểm tra nhãn Q ON, viền thẻ, màu xanh lá mạ và vị trí cuộn dây để phát hiện phép thay thế không còn khớp.
- Logo `Quang-Automation-Logo.png` là bản trong suốt 2016 × 251. Dùng PNG gốc, không lấy logo từ ảnh chụp. WAV cùng tên số nguồn. FFmpeg đọc khung RGB24 từ stdin và WAV, không cần tệp MP4 nguồn. `verify.py` đo và kiểm thử sau xuất. Các JSON là kết quả kiểm tra và SHA-256, không phải dữ liệu dựng.

### Lệnh tái dựng

Dùng một thư mục đích mới cho từng lượt. Lệnh bên dưới tạo thư mục có dấu thời gian trong 03_DANG_LAM. Không chạy Python với tùy chọn -O vì bộ kiểm tra dùng assert.

```powershell
$src = 'D:\QUANG_AUTOMATION\07_MAU_CHUNG\QA-Lime-FHD'
$dst = Join-Path 'D:\QUANG_AUTOMATION\03_DANG_LAM' ('Lime-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
$ref = 'C:\Users\ADMIN\Documents\Codex\2026-12-15\em-i-anh-mu-n-x\outputs\QA-Lime'
python -c "import PIL,cv2,numpy,sys; print(sys.version,PIL.__version__,cv2.__version__,numpy.__version__)"
ffmpeg -version
ffprobe -version
python "$src\render.py" "$dst" 3
if ($LASTEXITCODE -ne 0) { throw 'Kiểm tra video 003 trước khi tiếp tục' }
python "$src\render.py" "$dst" 1 2 4 5
if ($LASTEXITCODE -ne 0) { throw 'Kiểm tra lỗi dựng' }
if (Test-Path -LiteralPath "$ref\QA-1.mp4") {
    python "$src\verify.py" "$dst" "$ref"
} else {
    python "$src\verify.py" "$dst"
}
if ($LASTEXITCODE -ne 0) { throw 'Chưa đạt kiểm tra' }
```

Có thể thay hai lệnh render bằng một lệnh `python "$src\render.py" "$dst"` để dựng theo thứ tự 3, 1, 2, 4, 5. Chỉ dựng một bài thì thêm một số ở cuối. verify.py kiểm tra đủ năm bài. Nếu tệp đích đã tồn tại, chọn thư mục mới. Không chép đè bài đã đăng. Khi môi trường khác phiên bản, so sánh cả hình, tiếng và mốc sự kiện thay vì đòi hỏi trùng từng byte của encoder.

### Xác minh độc lập

```powershell
$f = Join-Path $dst '003-cua-truot-tu-dong.mp4'
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,nb_frames,duration,sample_rate,channels,bit_rate:format=duration -of json "$f"
ffmpeg -hide_banner -nostats -i "$f" -vn -af "loudnorm=I=-15:TP=-1.7:LRA=9:print_format=json" -f null -
ffmpeg -n -v error -ss 4.30 -i "$f" -frames:v 1 "$dst\003-tia-chan.png"
Get-FileHash -Algorithm SHA256 -LiteralPath "$f"
```

## 9. Danh sách duyệt trước đăng

- [ ] Một câu hỏi, một kết quả, đúng tên bài, đúng thứ tự. Máy và chi tiết cơ khí có chiều sâu tương đương năm video chuẩn. Người mới tắt âm vẫn hiểu nguyên nhân và kết quả.
- [ ] Logo, tiêu đề song ngữ, 3 nhánh, 4 ô tín hiệu, hai dòng chú thích và tiến trình đều nằm trong khung. Đọc được nhãn nhỏ trên điện thoại. Không còn chữ thử nghiệm hoặc sai ngôn ngữ.
- [ ] Tín hiệu và chuyển động khớp từng mốc. Không đồng thời mở và đóng, không đồng thời chạy hai bơm trong bài luân phiên. Kiểm tra cả lúc bit bằng 1 nhưng đường logic bị chặn. Kiểm tra reset, cạnh lên, cạnh xuống, ET, PT, CV, PV khi áp dụng.
- [ ] So sánh khung k−1, k, k+1 quanh các mốc quan trọng. verify.py so khung xám 360 × 640 khi có thư mục tham chiếu, ngưỡng sai số tuyệt đối trung bình dưới 9/255. Kiểm tra tự động này không thay thế duyệt hình bằng mắt.
- [ ] Nghe loa điện thoại, kiểm tra tiếng máy dừng, thông báo và cảnh báo. Không nhạc, không thuyết minh, không rè hoặc trễ tiếng. Đo LUFS và dBTP trên MP4 cuối.
- [ ] ffprobe xác nhận H.264 1080 × 1920, 20/1, 480 khung, AAC 48 kHz, hình và tiếng 24,000 s. So hash sau khi chép. Giữ MP4 trong 04_SAN_SANG_DANG, không tự đăng.
- [ ] Không mô tả mô phỏng rút gọn là chương trình đã chạy thử trên máy thật. Kiểm thử PLC vật lý và hệ thống bảo vệ thực tế là công việc riêng.

### Kết quả lô Full HD ngày 15/12/2026

| Bài | Khung đối chiếu | LUFS tích hợp | Đỉnh dBTP | AAC trung bình kbps |
|---|---:|---:|---:|---:|
| 001 | 14 | −15,06 | −2,36 | 149,9 |
| 002 | 20 | −15,04 | −1,66 | 119,2 |
| 003 | 35 | −15,35 | −1,35 | 81,3 |
| 004 | 17 | −15,11 | −2,89 | 179,4 |
| 005 | 19 | −15,00 | −1,69 | 185,6 |

Cả năm tệp đạt thông số hình, thời lượng, tần số lấy mẫu và giới hạn âm lượng. Mức đặt AAC là 192 kbps, không phải tốc độ không đổi. Đã đối chiếu 105 khung, sai số trung bình lớn nhất 2,58/255. Chưa thử loa hoặc màn hình điện thoại vật lý.

