# Báo cáo cá nhân Day 22 OMS

**MSSV / MSHV:** 2A202603053  
**Họ tên:** Nguyễn Sơn Tùng  
**Nhóm:** 009  
**Vai trò:** Thành viên D — gán độc lập lần hai trên các ảnh OMS và Pose được chỉ định; Thành viên E — reviewer, hoàn thiện phiếu QC 4, chạy checker và chốt bàn giao (nhóm 4 người)

## Phần việc phụ trách

- **OMS:** Gán nhãn 5 ảnh `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg` và `d22_wa17.jpg`, gồm 8 nhãn `person`, 5 nhãn `child_seat` và 1 nhãn `item`.
- **Pose 17:** Gán skeleton trên 3 ảnh `d22_wa08.jpg`, `d22_wa13.jpg` và `d22_wa20.jpg`, tổng cộng 4 skeleton với thuộc tính ghế lần lượt gồm `S5`, `S3`, `S3` và `S3`.
- Thực hiện lượt gán độc lập lần hai để cung cấp dữ liệu cho bước đối chiếu/review của nhóm.

## Đóng góp và kiểm chéo

- Ghi nhãn OMS cho người, ghế trẻ em và vật thể theo thuộc tính `seat`, `age` và `belt` có trong schema của task.
- Ghi pose theo bộ 17 điểm; trong các skeleton có điểm nằm ngoài khung hình hoặc bị che khuất, sử dụng cờ `outside`/`occluded` tương ứng trong dữ liệu xuất.
- **Quy trình kiểm chéo:** Với vai trò thành viên E, tôi đối chiếu bản gán độc lập với lượt gán trước theo từng ảnh, bao gồm đối tượng và khung OMS, các thuộc tính (`seat`, `age`, `belt`, `can_review`), pose 17 điểm và cờ `outside`/`occluded`. Các trường hợp khác biệt được ghi lại, xem xét cùng thông tin tham chiếu và ghi nhận quyết định cùng lý do trước khi chốt bản cuối.
- **Ca khó đã xử lý — `d22_wa13.jpg`:** Ảnh thiếu sáng, cần phân biệt trẻ và ghế trẻ em với vật dụng riêng trên ghế bên cạnh. Đã gán riêng `person` (trẻ), `child_seat` và `item`, không gộp vật dụng vào ghế trẻ em.

## Bằng chứng

- OMS: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`.
- Pose 17: `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- **Tệp liên quan:** `exports/before/oms.xml`, `exports/before/pose.xml`, `qc/review_log.csv`, `report/team/group_report.md`, `TEAM.md`.

## Phần việc Thành viên E — Reviewer

- **Seat map:** áp dụng `config/seat_maps/zoe_rear.json` (trái ảnh `S3`, giữa `S4`, phải ảnh `S5`, không có `S1`/`S2`). Rà lại ghế của cả 41 box và 9 skeleton trong bản cuối.
- **Cài gói và kiểm môi trường:** phát hiện `data/manifests/images.jsonl` của starter đã bị ghi đè bằng manifest của gói (do giải nén ZIP vào trong fork), khiến `install-pack` từ chối. Đã khôi phục file starter từ Git rồi chạy `install-pack` để tạo `work/images.jsonl` và `qc/pack_manifest.jsonl`. `pytest` và `preflight` đều qua.
- **Ghép bản before/after:** ghép export lượt đầu của A, B, C thành `exports/before/oms.xml` (20 ảnh) và `exports/before/pose.xml` (8 ảnh). Sửa theo review rồi xuất `exports/after/` bằng `src/merge_review.py`.
- **Chạy lệnh tự kiểm:** `normalize` + `check` trên prelabel, before, after và `compare`. Kết quả ERROR giảm 2 → 0; 8 REVIEW còn lại là `R_PENDING` của box trẻ.
- **Phiếu QC 4 và review log:** điền `qc/qc_form.csv` (8 mục `yes` có bằng chứng) và `qc/review_log.csv` (26 dòng).
- **Quyết định bàn giao:** đề xuất **Release**, căn cứ ghi trong `report/team/group_report.md`.

## Đối chiếu hai lượt gán (vai trò E)

- 14/14 box của lượt D ghép được với lượt 1 (IoU 0.94–1.00), lớp và `age` khớp hoàn toàn.
- **Bất đồng chính trong kết quả tôi gán ở lượt D:** cả 14 box và skeleton `d22_wa08` (2), `d22_wa20` đều bị đảo `S3`/`S5`. Tôi đã đặt ghế theo trái/phải của người ngồi thay vì theo phía ảnh như seat map. Khi review, tôi chốt ghế theo seat map và giữ bản lượt 1. Bài học: khi vừa gán vừa review, cần đối chiếu seat map trước khi export lượt độc lập.
- Pose B và D lệch trung bình 7.5–23.8 px trên điểm visible; giữ bản B vì seat đúng.
- **Ca đã giải quyết — `d22_wa11.jpg`:** prelabel để `S1` cho người trái ảnh (`E_SEAT_LAYOUT`), lượt C giữ nguyên, lượt D ghi `S5`. Đối chiếu ảnh: hông nằm bên trái băng sau nên chốt `S3` và bỏ `occluded` vì người này chỉ bị khung ảnh cắt.
- **Ca pose ngoài scope — `d22_wa05.jpg`:** đồng ý với A là `OUT_OF_SCOPE` (không thấy mốc đầu, dưới 6 điểm visible). Giữ box OMS và ghi vào review log.

## Bằng chứng vai trò E

- `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`.
- `qc/qc_form.csv`, `qc/review_log.csv`, `qc/pack_manifest.jsonl`.
- `reports/before/issues.csv` (2 ERROR, 8 REVIEW) và `reports/after/issues.csv` (0 ERROR, 8 REVIEW).
- Mã annotation đã sửa: `865da63d190cf090-b2` (wa11), `bfbfd55b1e3ce714-p1` (wa09), các box trẻ `2e0451039b057f52-b3`, `a227a59d85cedf62-b3`, `74ee075b719f8332-b2`, `1de5b86e08166adf-b3`, `a9386ad6dd959ee4-b1`, `693a2f20979fcd5f-b3`.

