# Tam Quốc Idle

Game idle Tam Quốc chạy hoàn toàn trong 1 file HTML duy nhất (`index.html`) — mở file bằng trình duyệt là chơi, không cần cài đặt hay máy chủ.

- 128 tướng thu phục theo may rủi qua 30 map × 10 ải (300 ải)
- Đội hình 3 ô HẬU / TRUNG / TIỀN, đánh tự động, kéo thả đổi tướng giữa trận
- Cây kỹ năng riêng cho từng tướng + Cây Thiên Mệnh (cây tổng)
- Trang bị, vật trấn phái, tình cảm – hôn nhân – sinh con, mô phỏng offline
- Nhạc nền theo map + âm thanh chiêu theo họ skill
- Dữ liệu lưu tự động trong trình duyệt (localStorage), chơi tiếp trên cùng máy/trình duyệt

Bản hiện tại: v44 — BẢN ỔN ĐỊNH: chốt hai thứ đã giúp máy thật đạt 61 FPS ở vòng đo (canvas WebGL premultipliedAlpha + tiếng hiệu ứng chuyển sang WebAudio giải mã một lần thay cho <audio> MP3 phát lặp), sửa đồng hồ FPS hiển thị đúng thời gian thật, gỡ toàn bộ panel đo; giữ các tối ưu trước đó (dọn bộ nhớ texture mỗi ải, sân phone 168px, texture tướng nửa cỡ ở chế độ nhẹ, bảng 🎖️ ĐỔI TƯỚNG).
