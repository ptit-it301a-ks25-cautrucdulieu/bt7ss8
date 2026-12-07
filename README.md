# Gộp danh sách phát Zing MP3 — Bài 7

Sửa hàm `append_all` trên danh sách liên kết đơn: bỏ qua mã bài đã có,
tạo node mới cho mỗi bài được thêm và giữ nguyên danh sách nguồn.

## Chạy chương trình và kiểm thử

Yêu cầu Python 3; kiểm thử dùng `pytest`.

```sh
python3 gop_danh_sach.py
python3 -m pytest -q
```

- `gop_danh_sach.py`: lớp `Node`, `Playlist` và đoạn chạy thử gốc; chỉ sửa `append_all`.
- `test_gop_danh_sach.py`: 5 test nguyên bản của đề, không chỉnh sửa.
- `PHAN_TICH.md`: trả lời đủ 8 câu, sơ đồ liên kết, mã giả và độ phức tạp.

Bộ khởi đầu: https://github.com/cuongtm191221/it301-bai-tap-ve-nha/tree/main/session-07-danh-sach-lien-ket/bai-07
