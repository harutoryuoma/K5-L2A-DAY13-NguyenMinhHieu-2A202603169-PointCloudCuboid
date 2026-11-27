# Báo cáo Day 13 — Nguyễn Minh Hiếu, 2A202603169

## 1. Kết luận trước
Kết luận trước
- MSSV: 2A202603169; task D13-2A202603169 (CVAT Task 16).
- 10 frame: s01f05, s01f25, s02f16, s02f42, s03f24, s03f54, s04f05, s04f40, s05f23, s05f40.
- Môi trường: Windows 11, CVAT Local ver 2.83.0
Sau lần sync V5, bảng A có 63 cuboid, gồm 61 Car và 2 Bus theo annotation V5; s02f42 và s03f24 có ít nhất (3 cuboid/frame). Hai cảnh này có phương tiện xa hoặc bị khuất, nhưng số hộp ít cũng có thể do bỏ sót nhãn. Phiếu tự kiểm cờ 3/63 cuboid. Phần đáng tin hơn là các xe gần có nhiều điểm; phần còn yếu là đáy hộp ở vùng khuất, hướng yaw và đối tượng chưa gán đủ.
- Đổi góc nhìn: dùng Top để xem từ trên xuống; xoay và dời trong view 3D để xem cụm điểm.
- Vẽ cuboid bằng Shape, nháy đúp chọn vật; chỉnh tâm, kích thước và góc qua Top/Side/Front.
- Bật Cuboid orientation để xem hướng đầu xe, dùng preview/camera để đối chiếu hình ảnh.

## 2. Đọc frame (Bước 2)
Hai frame chọn đọc kỹ: s01f05 và s05f40. Ảnh minh chứng cần có: t1-s01f05-3d, t1-s01f05-top, t1-s05f40-3d, t1-s05f40-top.

