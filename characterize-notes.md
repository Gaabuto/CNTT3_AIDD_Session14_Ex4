# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Nguyễn Trần Bảo Khánh
- Lớp: CNTT3



## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, tổng làm tròn đến nghìn đồng | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ | Khớp |
| Giặt ủi 25.000đ/kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:4}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 100000 Giặt ủi 4 kg x 25.000đ = 100.000đ | Khớp |
| Ủi 12.000đ/kg | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:2.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 30000 Ủi 2,5 kg x 12.000đ = 30.000đ | Khớp |
| Giặt khô 60.000đ/món | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 120000 Giặt khô 2 món x 60.000đ = 120.000đ | Khớp |
| Giặt sấy tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 45000 Giặt sấy 3 kg x 15.000đ = 45.000đ | Khớp |
| Giặt ủi tối thiểu 3 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 75000 Giặt ủi 3 kg x 25.000đ = 75.000đ | Khớp |
| Ủi tối thiểu 2 kg | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 24000 Ủi 2 kg x 12.000đ = 24.000đ | Khớp |
| Cân làm tròn lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ | Khớp |
| Gấp trong ngày cộng 50% | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:4,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 90000 Giặt sấy 4 kg x 15.000đ, gấp +50% = 90.000đ | Khớp |
| Ủi gấp cộng 30% (62.400 làm tròn còn 62.000) | `node -e "const p=require('./src/pricing'); const d={service:'iron',kg:4,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 62000 Ủi 4 kg x 12.000đ, gấp +30% = 62.000đ | Khớp |
| Thành viên giảm 10%, đơn 6 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:6,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 81000 Giặt sấy 6 kg x 15.000đ, thành viên -10% = 81.000đ | Khớp |
| Thành viên giảm 10% cho đơn từ 5 kg, thử đúng 5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 75000 Giặt sấy 5 kg x 15.000đ = 75.000đ | Chỗ lạ: đúng 5 kg không được giảm, mã dùng `> 5` |
| Thành viên giặt khô giảm 10% từ 5 món, thử đúng 5 món | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 300000 Giặt khô 5 món x 60.000đ = 300.000đ | Chỗ lạ: đúng 5 món không được giảm, mã dùng `> 5` |
| Dịch vụ không có trong bảng giá (README không nói tới) | `node -e "const p=require('./src/pricing'); const d={service:'shoes',kg:3}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | -1 Dịch vụ không rõ: shoes | Chỗ lạ: trả giá -1, không báo lỗi |
| Giặt khô thiếu số món (README không nói tới) | `node -e "const p=require('./src/pricing'); const d={service:'dry_clean'}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | 0 Giặt khô 0 món x 60.000đ = 0đ | Chỗ lạ: tính 0 đồng, không báo lỗi |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 11 test, xanh hết trên mã cũ (`npm test`: 20/20 xanh)
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: (1) thành viên đúng 5 kg, đúng 5 món không được giảm: test "thành viên đúng 5 kg, đúng 5 món không được giảm (chỗ lạ...)"; (2) dịch vụ không có trong bảng giá trả -1: test "dịch vụ không có trong bảng giá trả -1, không báo lỗi (chỗ lạ...)"; (3) giặt khô thiếu số món tính 0 đồng: test "giặt khô thiếu số món tính 0 đồng, không báo lỗi (chỗ lạ...)"
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): bắt được 3/3, không bản nào xanh. `broken_1_member_from_5.js` đỏ 1 test, `broken_2_round_up.js` đỏ 4 test, `broken_3_iron_rush_50.js` đỏ 3 test
