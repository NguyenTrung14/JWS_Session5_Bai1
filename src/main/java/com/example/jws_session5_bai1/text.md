# Thiet ke REST API

## 1. REST dung danh tu so nhieu cho URL, khong dung dong tu: dung hay sai?

Sai neu noi day la yeu cau bat buoc cua REST, nhung day la quy uoc/thuc hanh tot khi thiet ke REST API. Vi du dung: `GET /students`, `DELETE /students/1`; vi du sai: `GET /getStudents`, `POST /createStudent`.

## 2. Vi du API quan ly sinh vien

Vi du dung:

- `GET /students`: Lay danh sach sinh vien.
- `POST /students`: Tao moi mot sinh vien.

Vi du sai:

- `GET /getAllStudents`: URL dung dong tu `get`.
- `POST /createStudent`: URL dung dong tu `create`.

## 3. Cac phuong thuc HTTP

| Method | Muc dich chinh | Co body khong? (thuong) |
| --- | --- | --- |
| GET | Lay/tra cuu du lieu tu server. | Khong |
| POST | Tao moi tai nguyen hoac gui du lieu de server xu ly. | Co |
| PUT | Cap nhat/thay the toan bo tai nguyen. | Co |
| PATCH | Cap nhat mot phan tai nguyen. | Co |
| DELETE | Xoa tai nguyen. | Thuong khong |

## 4. Phan biet PUT va PATCH

San pham ban dau:

```json
{ "id": 1, "name": "But bi", "price": 5000 }
```

Neu dung `PUT /products/1` voi body:

```json
{ "name": "But muc" }
```

Theo dung y nghia PUT la thay the toan bo, san pham co the thanh `{ "id": 1, "name": "But muc" }`, con `price` bi mat hoac bi dat ve gia tri mac dinh/null tuy API. Mot so API chat che co the tra ve `400 Bad Request` vi body PUT thieu truong bat buoc.

Neu dung `PATCH /products/1` voi cung body do, san pham se thanh:

```json
{ "id": 1, "name": "But muc", "price": 5000 }
```

Khac biet: `PUT` dung de thay the toan bo tai nguyen, con `PATCH` chi sua cac truong duoc gui len va giu nguyen cac truong khac.

## 5. Ma trang thai HTTP

| Ma | Y nghia | Tinh huong vi du |
| --- | --- | --- |
| 200 | OK: Yeu cau thanh cong va co du lieu tra ve. | `GET /students/1` tra ve thong tin sinh vien. |
| 201 | Created: Tao moi tai nguyen thanh cong. | `POST /students` tao thanh cong mot sinh vien moi. |
| 204 | No Content: Yeu cau thanh cong nhung khong co body tra ve. | `DELETE /students/1` xoa thanh cong sinh vien. |
| 400 | Bad Request: Du lieu gui len sai hoac thieu. | Tao sinh vien nhung thieu `name` hoac email sai dinh dang. |
| 404 | Not Found: Khong tim thay tai nguyen. | `GET /students/999` nhung sinh vien khong ton tai. |
| 500 | Internal Server Error: Loi phia server. | Server bi loi khi truy van database. |
