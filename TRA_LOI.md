# PRE-TEST E1 — REACT NATIVE (E1-A)

- Mã sinh viên: CDCNTT18A04
- Mã lớp: CNTT18A-K18
- Ngày thực hiện: 2026-12-02
- Môi trường: Expo Snack
- Hình thức: Open-book / No-AI; 45 phút; 100 điểm
- Giáo trình tham khảo: https://hoctructuyencntt.github.io/ltdd.html#bai-0
- Cam kết không dùng AI: Đã xác nhận

## PHẦN 1 — PHÂN TÍCH YÊU CẦU (20 ĐIỂM)

### 1.1. Đầu vào và kết quả hiển thị

Ứng dụng cho phép nhập nội dung, nhấn Lưu để hiển thị nội dung đã lưu hoặc nhấn Xóa để xóa nội dung

### 1.2. Các state và vai trò

Sử dụng hai state content để lưu nội dung đang nhập và result để lưu nội dung sau khi nhấn Lưu

### 1.3. Luồng nhập / Lưu / Xóa

Khi nhập thì content được cập nhật, nhấn Lưu để kiểm tra và hiển thị nội dung sau khi loại bỏ khoảng trắng bằng trim(), nhấn Xóa để đưa cả hai state về rỗng

### 1.4. Đầu vào không hợp lệ và cách xử lý

Nếu người dùng để trống hoặc chỉ nhập dấu cách thì chương trình sẽ thông báo nhập lại và giữ nguyên nội dung đã lưu trước đó

## PHẦN 2 — LẬP TRÌNH (35 ĐIỂM)

- Mã nguồn React Native: xem `App.js` cùng repository
- Link Expo Snack (nếu có): https://snack.expo.dev/@voduyanh/ghinhonhanh

### Ghi chú triển khai

[Chưa trả lời]

## PHẦN 3 — PHÁT HIỆN VÀ SỬA LỖI (25 ĐIỂM)

### 3.1. Dòng / biểu thức lỗi

onPress={increase()}

### 3.2. Nguyên nhân và hiện tượng có thể xảy ra

Do viết increase() có dấu ngoặc nên bị lỗi

### 3.3. Cách sửa

onPress={increase}

## PHẦN 4 — KIỂM THỬ (20 ĐIỂM)

### T1 — Dữ liệu hợp lệ

**Dữ liệu/trạng thái ban đầu:**

Ô nhập nội dung đang trống, kết quả hiển thị "Chưa lưu nội dung"

**Hành động:**

Nhập "Xin chào React Native" vào ô nhập rồi nhấn nút Lưu

**Kết quả mong đợi:**

Hiển thị "Nội dung đã lưu: Xin chào React Native" trên màn hình

**Kết quả quan sát:**

Đã kiểm chứng

**Kết luận:** Đạt — đã kiểm chứng

### T2 — Chuỗi rỗng

**Dữ liệu/trạng thái ban đầu:**

Ô nhập đang trống, chưa có nội dung được lưu

**Hành động:**

Nhấn nút Lưu khi không nhập nội dung

**Kết quả mong đợi:**

Ứng dụng không lưu nội dung rỗng và vẫn hiển thị "Chưa lưu nội dung"

**Kết quả quan sát:**

Đã kiểm chứng

**Kết luận:** Đạt — đã kiểm chứng

### T3 — Chỉ có khoảng trắng

**Dữ liệu/trạng thái ban đầu:**

Ô nhập đang có một vài dấu cách, chưa có nội dung mới được lưu

**Hành động:**

Nhập vài dấu cách vào ô văn bản rồi nhấn nút Lưu

**Kết quả mong đợi:**

Ứng dụng kiểm tra bằng trim(), nhận biết nội dung rỗng và không lưu. Nếu đã có kết quả cũ thì vẫn giữ nguyên kết quả đó

**Kết quả quan sát:**

Đã kiểm chứng

**Kết luận:** Đạt — đã kiểm chứng

### T4 — Xóa

**Dữ liệu/trạng thái ban đầu:**

Ô nhập đang có nội dung "Xin chào React Native" và kết quả đã được lưu

**Hành động:**

Nhấn nút Xóa sau khi đã lưu nội dung

**Kết quả mong đợi:**

Ô nhập và kết quả đều được xóa. Màn hình trở về trạng thái "Chưa lưu nội dung"

**Kết quả quan sát:**

Đã kiểm chứng

**Kết luận:** Đạt — đã kiểm chứng

## THÔNG TIN NỘP BÀI

- GitHub repository: https://github.com/voduyanhgalaxys4-code/react-native-pretest.git
- Commit khi hết giờ: [Chưa trả lời]
- Đã đưa App.js: Có
- Đã đưa TRA_LOI.md: Có
- Đã bổ sung README.md: Có

> Lưu ý: ghi rõ "Chưa kiểm chứng" nếu chưa thực hiện ca kiểm thử thực tế.
