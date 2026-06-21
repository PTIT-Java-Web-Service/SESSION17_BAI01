# SS17-BT01: Tạo JWT cơ bản - Hệ thống Đặt vé rạp phim

## Phần 1 - Phân tích logic

JWT không hợp lệ vì **sử dụng key khác nhau để ký và xác minh**.

- Ký JWT bằng `key` (tạo từ `Keys.secretKeyFor(SignatureAlgorithm.HS256)`)
- Xác minh JWT bằng `differentKey` (cũng tạo từ `Keys.secretKeyFor(SignatureAlgorithm.HS256)` nhưng là instance khác)

`Keys.secretKeyFor(HS256)` mỗi lần gọi tạo ra một khóa ngẫu nhiên mới → `differentKey` hoàn toàn khác `key` ban đầu.

JWT dùng HMAC-SHA256 để ký: chữ ký = HMAC_SHA256(header.payload, secret). Khi xác minh, parser tính lại chữ ký với `differentKey`, kết quả không khớp → `SignatureException` → `Invalid JWT`.

**Cách sửa**: dùng cùng `key` để ký và xác minh. Bỏ biến `differentKey`, thay bằng `key`.

## Phần 2 - Mã nguồn sửa

```java
// Dòng lỗi:
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

// Sửa thành: dùng lại key đã ký
// Bỏ dòng tạo differentKey, thay .setSigningKey(differentKey) bằng .setSigningKey(key)
```
