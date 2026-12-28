# THG CAD — plugin AutoCAD 2022 – 2027

Bộ công cụ AutoCAD cho bản vẽ mỏ. © 2026 Lưu Hải Nam.

Kho này **chỉ chứa bộ cài** (mục [Releases](../../releases)). Mã nguồn không công khai.

## Tính năng

| Tab trên Ribbon | Có gì |
|---|---|
| **THG Hầm lò** | Vẽ tờ hộ chiếu ngã ba (lò bằng, lò thượng, lò ngầm: chiếu bằng, mặt cắt, bảng chỉ tiêu, khung A3); trình tự dựng vì chống; tiết diện lò. Đang phát triển: hộ chiếu khoan nổ mìn, thông gió |
| **THG Bản đồ** | Nhập điểm máy đo, điểm cos, bề mặt TIN theo kỳ, đồng mức, xem 3D và xuất 3D sang Blender; ký hiệu bản đồ, lưới và khung toạ độ; hệ toạ độ, mốc, giao hội, bình sai; trắc địa lò, cắm mốc, quan trắc |
| **THG Khối lượng** | Hệ tuyến và mặt cắt nhiều bề mặt, kế hoạch trên mặt cắt; khối lượng theo mặt cắt song song hoặc giữa hai bề mặt, bảng Excel; nghiệm thu; thiết kế tầng, taluy, đường mỏ, đường hào; chuyển bản vẽ 2D sang 3D; nổ mìn |
| **THG Địa chất** | Lỗ khoan, hào, giếng thăm dò; mặt cắt địa chất, tô nham thạch; vỉa, trữ lượng, bình đồ đẳng trị; địa chất đường lò |
| **THG Tiện ích** | In PDF hàng loạt đúng khung, ghép PDF có mục lục, in máy in giấy; chuẩn hóa layer, đổi chữ sang Unicode, tìm và thay chữ |

Trong AutoCAD: tab **THG CAD** trên Ribbon → **Hướng dẫn** — hướng dẫn từng bước, có nút "▶ Làm ngay" chạy thử trên bản vẽ.

## Cài đặt
1. Vào [Releases](../../releases/latest), tải `THG-Setup-x.y.z.exe`.
2. **Lưu bản vẽ và đóng AutoCAD** (chỉ khi cài bằng tay; cập nhật từ trong AutoCAD thì không cần).
3. Bấm đúp bộ cài, đọc và đồng ý Điều khoản sử dụng. Bộ cài cài **một lần cho mọi tài khoản và mọi bản AutoCAD 2022 – 2027** trên máy
   (`C:\Program Files\Autodesk\ApplicationPlugins` — AutoCAD tin cậy sẵn, không hỏi "Load / Do Not Load").
   - Windows hiện hộp **User Account Control** ("Do you want to allow this app to make changes to your device?") ghi
     **Unknown publisher** (Nhà phát hành không xác định) — bình thường, vì bộ cài chưa có chứng chỉ ký số thương mại. Bấm **Yes / Có**.
   - Hộp đó đòi mật khẩu: tài khoản không có quyền quản trị — nhờ người quản trị máy nhập (chỉ cần lúc cài / cập nhật).
   - Windows hiện "Windows protected your PC" (SmartScreen, tệp tải từ mạng): bấm **More info → Run anyway**.
4. Mở AutoCAD → tab **THG CAD** → **Hướng dẫn** → đọc bài **"Bắt đầu: làm quen THG CAD"**.

## Dùng thử và kích hoạt
- Cài xong được **dùng thử 60 ngày** (lần đầu mở AutoCAD có mạng Internet), đủ mọi tính năng.
- Sau đó nhập **mã kích hoạt** dạng `THG-XXXX-XXXX-XXXX` (xin tác giả Lưu Hải Nam hoặc nơi cung cấp THG CAD): tab **THG CAD → Kích hoạt**.
- Đã kích hoạt thì dùng được không cần mạng tối đa 30 ngày; có mạng plugin tự gia hạn.
- Đổi máy: cửa sổ Kích hoạt → **Hủy kích hoạt máy này**, rồi kích hoạt máy mới bằng cùng mã.

## Cập nhật
- Có bản mới thì lúc mở AutoCAD plugin **tự nhắc**: cửa sổ "Có bản mới" và biểu tượng THG ở thanh trạng thái góc dưới phải.
  Có thể chọn **Nhắc lại sau** hoặc **Bỏ qua bản này**.
- Bấm **Cập nhật ngay** → **Yes** ở hộp quyền quản trị của Windows. Bản mới được cài ngay khi AutoCAD đang mở, cài xong chọn:
  - **Mở lại AutoCAD ngay**: THG lưu bản vẽ, đóng rồi tự mở lại AutoCAD cùng các bản vẽ đang làm.
  - **Để sau**: cứ làm tiếp, lần mở AutoCAD sau là bản mới.
- Bấm nhầm No hoặc cài lỗi: bản đang dùng vẫn chạy bình thường, bấm **Thử lại** là cài tiếp.
- **Đang dùng 3.0.1 trở về trước:** lần cập nhật đầu tiên AutoCAD vẫn tự đóng. Đợi hộp "Mở lại AutoCAD ngay?" rồi bấm **Yes**.
- Kiểm tra bất cứ lúc nào: tab **THG CAD → Kiểm tra cập nhật**. Plugin không tự tải, không tự cài.
- Xem thay đổi của từng bản: tab **THG CAD → Có gì mới** (lệnh `THG_COGIMOI`).
- Máy không có Internet: tải bộ cài mới ở máy khác, cài đè như lần đầu (không cần gỡ). Cấu hình riêng không bị mất.

## Gỡ cài đặt
Windows **Settings → Apps → "THG CAD"**.

## Báo lỗi
Tab **THG CAD → Thông tin**: lấy đường dẫn file nhật ký lỗi `thg.log`, gửi kèm ảnh chụp màn hình và mô tả cho tác giả Lưu Hải Nam hoặc nơi cung cấp THG CAD.

## Kiểm tra file tải về (tùy chọn)
Mỗi bản phát hành kèm file `.sha256`. Kiểm tra trong PowerShell:
```
Get-FileHash .\THG-Setup-x.y.z.exe -Algorithm SHA256
```

## Bản quyền
© 2026 **Lưu Hải Nam**. Bảo lưu mọi quyền.
THG CAD là phần mềm độc quyền: chỉ cài và dùng theo mã kích hoạt được cấp; không sao chép, dịch ngược hay phân phối lại khi chưa được
tác giả cho phép. Điều khoản đầy đủ: `LICENSE.txt` trong thư mục cài; thư viện mã nguồn mở đi kèm: `THIRD-PARTY-NOTICES.txt`.
