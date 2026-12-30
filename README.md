# THG CAD — plugin AutoCAD 2022 – 2027

Bộ công cụ AutoCAD cho bản vẽ mỏ. © 2026 Lưu Hải Nam.

Kho này **chỉ chứa bộ cài** (mục [Releases](../../releases)). Mã nguồn không công khai.

## Tính năng

Thẻ THG trên Ribbon chia theo công việc, các khung nút đánh số theo thứ tự làm. Mọi nút đều có lệnh gõ được từ dòng lệnh (`THG_HELP` liệt kê đủ).

| Tab trên Ribbon | Dùng để |
|---|---|
| **THG Hầm lò** | Lập bộ hộ chiếu lò: ngã ba, trình tự dựng vì, khoan nổ mìn, khoan thăm dò |
| **THG Bản đồ** | Điểm đo, bề mặt, đồng mức, phối cảnh 3D, ký hiệu, khung lưới; trắc địa |
| **THG Khối lượng** | Mặt cắt, khối lượng, nghiệm thu; thiết kế tầng, đường mỏ, nổ mìn lộ thiên |
| **THG Địa chất** | Lỗ khoan, mặt cắt địa chất, vỉa, trữ lượng, địa chất đường lò |
| **THG Tiện ích** | In PDF hàng loạt, layer, chữ, bảng Excel |
| **THG CAD** | Hướng dẫn, học thực hành, kích hoạt, cập nhật, góp ý |

### THG Hầm lò
**Hộ Chiếu Thi Công**
- **Ngã ba**: chọn hai đường tim lò, ra tờ A3 có chiếu bằng, các mặt cắt và bảng chỉ tiêu. Lò bằng, lò thượng, lò ngầm tới 38°.
- **Trình tự dựng vì**: tới 6 tờ, từ vì bắt mép tới khi có dầm tiến gương; số tờ, số mặt cắt nối tiếp tờ ngã ba.
- **Khoan nổ mìn**: tick các hộ chiếu theo loại gương, tiết diện, bước chống. Mỗi tờ có sơ đồ lỗ khoan, bảng lý lịch, sơ đồ thuốc và kíp, biện pháp an toàn, biểu đồ chu kỳ, bảng chỉ tiêu. Tự thiết kế được hộ chiếu riêng, xuất Excel.
- **Khoan thăm dò**: tờ hộ chiếu khoan thăm dò tiến trước gương cho lò đào trong than, có chiếu bằng, trắc dọc, mặt cắt và bảng lý lịch lỗ khoan.
- **Gắn tên lò**: sửa ô TÊN LÒ phía trên khung, tiêu đề và ghi chú trên cả bộ tờ đổi theo.
- **Tiện ích và Tùy chọn**: danh mục tiết diện lò dùng chung, tạo chuẩn, khung A3, mặt cắt thép khung chống.

Nút mờ trên thẻ này là tính năng sắp có: sơ đồ vị trí, thuyết minh, đánh khuôn, thông gió - thoát nước.

### THG Bản đồ
**Bản đồ**
- **Điểm đo**: nhập tệp máy đo, lấy cao độ theo chữ có sẵn, lọc điểm, đổi cao độ, nối điểm theo danh sách tên, xuất điểm ra tệp.
- **Bề mặt**: bề mặt TIN theo kỳ, ranh giới, lỗ, lật cạnh; kiểm tra số liệu, tra cao độ, xem 3D.
- **Đồng mức**: vẽ đồng mức, đồng mức để in, ghi nhãn; gán cao độ, nối, làm trơn đồng mức có sẵn; tô theo cao độ hoặc cấp dốc.
- **Ký hiệu**: ký hiệu điểm, đường, vùng; vẽ theo mã, taluy; nhập MapInfo, làm sạch bản đồ.
- **Khung & lưới**: mảnh bản đồ, khung xiên, khung theo tim, lưới toạ độ.
- **Phối cảnh 3D**: xem 3D trong AutoCAD, tự nhận dạng địa hình mỏ, xuất sang Blender.

**Trắc địa**
- **Khống chế và tính toán**: hệ toạ độ và chuyển đổi, danh mục mốc, sổ đo, bình sai, thủy chuẩn, giao hội.
- **Trắc địa lò**: cho hướng, chuyền cao, đo gương, mét lò tháng, trắc dọc, trắc ngang lò, lò chợ.
- **Bố trí và quan trắc**: cắm mốc, quan trắc, đám mây điểm.

