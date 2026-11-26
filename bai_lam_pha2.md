# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:** Nguyễn Minh Tùng
- **Lớp:** CNTT3
- **Link repository Pha2:** https://github.com/nguyenminhtung51/HN-KS26-CNTT3_PromptAI_H02.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
json
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "Một người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "Một người dị ứng thuốc tê"
  }
]
```

**Link trò chuyện:** https://share.gemini.google/iIcoA5hKx0EN

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
**Bước 1: Tiền người lớn**

* Dịch vụ sử dụng: Khám và cạo vôi răng (`CAOVOI`) với đơn giá $350.000\text{ đồng/người lớn}$.
* Số lượng người lớn: $6\text{ người}$.
* Thành tiền: $6 \times 350.000 = 2.100.000\text{ đồng}$.

**Bước 2: Tiền trẻ em**

* Trẻ em từ $6$ đến $12$ tuổi ($7\text{ tuổi}$ và $11\text{ tuổi}$ — $2\text{ bé}$): Tính $80\%$ giá người lớn ($350.000 \times 80\% = 280.000\text{ đồng/bé}$).

$$\text{Thành tiền} = 2 \times 280.000 = 560.000\text{ đồng}$$


* Trẻ em dưới $6$ tuổi ($4\text{ tuổi}$ — $1\text{ bé}$): Được khám miễn phí ($0\text{ đồng}$).
* Tổng tiền trẻ em: $560.000 + 0 = 560.000\text{ đồng}$.

**Bước 3: Tiền dịch vụ**

* Tiền dịch vụ = Tiền người lớn + Tiền trẻ em
* Thành tiền: $2.100.000 + 560.000 = 2.660.000\text{ đồng}$.

**Bước 4: Giảm giá nhóm**

* Nhóm có $6\text{ người lớn}$ (thỏa điều kiện từ $5\text{ người lớn}$ trở lên), nên được giảm $10\%$ trên tiền dịch vụ.
* Số tiền được giảm: $2.660.000 \times 10\% = 266.000\text{ đồng}$.
* Tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000\text{ đồng}$.

**Bước 5: Phí X-quang**

* Số lượng phim chụp: $3\text{ người} \times 1\text{ phim} = 3\text{ phim}$ (không áp dụng giảm giá).
* Thành tiền: $3 \times 150.000 = 450.000\text{ đồng}$.

**Bước 6: Tổng tiền**

* Tổng tiền = Tiền dịch vụ sau giảm + Phí chụp X-quang
* Thành tiền: $2.394.000 + 450.000 = 2.844.000\text{ đồng}$.

[RESULT: 2.844.000 đồng]
```

**Link trò chuyện:** https://share.gemini.google/7jL9tL9U4yzM

### b) Kiểm tra kết quả AI

AI đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
json
{
  "loai_su_co": "tre_hen",
  "so_khach": 3,
  "so_lan_hen_bi_tre": 2,
  "tom_tat": "Gia đình 3 người phải chờ hơn 1 tiếng trong 2 lần hẹn cạo vôi răng."
}

```

**Link trò chuyện:** https://share.gemini.google/txRbX14exTP7

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| **Đúng thông tin (50%)** | 2.5 / 5.0 | **Trích nguyên văn:** *"Trám răng bên em 450k/răng thôi, đẹp như răng thật luôn. Bong sau 8 tháng thì em làm lại free cho anh nha."*<br>

<br>**Lý do sai:** Dữ liệu đầu vào không cung cấp thông tin chuẩn về giá và chính sách bảo hành để đối chiếu nên không thể xác nhận tính chính xác. Tuy nhiên, việc cam kết "đẹp như răng thật luôn" và "free" (miễn phí) vô điều kiện khi bong sau 8 tháng là thiếu căn cứ quy chuẩn y khoa và dễ gây hiểu lầm về điều kiện bảo hành. | *"Chi phí trám răng thẩm mỹ tại phòng khám hiện là [Giá chuẩn] VNĐ/răng. Dịch vụ được bảo hành [Thời gian chuẩn] theo đúng quy định của phòng khám (áp dụng cho các trường hợp bong tróc tự nhiên)."* |
| **Đầy đủ (30%)** | 1.5 / 3.0 | **Trích nguyên văn:** *"Cần gì cứ inbox em ạ!"*<br>

<br>**Lý do sai:** Đã trả lời được 2 ý về giá và bảo hành, nhưng thiếu bước kêu gọi hành động (CTA) mời khách cung cấp ngày hẹn và khung giờ để đặt lịch; câu kết thúc quá bị động. | *"Anh vui lòng cho em xin thông tin về ngày và khung giờ thuận tiện để em hỗ trợ đặt lịch thăm khám với bác sĩ cho mình nhé ạ."* |
| **Giọng điệu (20%)** | 1.0 / 2.0 | **Trích nguyên văn:** *"450k/răng thôi"*, *"free cho anh nha"*, *"inbox em ạ"*<br>

<br>**Lý do sai:** Sử dụng nhiều từ viết tắt, từ lóng và tiếng Anh chêm vào không cần thiết ("450k", "free", "inbox", "nha") gây cảm giác suồng sã, thiếu tính chuyên nghiệp trong môi trường tư vấn y tế/nha khoa. | *"450.000 VNĐ/răng"*, *"miễn phí cho anh ạ"*, *"nhắn tin trực tiếp cho phòng khám ạ"* |
| **Tổng điểm** | **5.0 / 10** |  |  |
```

**Link trò chuyện:** https://share.gemini.google/45rjhnS57J1h
