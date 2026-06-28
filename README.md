# TrọMap AI

Demo app tìm phòng trọ trên bản đồ bằng **OpenStreetMap + Leaflet**.

## Tính năng demo

- Hiển thị phòng trọ trên bản đồ.
- Marker theo giá phòng.
- Danh sách phòng bên trái.
- Lọc theo khu vực, khoảng giá, loại phòng, tiện ích.
- Click phòng để zoom tới vị trí và xem chi tiết.
- Vòng bán kính tìm kiếm 2km quanh trường.
- Popup và card chi tiết phòng.

## Chạy local

Mở trực tiếp file `index.html`, hoặc chạy server tĩnh:

```powershell
python -m http.server 8766
```

Rồi mở:

```text
http://127.0.0.1:8766
```

## Ghi chú

Đây là bản demo/MVP để trình bày ý tưởng. Bản production cần backend, database, upload ảnh, tài khoản người dùng, duyệt tin đăng, bảo mật và chống spam.
