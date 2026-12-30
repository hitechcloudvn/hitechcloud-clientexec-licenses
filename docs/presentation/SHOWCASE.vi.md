<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Bản quyền phần mềm cho ClientExec"></p>

# Showcase: HiTechCloud Bản quyền phần mềm cho ClientExec

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Server plugin ClientExec bán Bản quyền phần mềm của HiTechCloud trên cửa hàng của bạn.

Tải về: [PowerPoint](hitechcloud-clientexec-licenses-vi.pptx) · [PDF](hitechcloud-clientexec-licenses-vi.pdf)

## Bán bản quyền control panel, HĐH kèm máy chủ

| Trước đây | Với dự án này |
| --- | --- |
| Mua từng key bản quyền rồi chép vào email gửi khách | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Lưu mã dịch vụ trước; PayUpstreamInvoice trả tiền sau |
| Thử tích hợp mới phải trả tiền cho dịch vụ thật | Một công tắc chuyển mọi lời gọi sang sandbox OTE |

## Plugin ClientExec làm được gì

<img src="images/features-vi.png" alt="Tạo từ ClientExec; Những gì bán được; Gia hạn bằng thao tác; Trả hoá đơn còn mở; Tạm ngưng minh bạch; Nâng cấp và xoá">

## Từ hoá đơn đã trả đến bản quyền dùng được

<img src="images/flow-vi.png" alt="Create → Đặt đơn, lưu mã → Trả bằng số dư → Các kỳ gia hạn">

## Plugin gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| PluginHitechcloudlicenses.php | Lớp plugin của nhóm Bản quyền phần mềm |
| Cấu hình server | Token API mã hoá, bật tắt OTE sandbox, trả bằng số dư, kiểm tra kết nối |
| Cấu hình gói | Mã sản phẩm HiTechCloud, chu kỳ, JSON tuỳ chọn cấu hình, chế độ tạm ngưng |
| hitechcloud-clientexec-core | BaseServerPlugin chứa toàn bộ xử lý, đóng gói trong vendor/ |

## Cài lên ClientExec

1. Giải nén zip phát hành vào plugins/server/
2. Thêm server dùng plugin này, điền token, bật OTE sandbox
3. Điền mã sản phẩm HiTechCloud và chu kỳ ở từng sản phẩm

```bash
cd /path/to/clientexec
unzip hitechcloud-clientexec-licenses-vX.Y.Z.zip \
  -d plugins/server/

# Settings > Products > Servers > add server
#   plugin: HiTechCloud Software Licenses
#   API token: hbuat_...
#   OTE sandbox: yes
```

## Cần kiểm tra trước khi bán

- **Chưa chạy trên ClientExec thật.** Chưa có giấy phép. Lời gọi API đã chạy trên OTE; phần nối ClientExec mới kiểm bằng stub. Hãy thử staging trước
- **Gia hạn không tự động.** ClientExec không có hook gia hạn cho server plugin: chạy RenewUpstream hoặc tự động hoá thao tác này
- **Không nhập sản phẩm tự động.** Tạo sản phẩm bằng tay vì ClientExec không có API cho việc này. Cần ClientExec 6.x và PHP 8.1+
- **API không có tạm ngưng.** Dịch vụ HiTechCloud vẫn chạy và vẫn tính tiền cho bạn, kể cả khi ClientExec báo đã tạm ngưng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-clientexec-licenses-vi.pdf)
