# Phan tich log levels

## Xac dinh cap do log

1. Ap dung ma thanh cong
   - Cap do dung: `INFO`
   - Ly do: Day la luong nghiep vu thanh cong, can ghi nhan de theo doi he thong.

2. Nguoi dung nhap sai ma hoac ma da het han
   - Cap do dung: `WARN`
   - Ly do: Day la loi nghiep vu do du lieu dau vao cua nguoi dung, khong phai loi he thong can sua gap.

3. Loi logic nghiem trong hoac loi database
   - Cap do dung: `ERROR`
   - Ly do: Day la loi he thong co the anh huong den chuc nang, can duoc phat hien va xu ly som.

## Ket luan

- Thanh cong: dung `logger.info()`.
- Ma sai hoac het han: dung `logger.warn()`.
- Loi logic/database: dung `logger.error()`.
