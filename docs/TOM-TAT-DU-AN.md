# Home (Mèo về nhà) — Tóm tắt dự án & Quy tắc thiết kế

_Cập nhật: 17/12/2026 — Phiên bản mới nhất: **v8.89**_

## 1. Tổng quan & Quy trình phát hành
- **Tên game:** "Home" (đổi từ "Mèo về nhà" ngày 29/11; repo và URL giữ nguyên).
- **Cốt truyện:** Một chú mèo đen tuyền (không có sọc) đi lạc và tìm đường về nhà.
- **Repo:** `github.com/anhxtanh91/Meo-ve-nha` (chữ `M` viết hoa).
- **Chơi online (GitHub Pages):** https://anhxtanh91.github.io/Meo-ve-nha/ (phân biệt chữ hoa/thường).
- **Kiến trúc:** Toàn bộ game nằm trong 1 file duy nhất `index.html` + PWA `sw.js` (nhớ tăng tên cache `meo-ve-nha-vNNN` khi phát hành) + `manifest.json` + icon.
- **Quy trình phát hành (từ v8.82):** Commit và **push thẳng lên nhánh `main`** (không cần tạo nhánh phụ hay Pull Request). GitHub Pages tự động deploy từ `main`.
- **Android APK:** Có bản APK (từ v8.27), bộ build và khóa ký nằm ngoài repo (trong `game/android-build/`).
- **Ngôn ngữ:** Song ngữ Tiếng Việt + Tiếng Anh (từ v8.28), chuyển ngôn ngữ trực tiếp ngay trong màn chơi không cần tải lại (từ v8.58). Mọi chữ tiếng Việt hiển thị mới phải thêm bản dịch vào từ điển `EN`/`EN_RX`; mọi canvas chữ có cache phải xóa cache trong `window.__langLive`.

## 2. Thứ tự màn chơi & Ánh xạ ID nội bộ
Thứ tự chơi trong game (`ORDER = [1, 6, 3, 4, 2, 5]` — lưu ý `LV` ID nội bộ khác số thứ tự hiển thị):

| Thứ tự | `LV` ID | Màn chơi | Boss chính | Mini-boss / Điểm nhấn |
|---:|---:|---|---|---|
| 1 | `1` | Rừng ban ngày (Trạm xe giữa đồng) | Ong Chúa (`queen`) | Gốc cây có kỷ vật (phím `E`) |
| 2 | `6` | Bãi rác khổng lồ | Vua Chuột (`rat6`: ném lốp, đào đất, lưng có vết lở + ruồi) | Đường trượt rác, Giun Đất Khổng Lồ, Cụ Rùa Lưng Lốp Xe |
| 3 | `3` | Cánh đồng hoàng hôn | Quạ Đầu Đàn (`crow2` / bù nhìn) | Ruộng lúa, nhà kính + Hoa Ăn Thịt Đột Biến, drone phun thuốc |
| 4 | `4` | Rừng đêm cháy | Chó Hoang (`dog`, 3 giai đoạn: khói + cành rơi, đốn cây cháy, cắt dây bẫy cứu chó) | Rừng già + Nhện Rừng Khổng Lồ, cây cầu qua hồ, tường lửa đuổi |
| 5 | `2` | Hồ sen | Ếch Chúa (`frog`, giai đoạn 2: bóng khí + ụ nhớt) | Cá Koi Rác, cống xả thải & 30s cưỡi Cá Chép lướt sóng (`SF2`), bè rác nhựa nổi, người vứt rác bên bờ ao |
| 6 | `5` | Thành phố đêm (nhảy ban công) | Mèo Hoang (`stray`: tan vào bóng tối, 3 thùng rác, chỉ đôi mắt lộ đúng thùng) | Chậu hoa ban công |
| Kết | — | Cutscene mèo ngủ trên giường chủ → Thống kê → Credits | | |

- Cuối mỗi màn: mèo nhìn quanh, cuộn tròn ngủ ở chỗ ấm áp màu pastel (không bao giờ ngủ dưới đất trống), màn hình tối dần và lưu game; màn sau sáng dần, mèo ngáp rồi thức dậy.
- Sau mỗi boss có cutscene giấc mơ vẽ bằng bút sáp.