### THG Khối lượng
**Khối lượng**
- **Mặt cắt song song**: hệ tuyến và mặt cắt nhiều bề mặt, mặt cắt từ đường vẽ sẵn, kế hoạch vẽ trên mặt cắt, đưa lên bình đồ, tính khối lượng.
- **Hai bề mặt**: khối lượng theo lưới ô vuông, biểu đồ, bảng Excel.
- **Nghiệm thu**: theo Thông tư 34/2018/TT-BCT, dự kiến và đối chiếu khối lượng.

**Thiết kế mỏ**
- **Thiết kế tầng**: vẽ đường có cao độ (theo cos, theo độ dốc, dời song song 3D), dựng tầng, đường hào, giao tuyến, taluy; chuyển bản vẽ 2D sang 3D.
- **Đường mỏ**: tuyến, đường 3D, trắc dọc, trắc ngang, đào đắp, cắm cong, cung độ vận chuyển.
- **Nổ mìn lộ thiên**: lưới lỗ khoan, lượng thuốc, kíp vi sai, đường cản W, sơ đồ bãi nổ, xem 3D.

### THG Địa chất
- **Lỗ khoan và thăm dò**: lỗ khoan, hào, giếng thăm dò; vẽ lên bình đồ, xem 3D, tính khối lượng thăm dò.
- **Mặt cắt địa chất**: tô nham thạch, đứt gãy, chiếu công trình thăm dò, khối lượng vỉa.
- **Vỉa và trữ lượng**: chiều dày, độ tro, dựng vỉa, bề mặt vách và trụ, bình đồ đẳng trị, tính trữ lượng.
- **Địa chất đường lò**: thành lò, gương lò, cột địa tầng.

### THG Tiện ích
**In ấn**
- In PDF hàng loạt đúng khung, in nhiều bản vẽ, ghép PDF có mục lục, in ra máy in giấy.

**Công cụ**
- **Layer & chữ**: chuẩn hóa layer, thanh nổi layer; đổi chữ sang Unicode, tìm và thay chữ.
- **Vẽ & sửa**: xóa nét trùng, thêm đỉnh, vùng kín hàng loạt, đánh số tăng dần, thay block hàng loạt.
- **Bảng biểu**: bảng hai chiều với Excel, thống kê vật tư, bảng diện tích.

### Học cách dùng
Tab **THG CAD** có hai chỗ:
- **Hướng dẫn**: từng bước theo từng lệnh, có nút "▶ Làm ngay" chạy thử trên bản vẽ.
- **Học thực hành**: 43 bài làm trên bản vẽ mẫu, chỉ chỗ bấm, cuối bài so kết quả với đáp số.

## Yêu cầu máy
- Windows 64-bit, AutoCAD 2022 – 2027.
- Cần Internet khi bắt đầu dùng thử, kích hoạt và cập nhật.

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

## Góp ý và báo lỗi
Gửi ngay trong AutoCAD: tab **THG CAD → Góp ý**, kèm được ảnh và bản vẽ. Câu trả lời xem ở "Góp ý của tôi".

Không gửi được từ AutoCAD thì vào tab **THG CAD → Thông tin**, lấy đường dẫn file nhật ký lỗi `thg.log`, gửi kèm ảnh chụp màn hình và mô tả cho tác giả Lưu Hải Nam hoặc nơi cung cấp THG CAD.

## Kiểm tra file tải về (tùy chọn)
Mỗi bản phát hành kèm file `.sha256`. Kiểm tra trong PowerShell:
```
Get-FileHash .\THG-Setup-x.y.z.exe -Algorithm SHA256
```

## Bản quyền
© 2026 **Lưu Hải Nam**. Bảo lưu mọi quyền.
THG CAD là phần mềm độc quyền: chỉ cài và dùng theo mã kích hoạt được cấp; không sao chép, dịch ngược hay phân phối lại khi chưa được
tác giả cho phép. Điều khoản đầy đủ: `LICENSE.txt` trong thư mục cài; thư viện mã nguồn mở đi kèm: `THIRD-PARTY-NOTICES.txt`.
