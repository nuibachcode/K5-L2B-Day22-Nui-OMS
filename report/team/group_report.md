# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm Nui, L2 ca B, dùng gói `class-b` gồm 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg`. Manifest đánh dấu 8 ảnh cần Pose 17 (`wb01`, `wb03`, `wb04`, `wb05`, `wb08`, `wb09`, `wb13`, `wb20`). Bốn ảnh calibration được dùng để đối chiếu quy ước gán trên máy.

Seat map `zoe_rear_v1` áp dụng cho camera băng ghế sau Renault Zoe. `S3` là trái ảnh, `S4` ở giữa và `S5` là phải ảnh. Xác định ghế của người theo vị trí hông. Camera không quan sát được `S1` và `S2`. Ảnh render SVIRO / DFKI dùng giấy phép CC BY-NC-SA 4.0. [Seat map](../../config/seat_maps/zoe_rear.json) · [Giấy phép và nguồn](../../data/licenses/SVIRO.md) · [Manifest bài làm](../../qc/pack_manifest.jsonl)

## Before/after và ca khó

- **Before** XML OMS có đủ 20 ảnh và 39 box. XML Pose có đủ 8 ảnh trong manifest và 9 skeleton. Checker ghi nhận 1 ERROR (`S1` trên `d22_wb11.jpg`) và 8 REVIEW, gồm 5 box đã bật `can_review` và 3 box trẻ cần rà cờ. Đã đối chiếu tên và kích thước ảnh của cả hai XML theo manifest.
- **After** XML OMS có đủ 20 ảnh và 39 box. XML Pose có đủ 8 ảnh và 9 skeleton. Checker ghi nhận 0 ERROR và 8 REVIEW `R_PENDING` trên các box trẻ ở `wb04`, `wb05`, `wb08`, `wb13`, `wb15`, `wb17`, `wb18` và `wb20` đã bật `can_review`. Đã đổi ghế `S1` thành `S3` ở `wb11`, bật `can_review` cho box trẻ ở `wb15`, `wb17` và `wb18`, và bật `occluded` cho box trẻ ở `wb05` vì thanh ghế che một phần mặt.
- **Đối chiếu lượt gán thứ hai** Coach miễn lượt gán độc lập cho bài cá nhân. Bạch Sỹ Núi đã đối chiếu bản đầu với ảnh gốc, ghi các ca cần rà vào review log và sửa nhãn trong bản `after`.
- **Pose chưa đủ scope** Trên `d22_wb01.jpg` ở `S3`, ảnh quá tối để người gán quan sát đủ rõ người. Chưa xác nhận được 6 điểm visible hoặc một mốc đầu có căn cứ, nên ảnh không có skeleton. Cả hai bản OMS đều giữ box `person` cho ca này.

## QC và quyết định bàn giao

[Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)

Đề xuất **Release** sau khi hoàn thành đủ 8 mục QC, kiểm lại các ca ghi trong review log và chạy checker bản after với 0 ERROR. Kết quả đối chiếu gold và quyết định chấm do Coach thực hiện.

## Phân công và lệnh chạy lại

Coach đã cho phép làm cá nhân. Bạch Sỹ Núi phụ trách OMS, Pose 17 và QC. [Phân công](../../TEAM.md)

Nguồn quy ước và mã kiểm là starter Day 22 OMS. Codex hỗ trợ cài gói, chạy checker và chuẩn bị hướng dẫn cùng mẫu báo cáo. Codex cũng tạo nhãn nháp từ ảnh gốc trong CVAT, gồm 17 box trên `wb01`–`wb10`, thêm box `person` trên `wb13` và `wb20`, cùng 9 skeleton trên 7 ảnh Pose. Người làm bài đối chiếu nhãn nháp với ảnh trước khi chốt lượt gán đầu. [Guideline](../../docs/GUIDELINE.md) · [Đề bài](../../STUDENT_LAB.md)

Dùng Python trong `.venv` để chạy các lệnh sau từ gốc repo.

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Lệnh `verify-submission` của starter yêu cầu 4 hoặc 5 MSSV. Bài này khai một MSSV theo cách làm cá nhân đã được Coach cho phép. Bốn XML, manifest, phiếu QC và review log đã được kiểm riêng.