## 3. Quy tắc thiết kế cố định (KHÔNG phá vỡ)
- **Không bao giờ** dùng tấm ván gỗ nổi giữa không trung ở bất kỳ màn nào.
- **Giữ nguyên bản đồ cũ:** Tính năng mới đặt ở đoạn **MỚI** nối dài bản đồ, không sửa đè lên địa hình cũ.
- Mỗi boss và mỗi quái nhỏ phải có cơ chế riêng.
- Sau khi hạ boss/mini-boss: mèo bị khóa trong khu đấu cho tới khi boss rời hẳn khỏi màn hình.
- **Không có chữ hướng dẫn** trong game: chỉ hiện tên boss và lời nhắc phím `E`. Trận Chó Hoang tự "dạy" người chơi bằng hình ảnh.
- **Cảnh báo đỏ:** Chỉ dùng cho đàn quạ con (không dùng cho cú đập bù nhìn hay đồ rơi). Boss cây trong nhà kính có làn đỏ nhấp nháy ~1s trước khi quất dây leo.
- Hậu cảnh chuyển động nhẹ, không rối mắt. Tiền cảnh cận gần phải chi tiết, chủ yếu che mặt đất, hiếm khi che mèo; trên hố hoặc nước chỉ đặt vật thấp để thấy rõ khoảng trống.
- Vật thể 2D vẽ chính diện (không phối cảnh điểm tụ). Khi có ảnh tham khảo: bám sát từng pixel.
- Mọi thay đổi phải kiểm tra kỹ cả ảnh thu nhỏ (menu, album, chọn màn) và cả 2 ngôn ngữ Việt–Anh.

## 4. Giao diện, lưu game & hệ thống
- **Số phiên bản (`#gameVer`):** Chữ nhỏ ở góc phải dưới menu chính. Cập nhật lớn tăng số đầu, cập nhật nhỏ tăng số sau dấu chấm.
- **Logo (`#tLogo`):** Chữ "Home" kiểu tường vôi cũ xám kem có gạch hở, rêu và dây thường xuân (`tlWall`, `tlIvy`); mèo đuổi cuộn len quấn chéo quanh chữ H, ngủ trên chữ "o", nhảy qua chữ "m", vồ bướm nhỏ trên chữ "e" (vòng lặp 36,5 giây). Font pixel `VT323` và `Pixelify Sans` nhúng sẵn base64.
- **Lưu game (`localStorage`):**
  - `meo-ve-nha-save`: tiến độ màn đã hoàn thành (`completed`). Xong màn N mở màn N+1.
  - `meo-ve-nha-check`: cờ checkpoint gần nhất (`Chơi tiếp` chơi lại từ cờ này). Có cờ ngay trước khu boss ở màn 3, 5, 6.
  - `meo-ve-nha-mem`, `meo-ve-nha-audio`, `meo-ve-nha-opt` (rung màn hình & đồng hồ speedrun), `meo-ve-nha-lang`, `meo-ve-nha-run`, `meo-ve-nha-records`.
- **Menu tạm dừng:** Thứ tự gồm Tiếp tục, Chọn màn, Âm thanh, Ngôn ngữ, Album, Cheat, và "Quay về màn hình chính" ở cuối. Không có nút "Thoát game" (chỉ có ở màn hình chính).
- **Cảm ứng (`#deep`):** Dải nền phản chiếu tối bên dưới màn chơi, các nút cảm ứng nằm trên nền đó.
- **Tay cầm (Gamepad):** `gpPoll` gộp trong `frame()`, chỉ chạy khi có tay cầm kết nối.
- **Credits:** Tạm để tên `"Anhxtanh"`, có nút bỏ qua ở góc trái trên, không thống kê số quái đã hạ.

