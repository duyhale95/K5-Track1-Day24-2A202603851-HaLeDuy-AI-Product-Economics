# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** SổSạch trong 3 tháng với 20 văn phòng kế toán (gồm ít nhất 6 văn phòng lớn), giá **1.990.000 đồng/tháng** (gồm 1.000 hoá đơn) cộng **2.200 đồng/hoá đơn** vượt hạn mức, vì kịch bản cơ sở có NPV 24 tháng đạt 935,5 triệu và LTV/CAC 10,1 lần nhưng kịch bản xấu hết tiền ngay tháng 7 (NPV âm 5.001,5 triệu).

- Chi phí phục vụ mỗi hoá đơn là 704 đồng (gọi AI 254 đồng, người kiểm tra 250 đồng, hạ tầng và các khoản chìm 200 đồng), nên phí vượt 2.200 đồng giữ biên lợi nhuận gộp bình quân ở mức 68,8%.
- Văn phòng nhỏ trả 24,9% lương nhân viên nhập liệu (8 triệu/tháng), còn văn phòng lớn dùng 4.000 hoá đơn trả 8,59 triệu (107,4% lương một nhân sự) — đây là điểm cần đo trực tiếp sức mua trong giai đoạn thử nghiệm trước khi rót đủ vốn mở rộng.
- Điều kiện mở rộng sau 3 tháng: doanh thu bình quân đạt từ 3,72 triệu/khách/tháng và tỷ lệ rời bỏ dưới 4%.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất:** Doanh thu bình quân giảm (sheet 5, B66). Chỉ cần giảm 20%, NPV tụt 2.900,6 triệu xuống âm 1.965,1 triệu và hết tiền vào tháng 8. Nguyên nhân trực tiếp là 64,9% doanh thu phụ thuộc vào nhóm văn phòng lớn; nếu nhóm này rời bỏ do giá 8,59 triệu vượt lương một nhân sự nhập liệu, NPV rơi xuống âm 3.827,4 triệu và hết tiền ngay tháng 7.
- **Luật xử lý:** NẾU doanh thu bình quân mỗi khách giảm dưới 3.714.000 đồng/tháng hoặc biên lợi nhuận gộp dưới 62,3% TRONG 2 tháng liên tiếp trên ít nhất 15 văn phòng THÌ dừng mở rộng bán hàng, rà soát lý do rời bỏ ở nhóm khách lớn và thiết kế lại bậc giá cho mức trên 2.000 hoá đơn KHÔNG THÌ không hạ phí vượt hạn mức xuống dưới giá sàn 2.113 đồng và không bán gói không giới hạn để giữ khách.
- **Mức cảnh báo theo dõi hằng tuần (ngưỡng nguy):** Doanh thu bình quân < 3.713.926 đồng/tháng (cách hiện tại chỉ 6,5%), biên gộp < 62,3%, CAC > 11.097.587 đồng, khách mới tháng đầu < 11 văn phòng, chi phí cố định > 245,4 triệu/tháng, tỷ lệ chia đối tác > 6,5%. Nếu hết tháng 4 dòng tiền nghiêng về kịch bản xấu, cắt giảm ngay chi phí bán hàng và hoãn tuyển thêm nhân sự.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
