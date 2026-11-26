# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:**Mai Ngọc Đức Hải 
- **Lớp:**CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatGPT

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
([
  {
    "loai_ve": "VECH",
    "ngay_choi": "2026-12-20",
    "nguoi_lon": 2,
    "tre_em": 1,
    "loai_tu": "nho",
    "ghi_chu": null
  },
  {
    "loai_ve": "VECN",
    "ngay_choi": "2027-01-03",
    "nguoi_lon": 3,
    "tre_em": 0,
    "loai_tu": null,
    "ghi_chu": "Một người đang bó bột tay"
  },
  {
    "loai_ve": "VEVIP",
    "ngay_choi": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "loai_tu": "lon",
    "ghi_chu": "Một bạn đi xe lăn"
  }
])
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e547-6524-83ec-8816-e49e2b1e3948

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
(B1: 250.000 × 8 = 2.000.000

B2: (250.000 × 60%) × 4 = 600.000

B3: 2 × 0 = 0

B4: 2.000.000 + 600.000 = 2.600.000

B5: 2.600.000 × 10% = 260.000

B6: 2.600.000 - 260.000 = 2.340.000

B7: 40.000 × 6 = 240.000

B8: 2.340.000 + 240.000 = 2.580.000 đồng)
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e597-0164-83ec-95ca-e385deca7d6a

### b) Kiểm tra kết quả AI

(ĐÚNG. ✅ Kết quả tính toán là 2.580.000 đồng.

Các bước tính đúng theo quy tắc đề bài:
- 8 người lớn: 2.000.000đ.
- 4 trẻ em: 600.000đ.
- 2 bé dưới 1m: miễn phí.
- Giảm 10%: 260.000đ.
- 6 áo phao: 240.000đ.
Tổng thanh toán: 2.580.000 đồng.)

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
(Dán câu trả lời của AI vào đây (bấm nút Copy dưới câu trả lời) – xoá dòng này)
```

**Link trò chuyện:**Bạn là nhân viên chăm sóc khách hàng của Công viên nước Sóng Xanh.

Hãy tiếp nhận kết quả phân loại khiếu nại từ Trạm 1 và kết quả tính mức đền bù từ Trạm 2.

Nhiệm vụ:
1. Kiểm tra thông tin khiếu nại.
2. Thông báo mức đền bù cho khách hàng.
3. Nếu cần duyệt, chuyển khiếu nại cho quản lý.
4. Trả lời khách hàng lịch sự, chuyên nghiệp và dễ hiểu.
5. Không tự ý thay đổi mức đền bù đã được tính toán.
**Linh trò chuyện:**https://chatgpt.com/share/6b07e695-d570-83ec-b349-b0c3d671e269

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**Dạ em chào chị ạ!

Vé vào cổng VECH buổi chiều có giá **180.000 đồng/vé người lớn** ạ.

Trong trường hợp công viên phải đóng cửa do mưa lớn, nếu chị đã vào tham quan **dưới 2 giờ**, bên em sẽ tặng chị **01 vé cùng loại**, có thời hạn sử dụng trong vòng **30 ngày**. Chính sách này không áp dụng hoàn tiền mặt ạ.

Chị vui lòng cho em xin **ngày dự kiến đến chơi và số lượng vé cần đặt** để em hỗ trợ chị đặt vé nhé!

Em cảm ơn chị ạ!

```text
(Dán câu trả lời của AI vào đây (bấm nút Copy dưới câu trả lời) – xoá dòng này)
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e79a-6b4c-83ec-9f22-c8b9228578c6

