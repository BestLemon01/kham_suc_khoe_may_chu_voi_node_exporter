# GIÁM SÁT TÀI NGUYÊN VPS VỚI NODE EXPORTER

## Các Volume Linux đặc biệt cần mount vào container Node Exporter:
Để Node Exporter đọc được thông số phần cứng thực của máy chủ Host thay vì thông số ảo bên trong container, phải mount 3 đường dẫn sau ở chế độ chỉ đọc (`:ro`):
1. `/proc:/host/proc:ro`: Cung cấp thông tin CPU, RAM, load average và tiến trình của nhân Linux Host.
2. `/sys:/host/sys:ro`: Cung cấp thông số phần cứng thiết bị, I/O đĩa và network interface.
3. `/:/rootfs:ro`: Cho phép đo chính xác dung lượng ổ cứng còn trống/đã dùng trên toàn bộ phân vùng gốc của VPS.