| Frame | Phía trước; +x, +y | Mặt đường | Vật xa nhất đã gán (dist_m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f05 | Hướng phía trước tương ứng −y theo quy ước yaw của lab; cạnh ảnh và +x/+y cần xác nhận trên ảnh Top có trục | Tương đối phẳng ở vùng xe gần; đáy hộp #2 khoảng −1,775 m, không phải phép đo độc lập mặt đường | 26,15 m (#4) | Xe con, cây, dải phân cách | Xe ở các làn bên cạnh và sau | Cụm sát cây, xa |
| s05f40 | Cùng quy ước −y; cần đối chiếu trục Top | Tương đối phẳng ở vùng xe buýt; đáy #3 khoảng −1,720 m | 33,29 m (#6) | Xe con, xe buýt | Xe buýt và xe con ở làn bên | Cụm phía sau dải phân cách |

Từ ảnh camera: nhận biết kiểu thân xe con/xe buýt, màu sắc thân xe và hình dạng vạch đường. Từ LiDAR: đo tọa độ 3D theo mét, xác định độ cao tương đối với cảm biến và đếm điểm phản xạ trong từng cuboid. Camera đơn lẻ không cho trực tiếp các số đo LiDAR này.

Tám frame lướt (ghi theo ảnh preview; cạnh ảnh Top cần xác nhận bằng trục hiển thị thực tế):

| Frame | Phía trước | Điều lạ / điểm cần chú ý |
|---|---|---|
| s01f25 | −y | Nút giao, xe có nhiều hướng khác nhau |
| s02f16 | −y | Hàng rào che một phần các xe |
| s02f42 | −y | Xe xa thưa điểm; có người trên ảnh camera chưa được gán |
| s03f24 | −y | Dải phân cách che phần dưới xe |
| s03f54 | −y | Xe buýt mới, cụm điểm gần mép hộp |
| s04f05 | −y | Xe gần nhiều điểm; xe xa ít điểm |
| s04f40 | −y | Hàng rào và xe bên cạnh |
| s05f23 | −y | Nút giao, có người/xe hai bánh cần rà soát |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Kiểm Top/Side/Front + ảnh | Kích thước bảng 4.3 |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f05, #2 | Car | 272,3°, gần 270°; cần xác nhận đầu xe | Đáy −1,775 m, gần mức tham chiếu | Đã đối chiếu preview; cần xác nhận đủ 3 view trực tiếp | 4,85 × 1,99 × 1,59 m; width lớn hơn khoảng sedan |
| (b) xe buýt | s05f40, #3 | Bus | 263,2°; cần xác nhận đầu xe | Đáy −1,720 m, gần mức tham chiếu | Đã đối chiếu preview; cần xác nhận đủ 3 view trực tiếp | 12,50 × 2,69 × 3,00 m; width vượt khoảng xe buýt thường |
| (c) người đi bộ / xe hai bánh | Chưa có cuboid trong V5 | Chưa xác nhận | Chưa xác nhận | Chưa xác nhận | Cần xác định cụm điểm và vẽ trên CVAT | Chưa có số đo |

Trường hợp cần review: s02f42 có người trên ảnh camera nhưng chưa xác định được cụm điểm 3D (LOW_VISIBILITY/UNCERTAIN_SCOPE); s05f23 có người/xe hai bánh ở nút giao cần xác minh class và tọa độ (UNCERTAIN_CLASS).

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / nguồn | Nguyên nhân (giả thuyết) | Dấu hiệu trên point cloud | Hệ quả khi gán |
|---|---|---|---|---|
| Bóng che | s03f24, Task 16 | Dải phân cách che tia LiDAR | Có điểm ở phần thân trên, thiếu điểm mặt đường ngay dưới xe | Bật Occluded khi xác nhận bị che; không tự nâng đáy theo cảnh báo |
| Thưa ở xa | s04f40, Task 16 | Mật độ tia giảm theo khoảng cách | Car #2 ở 41,05 m chỉ có 73 điểm | Giữ kích thước hợp lý, tham chiếu keyframe dày điểm nếu có |
| Ít điểm bất thường | s03f54, Task 16 | Có thể do che khuất, góc tới hoặc phản xạ yếu; chưa tách được nguyên nhân | Car #2 chỉ có 119 điểm ở 20,43 m | LOW_VISIBILITY; không kết luận vật phản xạ thấp chỉ từ số điểm |
| Điểm lạ | s03f54, Task 16 | Có thể do phản xạ từ cây cối, hàng rào, công trình ven đường hoặc nhiễu LiDAR. | Xuất hiện các điểm thưa, rời rạc ở phía bên trái vùng mặt đường chính, không tạo thành hình dạng vật thể rõ ràng. Đối chiếu các góc camera chưa đủ căn cứ xác định đây là vật thể độc lập. | Không gán thành vật thể, không tạo cuboid cho các điểm rời rạc và không gom chúng vào cuboid của vật thể lân cận. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg (°) | Nhận xét so với mức −1,7 m |
|---|---:|---:|---:|---:|---:|---:|---|
| s01f05 #2 Car | −0,980 | 1,590 | −1,775 | 5,36 | 5,45 | 272,3 | Gần mức mặt đường tham chiếu |
| s03f24 #1 Car | −0,990 | 1,620 | −1,800 | 15,63 | 15,66 | 92,2 | Gần mức tham chiếu; selfcheck địa phương vẫn cảnh báo chìm |
| s03f54 #2 Car | −1,060 | 1,350 | −1,735 | 20,43 | 20,46 | 90,0 | Gần mức tham chiếu; selfcheck địa phương vẫn cảnh báo chìm |

(a) Gần nhất: s04f05 #11 Car, dist_m = 3,63 m, r ≈ 3,71 m. Xa nhất: s04f40 #2 Car, dist_m = 41,05 m, r ≈ 41,07 m. Hai hộp mới ở V5 không thay đổi hai cực trị này.

(b) Car s02f16 #5: 4,72 × 1,70 × 1,58 m, nằm trong khoảng sedan/hatchback của bảng 4.3. Chưa có kích thước Pedestrian/Cyclist thực tế để so sánh; không dùng kích thước giả.

(c) s02f16 #6 yaw 271,2°, gần hướng 270° (tâm y âm, phía trước theo quy ước lab); s02f16 #5 yaw 95,1°, gần hướng 90°. Đây là hướng hình học của nhãn, cần đối chiếu camera để xác nhận đầu xe và chiều di chuyển thực tế.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (points_in) |
|---|---:|---:|
| s02f16 #5 Car | 5,30 | 2180 |
| s02f16 #4 Car | 12,30 | 990 |
| s02f16 #3 Car | 20,09 | 280 |
| s04f40 #1 Car | 37,20 | 73 |

Ở bốn mẫu này, khoảng cách tăng khoảng 7 lần (5,30 → 37,20 m) thì số điểm còn khoảng 3,35% (73/2180). Xu hướng giảm phù hợp đường cong tham chiếu của bài giảng, dù từng xe còn phụ thuộc che khuất, góc nhìn và kích thước.

Tự kiểm: s01f05 #1 được chỉnh width từ 1,39 m lên 1,65 m ở V2 và tiếp tục chỉnh ở V4 lên 1,69 m; s01f25 #4 được nâng đáy khoảng 0,36 m ở V2. Cả hai hết cảnh báo ở log sync sau V2. V5 giữ cảnh báo s03f24 #1 (0,63 m) và s03f54 #2 (0,78 m) do mặt đường khuất; s03f54 #7 Bus có 1553 điểm sát ngoài mép, cần xác minh và chỉnh nếu thuộc xe.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Model 3D cần học vị trí, kích thước và hướng trong hệ tọa độ vật lý theo mét để dự đoán hình học trong không gian, thay vì chỉ học vùng ảnh theo pixel. Vật thưa điểm cần quy tắc riêng để tránh làm model học hộp nhỏ sai hoặc học nhầm nền là vật thể.
- Công cụ AI: ChatGPT, hỗ trợ phân tích point cloud và tạo pre-annotation Supervisely.
- Câu hỏi chính: cách gán cuboid, kiểm tra đáy, kích thước, heading và các trường hợp bị bỏ sót theo guideline.
- Cách dùng: import các bản annotation vào CVAT, chạy sync và xem cảnh báo; kết quả AI là nhãn sơ bộ, không phải ground truth đã xác nhận.
Điều còn chưa chắc: đáy hộp ở vùng bị dải phân cách che, kích thước và heading xe buýt mới, các vật nhỏ/xa chưa gán và tính nhất quán Track ID. Cần kiểm trực tiếp đủ Top/Side/Front và camera, đưa trường hợp thiếu bằng chứng cho mentor review. Chưa có thông tin về lỗi phát hiện sau hạn nộp.