## 5. Lịch sử gần đây
- **v8.89 (17/12/2026):** Nước lũ tràn ngập cả bờ phía sau con sóng tới mép trái màn hình (span = tới x=-12, mực nước nền .42 chiều cao sóng), không còn là một khối sóng cụt.
- **v8.88 (17/12/2026):** Vẽ lại sóng lũ (`drawFloodWave`) cho thật: nước đục xanh xám có phù sa, mặt sóng gợn, mào bọt cuộn đổ xuống mặt trước, bọt tung, rác cuốn trong sóng. Sửa va chạm vật cản lúc lướt sóng (`catY+9>oy-o.hh`): trước đây khúc gỗ, thùng, rác thấp hơn 16px không bao giờ trúng; giờ vật cản nào cũng phải nhảy.
- **v8.87 (17/12/2026):** Cống xả thải Màn 5 thu nhỏ, lùi ra bờ xa cùng lớp với người vứt rác/câu cá (parallax .38, `dr2X`/`dr2Scr`, nằm giữa người vứt rác và người câu cá lúc mở). Cuối màn lướt sóng (4 giây cuối) vẽ thế giới thật dưới lớp nước lũ đang rút (`drawWorld` với `cam=S.bgX`, `SF2HIDEP` ẩn mèo thật) nên lúc cá về bờ cảnh khớp hoàn toàn; Cá Chép dừng mũi sát mép bờ (`carpStop=shEdge-60`), mèo chạy lên đầu cá rồi nhảy lên bờ.
- **v8.86 (15/12/2026):** Đổi nhịp vật cản màn lướt sóng Cá Chép (`sf2ObsList`) từ đều nhau sang tiết tấu biến hóa (cụm nhảy đôi/nhảy ba nhanh xen khoảng nghỉ dài + sóng rác `junkwave` trôi nhanh hơn khi xuất hiện).
- **v8.85 (15/12/2026):** Trau chuốt hình ảnh sự kiện `SF2` Màn 5: chuyển cống xả thải ra bờ đá hậu cảnh (`drawBack2`), vẽ chi tiết thác nước xả + bọt sôi + vòng sóng lan, làm lại sóng cuộn pixel-art có vòm sóng & bọt xoáy (`drawFloodWave`), và chuyển pha vào bờ (`recede`) sang chạy trực tiếp trong thế giới thật để nền trời/liễu, mặt đất, Cá Chép và mèo khớp liền mạch 100%.
- **v8.84 (15/12/2026):** Mở rộng Màn 5 (Hồ sen, `LV===2`) thêm đoạn mới `EXTS2` ngay sau hồ Cá Chép (giữ nguyên bản đồ cũ): sau khi cứu xong Cá Chép, cống xả thải mở ra xả sóng cuộn đuổi mèo, Cá Chép lao lên cứu cho mèo nhảy lên lưng và cùng nhau lướt sóng né 5 loại vật cản trong 30 giây (ấn nhảy: mèo bật lên không còn cá lặn xuống rồi trồi lên đón mèo đáp lại) trước khi nước rút đưa mèo vào bờ tiếp tục chơi.
- **v8.83 (15/12/2026):** Nhạc nền riêng & âm thanh môi trường nhẹ cho từng màn trong 6 màn (`LMUS`/`ambStep`) + crossfade mượt (`musFade`); thêm hit-stop khi đạp quái/đánh boss/bị thương, bụi phanh & hạt theo bề mặt (nước, tro, bụi), tư thế mèo mệt khi còn 1 tim; lazy-load sprite Ếch Chúa (`BF`/`BIGFROG`) và Vua Chuột (`RAT6`) giúp tăng tốc khởi động, rung haptic/tay cầm (`vib`), cùng 2 tùy chọn song ngữ trong Cài đặt (Rung màn hình & Đồng hồ speedrun `#spTimer`).
- **v8.82 (12/12/2026):** Sửa lỗi đồng hồ `gt`/`st` vẫn chạy khi tạm dừng, sửa lỗi dồn nốt nhạc nền khi quay lại từ tab ẩn, sửa bóng mờ boss phụ thuộc 60Hz, sửa cache `sw.js`, xóa 21 cảnh báo Canvas2D; tối ưu `shapeSprite`/`strSprite` (bounding box + `ImageData` + lật trái lười), `bigFrogP`, `paintClumps`, cache gradient/glow/âm thanh trống — giảm thời gian tải từ ~6–6.8s xuống ~2.5s và giảm RAM JS Heap từ ~23.4 MB xuống ~10.7 MB.
- **v8.81 (11/12/2026):** Boss Mèo Hoang tan vào bóng tối, trò đoán 3 thùng rác.
- **v8.77–v8.80:** Làm lại logo "Home" tường vôi rêu + dây len quấn chéo.
- **v8.69:** Cảnh báo cho boss cây và boss quạ.
- **v8.40–v8.47:** Làm lại toàn bộ trận boss Chó Hoang 3 giai đoạn.

## 6. Việc cần nhớ cho sau này
- **Kỷ vật** hiện cho phép nhặt lại khi chơi lại để tiện thử nghiệm — khi hoàn thiện game cần đổi thành chỉ nhặt được 1 lần.
- Thay tên tạm `"Anhxtanh"` trong credits khi đã chốt.
- Ý tưởng nhân đôi độ dài các màn kèm mini-boss cho các màn còn lại đang chờ ý tưởng từ tác giả.
