# Báo cáo cá nhân Day 22 OMS

**MSSV / MSHV:** 2A202603053  
**Họ tên:** Nguyễn Sơn Tùng  
**Nhóm:** 009  
**Vai trò:** Thành viên D — gán độc lập lần hai trên các ảnh OMS và Pose được chỉ định

## Phần việc phụ trách

- **OMS:** Gán nhãn 5 ảnh `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg` và `d22_wa17.jpg`, gồm 8 nhãn `person`, 5 nhãn `child_seat` và 1 nhãn `item`.
- **Pose 17:** Gán skeleton trên 3 ảnh `d22_wa08.jpg`, `d22_wa13.jpg` và `d22_wa20.jpg`, tổng cộng 4 skeleton với thuộc tính ghế lần lượt gồm `S5`, `S3`, `S3` và `S3`.
- Thực hiện lượt gán độc lập lần hai để cung cấp dữ liệu cho bước đối chiếu/review của nhóm.

## Đóng góp và kiểm chéo

- Ghi nhãn OMS cho người, ghế trẻ em và vật thể theo thuộc tính `seat`, `age` và `belt` có trong schema của task.
- Ghi pose theo bộ 17 điểm; trong các skeleton có điểm nằm ngoài khung hình hoặc bị che khuất, sử dụng cờ `outside`/`occluded` tương ứng trong dữ liệu xuất.
- **Quy trình kiểm chéo:** Đối chiếu bản gán độc lập với lượt gán trước theo từng ảnh, gồm đối tượng và khung OMS, các thuộc tính (`seat`, `age`, `belt`, `can_review`), pose 17 điểm và cờ `outside`/`occluded`. Ghi ảnh cùng nội dung khác biệt để thành viên E review và quyết định cách xử lý trước khi chốt bản cuối.
- **Ca khó đã xử lý — `d22_wa13.jpg`:** Ảnh thiếu sáng, cần phân biệt trẻ và ghế trẻ em với vật dụng riêng trên ghế bên cạnh. Đã gán riêng `person` (trẻ), `child_seat` và `item`, không gộp vật dụng vào ghế trẻ em.

## Bằng chứng

- OMS: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`.
- Pose 17: `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
