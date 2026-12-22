<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- ✨: YEUCAU#1142: HospitalSecondStore.exe: chọn / đổi kho lẻ cấp phát theo phân quyền tài khoản (1 kho vào thẳng, ≥ 2 kho chọn khi đăng nhập + F9).
- 🐛: Đóng gói lại với DLL đã phát hành của YEUCAU#1142 (không đổi mã nguồn EXE): OTH.Adapter 1.26.1222.1, OTH.XForms 1.26.1222.0, OTH.XForms.v.1.0 1.26.1222.5, LibraryApp 4.26.1222.0, HosMed.Core 3.26.1222.0, HosPrinter 3.26.1222.3.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1142
- 📗: Zero-DDL — 1 dòng `current.coderun.option_phanquyen_kho_duoc_nt` (mặc định tắt => hành vi cũ 100%).
- 📕: Chi tiết: [Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md))
  - ![SecondStore 1 kho / Tắt](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1142/debug-image-secondstore-printer-tat-1kho.png)

## [v.3.26.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật HosMed.Core.dll lên v3.26.1220.0 (LOI#1144).
- 🐛: Sửa cột nhaphdtt trong BCT NXT dùng giá trị thực tế theo HĐ.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1144
- 📗: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1144/202612200757-659_composed_horizontal_1797753377357.png
- 📗: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1144/202612200757-661_composed_horizontal_1797753425687.png
- 📗: https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1144/202612200854-676_capture_c_vuong_after_1797756854509.png
- 📗: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1144/202612200857-679_capture_c_binh_after_1797757021470.png
- 📕: Áp dụng mọi kho (khoaduoc=1/2) khi tinhtiennxt='1'; không đổi tham số.

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalSecondStore.exe` liên kết với `HosMed.Core.v.3.26.1217.0` (`Forms/SecondStore/FrmXuatToaBS.cs`), `OTH.Adapter.v.1.26.1217.0`, `OTH.XForms.v.1.26.1217.0`.
- 🐛: Đảm bảo khi xuất hoặc hủy xuất đơn thuốc ngoại trú tại quầy kho lẻ/tủ trực, dữ liệu `xml130` ngoại trú tự động đồng bộ lại nhất quán (và short-circuit 0 DELETE cho BN Thu phí thuần).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/203
- 📗: Không thay đổi DDL mới trong EXE này. Mô tả: [Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-tolaptrinh-203-doisoat-xml130-khong-ho-so-vang-tang-toc.md)
- 📕: Kho Lẻ (`HospitalSecondStore.exe`) -> Xuất toa bác sĩ (`FrmXuatToaBS`).

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật liên thông Dược Quốc Gia v1.1 (vượt chặn F5 WAF bằng Adaptive Split `50 -> 25 -> 5 -> 1`, nút `[Đã có tồn đầu (Bỏ qua)]`, UX Tab 3 & xem JSON Request on-demand Tab 4).
- 🐛: Khắc phục lỗi tải DM Thuốc QG trang 13/1091 (`<`), nuốt `message` tồn đầu, chặn `kiemkho` rác `tontt = 0`, tinh gọn JSON TOAST và tối ưu truy vấn PostgreSQL.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/175
- 📗: Không thay đổi DDL (0 DDL runtime); `current.uuid_state.json` giảm -92.2% dung lượng TOAST trên dòng mẫu.
- 📕: Thực hiện theo mô tả [Liên thông Dược Quốc Gia v1.1](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110242-006_debug-image-hospitaladmin-xfrmdqgv2manager-tab3-vuot-trang13-waf.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110243-007_debug-image-hospitaladmin-xfrmdqgv2manager-tab2-tondau-kiemkho.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110243-008_debug-image-hospitaladmin-xfrmdqgv2manager-tab4-log-gon-toast.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110244-009_debug-image-hospitalmedicine-xfrmdqgv2manager-tab3-ux-moi.png)

## [v.3.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612091-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Common, OTH.Entity.v.1.0, OTH.Adapter, OTH.XForms.v.1.0, HosMed.BangKe, HosMed.Core] Phát hành phân hệ Kho lẻ / Tủ trực `HospitalSecondStore.exe` hỗ trợ Liên thông CSDL về Dược Quốc Gia (QĐ `232/QĐ-TTYQG`): bổ sung menu `Tiện ích -> Liên thông CSDL về Dược` trên `FrmMainSecondStore` và `FrmRibSec` mở `XFrmDqgV2Manager` cố định theo kỳ kế toán đăng nhập (`thangkt/namkt`) và khóa cố định theo mã kho máy trạm `strMaKhoCP`; tích hợp tự động đẩy nền Non-Blocking kèm Toast Notification khi lưu chứng từ xuất toa bác sĩ / nhập xuất kho lẻ (`FrmXuatToaBS`, `FrmNKChungTu`, `FrmNKBNTra`, `FrmXuatNew`, `FrmXKXuatBL`) và cảnh báo đối soát khi mở khóa/sửa phiếu đã liên thông.
- 🐛: [OTH.Adapter, OTH.XForms.v.1.0] Cảnh báo ngay và dừng không gửi/đồng bộ khi kho hiện tại chưa được bật liên thông tại `HospitalAdmin`; đồng bộ chuẩn chữ ký `current.insert_uuid_state(text, text, integer, jsonb, text, integer)` và chuẩn hóa thông báo `XMsgBox`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/956 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/483
- 📗: Đọc cấu hình `EOptionDQGV2` từ `current.coderun`, ánh xạ `current.dmthuoc.mathuoc_duocquocgia` và quản lý trạng thái đồng bộ trên `current.uuid_state`. Thực hiện theo mô tả [LIÊN THÔNG DỮ LIỆU DƯỢC PHẨM VỚI HỆ THỐNG CƠ SỞ DỮ LIỆU VỀ DƯỢC QUỐC GIA (API V1.1 - QĐ 232/QĐ-TTYQG)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
- 📕: Người dùng tại `HospitalSecondStore.exe` vào menu *Tiện ích* -> *Liên thông CSDL về Dược* để kiểm tra, đối soát danh mục Thuốc/ĐVT và đồng bộ chứng từ theo đúng kỳ kế toán và kho lẻ cố định của máy trạm (cấu hình thực hiện tại `HospitalAdmin.exe`).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-frmmainsecondstore-menu-lienthongduoc.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab1-tongquan-thucte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab2-chungtu-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab3-danhmuc-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab4-lichsuapi-thucte.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Common, OTH.Entity.v.1.0, OTH.Adapter, OTH.XForms.v.1.0, HosMed.BangKe, HosMed.Core] Phát hành phân hệ Kho lẻ / Tủ trực `HospitalSecondStore.exe` hỗ trợ Liên thông CSDL về Dược Quốc Gia (QĐ `232/QĐ-TTYQG`): bổ sung menu `Tiện ích -> Liên thông CSDL về Dược` trên `FrmMainSecondStore` và `FrmRibSec` mở `XFrmDqgV2Manager` cố định theo kỳ kế toán đăng nhập (`thangkt/namkt`) và khóa cố định theo mã kho máy trạm `strMaKhoCP`; tích hợp tự động đẩy nền Non-Blocking kèm Toast Notification khi lưu chứng từ xuất toa bác sĩ / nhập xuất kho lẻ (`FrmXuatToaBS`, `FrmNKChungTu`, `FrmNKBNTra`, `FrmXuatNew`, `FrmXKXuatBL`) và cảnh báo đối soát khi mở khóa/sửa phiếu đã liên thông.
- 🐛: [OTH.Adapter, OTH.XForms.v.1.0] Cảnh báo ngay và dừng không gửi/đồng bộ khi kho hiện tại chưa được bật liên thông tại `HospitalAdmin`; đồng bộ chuẩn chữ ký `current.insert_uuid_state(text, text, integer, jsonb, text, integer)` và chuẩn hóa thông báo `XMsgBox`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/956 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/483
- 📗: Đọc cấu hình `EOptionDQGV2` từ `current.coderun`, ánh xạ `current.dmthuoc.mathuoc_duocquocgia` và quản lý trạng thái đồng bộ trên `current.uuid_state`. Thực hiện theo mô tả [LIÊN THÔNG DỮ LIỆU DƯỢC PHẨM VỚI HỆ THỐNG CƠ SỞ DỮ LIỆU VỀ DƯỢC QUỐC GIA (API V1.1 - QĐ 232/QĐ-TTYQG)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
- 📕: Người dùng tại `HospitalSecondStore.exe` vào menu *Tiện ích* -> *Liên thông CSDL về Dược* để kiểm tra, đối soát danh mục Thuốc/ĐVT và đồng bộ chứng từ theo đúng kỳ kế toán và kho lẻ cố định của máy trạm (cấu hình thực hiện tại `HospitalAdmin.exe`).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-frmmainsecondstore-menu-lienthongduoc.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab1-tongquan-thucte.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab2-chungtu-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab3-danhmuc-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitalsecondstore-xfrmdqgv2manager-tab4-lichsuapi-thucte.png)

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành `HospitalSecondStore.exe` tích hợp cập nhật `HosMed.Core` bổ sung menu `In mẫu tự thiết kế - Mở rộng` song song với `In mẫu tự thiết kế` trên form `Biên bản kiểm nhập` (`FrmTICHBBKiemNhap`), giúp khách hàng tự thiết kế mẫu mở rộng (như Phiếu đề nghị chuyển khoản) không ảnh hưởng mẫu cũ.
- 🐛: Đảm bảo hiển thị đồng thời đủ 2 mục menu (`In mẫu tự thiết kế` và `In mẫu tự thiết kế - Mở rộng`) trên 3 nút in của `FrmTICHBBKiemNhap` (`btnInChiTiet`, `btnInan`, `btnLap`) và binding đầy đủ `ELogin` (`hosbc`, `hosmedbc`, `timeBC`), `DataSet(ChiTiet, HoaDon, HoiDong)` cùng 71 DevExpress `Parameters`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1061
- 📗: Dùng chung module `HosMed.Core\Forms\TienIch\FrmTICHBBKiemNhap.cs` với key report cũ + `MoRong` (`OTH.XReports.HosMed.XRptBienBanKiemNhap_MauNgangMoRong`, `OTH.XReports.HosMed.XRptBienBanKiemNhap_TT22MoRong`), nạp thông tin NPP (`current.dmdonvi`), hội đồng (`current.dshoidong`), chi tiết hóa đơn chọn (`current.pshdxn`) và 71 tham số form.
- 📕: Đóng gói lại `HospitalSecondStore.exe` cùng `HosMed.Core.v.3.26.1203.1`; khi mở form `Biên bản kiểm nhập` thấy đủ 2 menu `In mẫu tự thiết kế` và `In mẫu tự thiết kế - Mở rộng` trên cả 3 nút in.
🎬 **Video kiểm thử Bridge (MP4):** [Xem/Tải video (demo-bridge-issue-1061-morong.mp4)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030855-demo-bridge-issue-1061-morong.mp4)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030855-debug-image-hosmed-frmtichbbkiemnhap-menu-inmaungang-morong.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030855-debug-image-hosmed-frmtichbbkiemnhap-menu-inbbtt22-morong.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030855-debug-image-hosmed-frmtichbbkiemnhap-menu-btnlap-morong.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030845-debug-image-hosmed-xrdesign-morong-parameters.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030844-debug-image-hosmed-preview-maungang-morong.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1061/202612030844-debug-image-hosmed-preview-tt22-morong.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa toàn bộ các câu lệnh truy vấn nạp dữ liệu thẻ kho tủ trực dược, cơ số tủ trực phòng khám sử dụng OTH.Common.ClsSqlOidHelper.CastOid(...) và đồng bộ build HospitalSecondStore.exe phòng ngừa lỗi tràn số OID > 2.14 tỷ
- 🐛: Khắc phục triệt để lỗi OverflowException / ArgumentException khi nạp thẻ kho tủ trực, cơ số tủ trực và chứng từ kho lẻ trên các cơ sở dữ liệu có OID vượt ngưỡng 2.14 tỷ
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Toàn bộ các bảng chungtukho, thekho, tonkho, tutruc truy vấn cột oid được ép kiểu CAST(oid AS bigint) AS oid
- 📕: Phân hệ Quản lý Tủ trực / Kho lẻ (HospitalSecondStore) - Quản lý xuất nhập tồn và cơ số tủ trực các khoa phòng. Chi tiết tài liệu: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS SecondStore (Kho lẻ bệnh viện) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS SecondStore.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS SecondStore.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; runtime tải binary qua AInstallModule.loadClient (tự dùng remote DB khi bật EOptionAdmin, fallback {DB}_app)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Phân hệ tải binary cùng nguồn remote với DH.ModuleClient, hết lệch phiên bản khi bật CSDL cập nhật riêng
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalSecondStore & HosMed.Core] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMainSecondStore_Load` (trước khi đăng nhập) và `ApplyChildForm` trong constructor & `OnLoad` của `FrmHome`, tự động đổi tiêu đề MDI và form con thành `DH.HIS SecondStore` (loại bỏ hoàn toàn tiền tố DHG trên tab Home), nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn menu/ExplorerBar Trợ giúp khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc tab form Home vẫn còn chữ DHG ở đầu và menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalMedicine, HospitalSecondStore & HosMed.Core] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMainMedicine` và `FrmMainSecondStore` (ngay từ khi hiển thị form home trước đăng nhập) cùng `ApplyChildForm` trong constructor của `FrmHome` & `FrmHomeRib`, tự động đổi tiêu đề phân hệ, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn menu/ExplorerBar Trợ giúp khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt17.workers.dev/i/01a06c7a-0759-7717-a026-fe665a3f6198)

## [v.3.26.0810.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Nhập chứng từ 100 khi thao tác xong thì tồn kho = 200.
![](https://lh3.googleusercontent.com/pw/AP1GczNiMfjgyXkgdbumVoNo7Ja7DD0-oBY16GektiYYbKDSO-g-PP1eSrSlI55Jr05pjXWYfGHv3xjfu9iAtCnslErlkAMqBvl0ZVa4uKXcv8mZ1Hrh-k_3pynvwwfinRGhwdwQpcfrJ2FPZDN-XIwhEqth=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNkS4sTIxTMQJ5hS770Fw6ez4VrXyZQGwtWgW5x99mEa0TOIEUL7GQkP9DjAoaxnC_8ZGPvdhHznnCj3tlp2nluuBpYgX0B54UiK1noi2HzwIir4x1_6KrqBpIhGPWaAXeiiIGss437vLJgiVbI_Sms=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMzpRjsne8_fPMxWwmw8r-AcarDNyfZrMOh2btVUDV7PFzitpq58CcCBLwe7NVLKoiTO3UMYG4PgpoTC-4WTeYu-QBVZJKHHAv424PgbhlxkrZB5mQ5hYQ52OVVpg5EHywSvUn7gIfV8iHqxTnj6f_P=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/960#issuecomment-32510

## [v.3.26.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32608060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng `[Trả lại hóa đơn]` tại form `[Nhập kho lẻ điều về]` bị double số lượng.
![](https://lh3.googleusercontent.com/pw/AP1GczPUWj36aY0W_iuxov5JPWt_EKTMwQ93d2AQf2LWv-mznfN1jFjWzmu5AO1F2C8P83itO1WzlMWcgPgxNsF22BmnbpQgMzON7xPTLm_POfMMi1jyNt0YUOQiQN5OZcyFl7zpwmBWrXd6JTePeBrTVHGz=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOlVF8ATb9TjdZyb0WIMdc6_wvMuu8ySe2xLDnv81tlfCyLDjAoAR13ap48tUr9UNKwGlzl-giKhSPr6UDqos5DIUXzFivWNjpqxZZ4uXVbso4XRaswr4tX21_BYIy4BEbK8WtlkAy5ROwNz24t4cCV=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/960#issuecomment-31846

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32607070-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Cập nhật

:one: NGUYÊN NHÂN: `Lỗi do logic code tính số lượng Xuất KCB bị sai`. Cụ thể: tại thư viện `HosMed.BangKe.dll` => File `HosMed.BangKe\CLSAdapter\BangKeAdapter.cs` => Class `TKXuatKhoAdapter()` => Hàm `SP_XuatKhamBenh()`
![](https://lh3.googleusercontent.com/pw/AP1GczM4vWsdjOdp9w7Nw2ZehBOcbT_h9NIICWD7VXy1dzfj2xkmpkosl1p1ISOZL2tWBPbqpq0faYBxcfjQGkF0L3EOUkdbJZ2pKcmeH3zhS_dCfvSLS7bH853HiAWHbldik1iO5l2lSbVSpj-yoIfTJQ7x=w1319-h745-s-no-gm?authuser=0)

:two: GIẢI PHÁP: điều chỉnh điều kiện cho xuất khám ngoại trú và cải tiến tốc độ truy vấn dữ liệu
![](https://lh3.googleusercontent.com/pw/AP1GczMui9I7oNK4SbINTkzZf_0CEqMxepaG2GAZ10lnTqCynQdWFfMmZ1Fzz31ITz7Qap2AJw_6MEoMZnP1fI6bG4GQ0H12Ytzoiu5-HDe9fPUSf0pn0UYcvm44F9JOoEkf7YIo1eQOp1FuyE9c7xkUVWh8=w1163-h551-s-no-gm?authuser=0)

![](https://lh3.googleusercontent.com/pw/AP1GczOReKGEoqTIRdVSIImwHyI0uedknSqFnCATmCmS8MfzkdwWszQCK6pMErO6abCExLeIDRYbnmB2ELMTwW5ViMMfjotIeVmmVy0iNikqG5Gn3k_uZzYv1hxZjIRCIDByCXj1e3QWeNVARX69xcEfHKE-=w948-h356-s-no-gm?authuser=0)

:three: KẾT QUẢ:
![](https://lh3.googleusercontent.com/pw/AP1GczO-uLnMygfiFHocX7oxk5HS-4ax7qKuwSFo0xEkpX1w2VnroENeXjTb7UcPMTSR0HpxDosvf8M-Fi325PiXAZN8Jm_1XwxJE3LeYL9p8Yn01NQw33zE0tgHUmFJ7hBkHiX4WCibF5xknyKdRQgWnWlT=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNJUbBNUFpd4HpTi4wbSLkfJop9PBUWycglEA3WLwwf-u8nhMfuG6KRnBlz2ZiwIso_yeZMOEQfYVkbflVQljX03vaVwqKzDCiePl6UkdIIjyZkIjpGypBNwLbqBZKqSW-ZAh0C_PhxtqEp3N1STcly=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/900#issuecomment-30231

## [v.3.26.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32606120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32606120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32606120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ báo cáo tồn kho và nhập xuất tồn đến ngày (theo giờ) tại thẻ [Tồn kho 2] và [Nhập xuất tồn 2] theo mô tả [PSTONKHO/Bao-cao-Ton-kho-va-NXT-theo-ngay.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PSTONKHO/Bao-cao-Ton-kho-va-NXT-theo-ngay.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNVEYsARXr-b7ce2DI1sNJ3uN8YiNJFL1Fd2nSXZ3F2YylGxFUMBEChzbVD407H-bW4CHDIeiv_z_TlVScaAZypzpU9eX3B-CGX4jhqw9d3-5TuDwmFgv5sEs-iSzV9lLvXGom-HlD3JubMLnfoA3up=w1665-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP-BaDaWR7qeZhbsEG8Pg9vnDRWaPAx7ZgqdaeBs2Sj6IjNRJPpRRFZ3fyVrHRYV8b-7PqNXjrh9Ku0dnOuIA7CAs2LTY9dMNxhUMiRGByu9lcmlxc4Mzga_XLezJ-48EqACmBkX-ZZAnC9Fw4ml7Qw=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMz3OaJGrVqjJkg8Qo8LQ0tkCfKkom8bFg27UyW2S3oyzxnPRtDeDjYa3S3vvOJsCwLZwshmBSYiktRw9YpLxPRxSa6cNr2qEgpv5pyOjqcKPT62OZjwImXRUNV_BGkkXNYzgKN-sE1jyvUqVjMUPOb=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP-ga-kcMgaJztWefnDvIsYmQBVU-v5QzBcDzp3RDcsaC2NYrjcEQcQp2tcCMf7KZwj3qiOTaiBEHQnZ-CaohAXnrkPIqOw1L0eOIhyCf-i7cN96OzJD4MLuh0NcF2-WJt7m7tpdRCPjyg6k0VdxhfF=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/790#issuecomment-29052

## [v.3.25.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Medicine, SecondStore Phiếu xuất kho nội bộ sai thông tin
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/664

![](https://i.vgy.me/jnlQFV.png)

## [v.3.25.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32512120-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - SecondStore lỗi in biên bản xuất hư hỏng theo tt 22/2011 (BV Thạnh Trị) - LOI - dh-issue- #662
- 🐛:  ***Cập nhật bản in Biên bản trên form Xuất hư hỏng, đồng bộ với Medicine.*** 
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/12/DESKTOP-2FLMTI6-explorer-2025-12-12-15h02p56.571.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/662

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Phiếu lĩnh thuốc nghiện không in được số tổng hợp.
![](https://lh3.googleusercontent.com/pw/AP1GczPxdeDqO2gtmdV4Bq61VhcPex76r4O9GQOn5fRwtWxlBQpSeuDPByoplnpcDTD9Y_zUIR8fezYLulQ8Qwa4ztxIdUEcOtyO1FFl7C2ttg9Pr3fIJyIeAv44CHxrpTKRIY5stzF7BOFh3FS4GOS66-3r=w1082-h722-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMT8y14qCd3VnAaVOIFAxhmZMXDjG0Gawg_9DSbGXnfTD0NKcm5yJvQBKbOcbwLCX0EeVYpdLd0N3Z2Mp0kjXQCDZeqJFamnLfFtS-w3gke5AqE7wjFYwSHkLUB1_PaIYYDRitjPHoJ1o6pL_StrxLC=w990-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/607

## [v.3.25.1019.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510190-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Mẫu nghiện, hướng thần không lấy được số tiền Tổng cộng
![](https://lh3.googleusercontent.com/pw/AP1GczPNf2XKTVsSDZ2xGfaHd5ShFdDGpBaX4na-sWkuU0RhsrbZOECl2V_qceeNftLYcEBXPPPRu2s0Wdtt3fXZK0s_lNkoA8lD1i3FcXKWICNhKsuDSghlQ4A2nDgNYB-1U4G9OTOtgENTClRVH22YHU6l=w1017-h801-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczM0FFoQC0ku5mSGSb8y9Rk7tof_kx9eKQPw_w3R9HGd-TS_h3zGJVlVCyzvNE4CIlwThYPRL_P-6sjBMCFbgrHDOQ1dcR_HuR3xXKvrruR49OOcW1tIMnqbmbfwoxLIe5OqevYgOg783hDq0wDjTP7J=w1015-h768-s-no-gm?authuser=1)

- 🐛: Mẫu C21, C31 thiếu Tổng số khoản
![](https://lh3.googleusercontent.com/pw/AP1GczN-weuh_5EE2jl4C5MgtEDnKiCuuZ3EziN-wLYrvij48qiuOTBS4yLHPcupDa5PkU2FpSZPwpWk8pjF96jaNAPp0n1riYwwfpqtnyY25LG072e_weimEF-XSqeh_CsFiJRS6B2j5YFRdPw7EeoQKR5w=w1008-h641-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPzJ7kygLGYY5zGBw9wkf4Ci_mxjFd3Tel_JWn50q-7JQeMdE7vqHSZ54rm1P44uCWSK3gMLoXfG6IEA-_c4hD1VY-KMzOO_6IRiVMqeoZa3k9w5WkpHQfsyHN2_lJQp6qCn6VAWOODzF76wmakbDkc=w1019-h652-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510160-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi các mẫu in tổng hợp phiếu lĩnh
=> Tổng hợp phiếu lĩnh chức năng In và In NB khi in phiếu nghiện - hướng thần thì mất tiêu đề cột Tên thuốc,...
![](https://lh3.googleusercontent.com/pw/AP1GczMoSE7_LF1ruPn9SkYRCG0vvmIlctXZGjJQAYMkFUOUyiYQAV16KnhCRyDt4TUR50pyxa2OnLs1G1ehusvB92hmY9ex7lTJTQVmb661XJmwQOdajmAaZdREd5O-1NyOFIFvGJxbtY-PL_bzi49sMkxJ=w988-h778-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczM3UsYMt_dIDPjR-Nc-uyf1gyb1HLHYAwHq5RxMVWuEphdEnY7d1ipkNPkSAmhbskVQCsongSP69i3KUi8J9oIExxOBzyqWtrfGT_8CnMdb1m5PoA8M-MYgTwjnjMqRzAWc6vpz6seVQZaOeBKC8xtS=w972-h719-s-no-gm?authuser=1)

=> Tổng hợp phiếu lĩnh chức năng In và In NB khi in các mẫu phiếu lĩnh thuốc , nghiện, hướng thần, truyền đạm thì không tìm thấy para ghi số chứng từ thuốc `Từ số ... đến số...`
![](https://lh3.googleusercontent.com/pw/AP1GczPyVssnSGgsJPnu2M7F4cDiSuapjrC2gK-qLc0VpxD1uO5f052Rh_tmgu4UAG81VxWGf1iQbCZ8Dec0tEDfYGAi8PCkJqyY_UxvdJC0_oAZjf9yFFg9FFyJwU4zPrUMyfYxbxHDfbEeB6M7ztpHK9fC=w972-h730-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMUkMYnRQ0PpVvTkb_hu_IRGoL-gyICmG0jKUAT6SWoc9AXX2IHdE6kF5ooKklyZTrPGa8OWEvDy-_8D-tkweR_OY1eUJJjzmXIM-vvYcL_k3r8Vd92LgzDXxt5K9uBkUGLgtzMEsDFuKECMt8Jkard=w1083-h879-s-no-gm?authuser=1)

=> Mẫu C21 và C31 thiếu tên các group hàng hóa như thuốc, VTYT,... và chưa có tổng từng group, qua trang thì có thể bị lỗi , thiếu ngày tháng năm ở phần ký tên (lấy ngày lập phiếu)
![](https://lh3.googleusercontent.com/pw/AP1GczO-Fvl82Gab_RMjmfuk-OhwYo5ghYTocQRXhKyBLaxm9FyRGpSNehy2AFodZOrcDl52FIOH83XbJrPwM_tcZcVRLTWM06PUkhXxzcsYAdPmd-ojZ_Qu1d-OyhZBVzAQdin1yEYUdVFO8r1Cqu8O6p1i=w1017-h685-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMqam9hPPrFp9WE4TtgZXKkuGUa5a-2gjqoWOuK91aGRAx0gyWM2Kd8oyNJQgjIcwVjuxxYcsXhrHWbzgLDDiBsWFVBUR_vVL4HiHU_q9aTYq75M7Y9z1ceu9fGeQNdBrweLFPD9Y7dtuobr9Z4lf57=w1030-h685-s-no-gm?authuser=1)

=> Mẫu nghiện , hướng thần, truyền đạm , phiếu lĩnh thuốc,... khác tiêu đề ký tên và cách lấy ngày ký (phần mềm cũ lấy ngày lập phiếu phần mềm mới lấy ngày hiện tại), Tên khoa, mẫu mới thiếu tổng chi phí,....
`Phản hồi: Cách làm này đối với mẫu không tự thiết được. Mẫu tự thiết kế đã có footer chữ ký sẵn, đơn vị cần thì có thể tự điều chỉnh lại.`

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.1015.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu in C21, C31 mặc định Tiêu đề cột B thiếu chữ `phẩm chất`: Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczOsxGd5C4S5anmAfV2bINNHmdWkpBsQ0DBoUepLhr5Z7IJWFH8ozKYZQDhItUUJhtzgH7NGVKmyZfQEe-ENYsbUCHi9sA8EfndH9FN8I39x4ww4GqsWjAMKw6lIzUoBARoGFXlQ61zg1jz2RaqjUdUH=w921-h879-s-no-gm?authuser=1)

- 🐛: Sửa lỗi mẫu in N-HT sẽ báo lỗi ở lần in mẫu hướng thần nếu chọn khoa mà không chọn phiếu xuất cụ thể khi in N-HT ở Xuất tủ trực và Xuất khoa phòng. Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczOR4UaEDLOWIP967d5osQRFfYcJv8EX1d-C36JZmeFZESGpmYwAibaOhkudfDUHsL-ahCHOZB3wKnk6AYQGxBPQY6Pllgp-T5rHgeSUqdRSxj8MalMeJxZ3KJ_NPlAfr_VYU54kUFbRh5qmf0giu_7a=w1654-h879-s-no-gm?authuser=1)

- 🐛: Sửa lỗi in mẫu C21, C31 trong tổng hợp phiếu lĩnh báo lỗi ở Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczNdh4WJwR7L9sQqJto7Jeol1Cn11tzgq8XivNT1hYGpIGqKgf8G0dJAnQLmWF-nCSOQZtqfYQbnlOHCwfnMlCLWTMhOgfe4z-hhgNcGOi85mDSzIZWcFDZQCcxXpuMyNFNbynRptOFMQQMxQvdt4yRS=w1649-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNA9Z8JE0Rayer-CUPBNzTNVw-kHjv1mkT-t2OBTnVw9EEbTyoUo9z5KeLukJVg6LVNFeGqJtqMmk3xspQYzOiRhDaD4QVZQpxR2KG1q7xPIQoGUF4sIuF72YX7tqilD8rGUnDKmc7gEeM1LkPNzh61=w1654-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu in C21, C31 mặc định Tiêu đề cột B thiếu chữ `phẩm chất`: Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczOsxGd5C4S5anmAfV2bINNHmdWkpBsQ0DBoUepLhr5Z7IJWFH8ozKYZQDhItUUJhtzgH7NGVKmyZfQEe-ENYsbUCHi9sA8EfndH9FN8I39x4ww4GqsWjAMKw6lIzUoBARoGFXlQ61zg1jz2RaqjUdUH=w921-h879-s-no-gm?authuser=1)

- 🐛: Sửa lỗi mẫu in N-HT sẽ báo lỗi ở lần in mẫu hướng thần nếu chọn khoa mà không chọn phiếu xuất cụ thể khi in N-HT ở Xuất tủ trực và Xuất khoa phòng. Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczOR4UaEDLOWIP967d5osQRFfYcJv8EX1d-C36JZmeFZESGpmYwAibaOhkudfDUHsL-ahCHOZB3wKnk6AYQGxBPQY6Pllgp-T5rHgeSUqdRSxj8MalMeJxZ3KJ_NPlAfr_VYU54kUFbRh5qmf0giu_7a=w1654-h879-s-no-gm?authuser=1)

- 🐛: Sửa lỗi in mẫu C21, C31 trong tổng hợp phiếu lĩnh báo lỗi ở Medicine và SecondStore
![](https://lh3.googleusercontent.com/pw/AP1GczNdh4WJwR7L9sQqJto7Jeol1Cn11tzgq8XivNT1hYGpIGqKgf8G0dJAnQLmWF-nCSOQZtqfYQbnlOHCwfnMlCLWTMhOgfe4z-hhgNcGOi85mDSzIZWcFDZQCcxXpuMyNFNbynRptOFMQQMxQvdt4yRS=w1649-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNA9Z8JE0Rayer-CUPBNzTNVw-kHjv1mkT-t2OBTnVw9EEbTyoUo9z5KeLukJVg6LVNFeGqJtqMmk3xspQYzOiRhDaD4QVZQpxR2KG1q7xPIQoGUF4sIuF72YX7tqilD8rGUnDKmc7gEeM1LkPNzh61=w1654-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.1014.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510140-NasDHSolutions.json)</sup></sup></sub>


- 🐛: Sửa lỗi Xuất điều về: In -> chưa chuyển sang mẫu tự thiết kế:
![](https://lh3.googleusercontent.com/pw/AP1GczMtOjDG64JmLqBuDQACuyRXkLNp9PWgFQxrRRoGN7uTtvV1Cay--noELMSPlZxMw-UDAuSaSo5H0jGNZmSxRcadJeykWZlxsy2VK3xJ3oKT8mYMEsJu09-o2g6M9NqU_xHKUD9pghZeon9_6FkGvYwN=w1021-h717-s-no-gm?authuser=1)
- 🐛: Sửa lỗi tất cả các mẫu in phiếu xuất mẫu C21, C31 đều chỉ in được 1 thuốc đầu tiên và STT của mẫu C21 bắt đầu bằng số 0:
![](https://lh3.googleusercontent.com/pw/AP1GczNhC2HygA9a7RHg-mrYVMARwDGlJamGLif-3_UB4GWG0L8YSBsLY1oVnq0DHAFB6Od8B1LUk1x4l6SJfZaKAHFwaqX56-2W8WTighbxiQsbi70GWmepuCLHyv-WzpAkygGm7oVLzhVO3sD0f9oRznqc=w1119-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPJo2rvs8Y08I58Iw7blr3h4vtZTPO9sKBM1bMEKwwyJKvugLNzUYD2ncXOjUJrJnc0H4zHhO7y-C33QtcsCsVECX1hf3GzOAZOYGc0U0isz2mz7mE94GUYaTRItxpeHFJNyy_tihcrEEE7nMRaeLVj=w1119-h879-s-no-gm?authuser=1)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32510090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung các mẫu tự thiết kế.
 + Xuất khoa phòng: In NB
 + Xuất điều về: In
 + Xuất hư hỏng: In BB, In N-HT
 + Xuất khác: In NT, In N-HT
 + Xuất Tủ trực: In NB
 + Tổng hợp phiếu lĩnh: In, In NB, In C21, In C31
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/263

## [v.3.25.0710.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Cập nhật sai giá xuất khi chỉnh chứng từ Xuất Khác - LOI - dh-issue- #357
- 🐛:  ***Chỉnh lỗi không lấy thành tiên theo tham số xuatkhac.thanhtien.*** ![](https://live.staticflickr.com/65535/54644900221_7a447e262c_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/357

## [v.3.25.0704.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32507040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Cập nhật sai giá xuất khi chỉnh chứng từ Xuất Khác - LOI - dh-issue- #357
- 🐛:  ***Xử lý khi chỉnh chứng từ xuất khác theo tham số: xuatkhac.thanhtien=0 lấy giavat, ngược lại lấy giá xuất.*** ![](https://live.staticflickr.com/65535/54631919154_906ff198f4_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/357

## [v.3.25.0626.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32506260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32506260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32506260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Medicine & SecondStore Cập nhật nội dung parameters pdonvinhan khi tùy chọn khoa thống kê -> phiếu xuất kho C31
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/288

## [v.3.25.0521.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Phụ Sản: Key còn hạn nhưng phiếu xuất kho tự thiết kế C21, C31 báo phiên bản không hỗ trợ
![](https://i.postimg.cc/Vk7VYrM5/Hospital-Second-Store-V53-OVfa-HU7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/311

## [v.3.25.0509.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Medicine, SecondStore tự thiết kế mẫu Phiếu xuất kho C31 (Thống kê -> Xuất kho -> Khoa phòng)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/195

- Bổ sung mẫu C21 và C31 chuyển sang tự thiết kế cho Form báo cáo Xuất khoa phòng (Lưu ý Load lại trang mặc định trước khi in)

![](https://i.imgur.com/IHIooOP.gif)

## [v.3.25.0506.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - SecondStore: Bảng in phiếu trả thuốc thiếu thông tin so với bản cũ (BV Lao Phổi Đồng Tháp)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/272

![](https://i.imgur.com/RuP95yD.png)

![](https://i.imgur.com/c8Uv3Po.gif)

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - SecondStore: Bảng in phiếu trả thuốc thiếu thông tin so với bản cũ (BV Lao Phổi Đồng Tháp)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/272

- Fix lỗi thiếu thông tin người lập
- Fix thể hiện sai tên thuốc theo tham số duoc.tenthuoc khi in tổng hợp phiếu trả thuốc
![](https://i.imgur.com/nJ2XNxV.png)

## [v.3.25.0325.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503250-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung mẫu tự thiết kế khi in mẫu xuất thuốc `Nghiện/Hướng thần/Tiền chất`.
![](https://i.imgur.com/BadYQQZ.png)
![](https://i.imgur.com/KI4hrSd.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/106

## [v.3.25.0306.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32503060-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form `[Tổng hợp phiếu trả]` toa nội trú: Sửa lỗi in sai `phiếu dịch truyền`.
![](https://i.imgur.com/zEy3i14.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/118

## [v.3.25.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi phiếu trả thuốc/VTYT,... tự thiết kế bị thiếu thông tin.
![](https://i.imgur.com/c5RP2qA.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/87

## [v.3.25.0220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ mẫu tự thiết kế phiếu nhập kho và xuất kho trên Medicine và trên SecondStore
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/49

![](https://i.imgur.com/NDmQrxe.png)

## [v.3.25.0217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung mẫu in tự thiết kế chức năng tổng hợp phiếu trả toa nội trú.
![](https://i.imgur.com/DW83DiT.png)
![](https://i.imgur.com/JQz3uSM.png)
![](https://i.imgur.com/0GnUcuN.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/52

## [v.3.25.0215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32502150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung mẫu in tự thiết kế chức năng tổng hợp phiếu trả toa nội trú.
➡️ Phiếu tự thiết kế trang in [Tổng hợp phiếu trả]
![](https://i.imgur.com/ZPE2FG8.png)
➡️ Phiếu tự thiết kế trang in [Tổng hợp phiếu trả Nghiện/Hướng thần/Tiền chất]
![](https://i.imgur.com/e6ikk7q.png)
➡️ Kết quả [Phiếu trả lại thuốc]
![](https://i.imgur.com/rRTGngd.png)
➡️ Kết quả [Phiếu trả lại máu]
![](https://i.imgur.com/ja55dzy.png)
➡️ Kết quả [Phiếu trả lại VTYT tiêu hao]
![](https://i.imgur.com/B4obAx7.png)
➡️ Kết quả [Phiếu trả lại hóa chất]
![](https://i.imgur.com/bCvTc4d.png)
➡️ Kết quả [Phiếu trả lại dịch truyền]
![](https://i.imgur.com/8Pgl1WZ.png)
➡️ Kết quả [Phiếu trả lại dược liệu]
![](https://i.imgur.com/HQPtKYu.png)
➡️ Kết quả [Phiếu trả lại thuốc gây nghiện]
![](https://i.imgur.com/VHUXnql.png)
➡️ Kết quả [Phiếu trả lại thuốc hướng tâm thần (tiền chất)]
![](https://i.imgur.com/OlRZn6L.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/52

## [v.3.25.0119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32501190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32501190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32501190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng quản lý và báo cáo/thống kê hàng hóa tiện ích. Theo [Mô tả [DỰ ÁN] tách hàng hóa [Tiện ích] kho nhà thuốc](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20%5BD%E1%BB%B0%20%C3%81N%5D%20t%C3%A1ch%20h%C3%A0ng%20h%C3%B3a%20%5BTi%E1%BB%87n%20%C3%ADch%5D%20kho%20nh%C3%A0%20thu%E1%BB%91c.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/3

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tách mẫu tự thiết kế phiếu lĩnh thuốc `Nghiện` và mẫu phiếu lĩnh thuốc `Hướng thần/Tiền chất` đối với tham số `bcnghienht = 2`. Bổ sung para `tieude` và `tieudephu` cho mỗi phiếu.
![image](https://github.com/user-attachments/assets/b517164a-bf8c-48b1-ade7-ef6e91ed7a1b)
![image](https://github.com/user-attachments/assets/b26fffa2-e0a0-4fda-9556-821b51a20397)
![image](https://github.com/user-attachments/assets/13b7687b-10b5-4feb-b188-a5ee3408a635)
- ☑: https://github.com/dhhiswork/YeuCau/issues/46

## [v.3.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32412140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng `[Cập nhật phiếu Chưa lĩnh - Chưa trả]`: Xử lý nghiệp vụ đối với các loại xuất toa người bệnh (loaixn=xbb) có sử dụng tạm xuất (tamxuat). Những hàng hóa có thay đổi khi xử lý, sẽ cập nhật giá trị `current.tkdatatemp.da_can_kho = 1`.
- ☑: https://github.com/dhhiswork/Loi/issues/73

## [v.3.24.1108.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411081-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411081-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi thẻ kho tủ trực
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/643

## [v.3.24.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411080-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411080-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi thẻ kho tủ trực
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/643

## [v.3.24.1104.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411041-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411041-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411041-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cập nhật xuất tủ trực không cập nhật trạng thái cân kho `tkdatatemp.da_can_kho`.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/662

## [v.3.24.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411040-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411040-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalSecondStoreexe%2F32411040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cập nhật xuất tủ trực không cập nhật trạng thái cân kho `tkdatatemp.da_can_kho`.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/662

## [v.3.24.1013.0]()

- ✨: Thực hiện - Xử lý nghiệp các loại xuất dựa vào trạng thái cân kho đối với các loại xuất: Xuất khoa phòng, Xuất khác.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/670

## [v.3.24.1006.0]()

- ✨: 💼 Medcine, SecondStore Thực hiện - Lưu trạng thái đã cân kho vào bảng tạm.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/667

## [v.3.24.0929.0]()

- ✨: Form `[Xuất khác]`: Lưu/Hiển thị/In cột `[Thành tiền]` theo `[Giá VAT]` hoặc `[Giá xuất]` phụ thuộc vào tham số `[xuatkhac.thanhtien]`.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/653

## [v.3.24.0928.0]()

- ✨: Bổ sung chức năng in hàng vượt định mức theo mẫu tự thiết kế. Riêng PK Hồng Đức có thể sử dụng mẫu này để khỏi phải tự thiết kế lại mẫu từ đầu: [XRptBCTDinhMucTonKho_HongDuc.zip](https://github.com/user-attachments/files/17173782/XRptBCTDinhMucTonKho_HongDuc.zip)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/651

## [v.3.24.0917.0]()
- 🐛: Fix lỗi in thẻ kho tủ trực
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/643#issuecomment-2354489299

## [v.3.24.0914.0]()
- ✨: Thẻ kho tủ trực
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/643#event-14210962023

## [v.3.24.0608.0]()

- 🐛: Thêm số lô, hạn dùng trên phiếu công khai
- ☑:  https://github.com/dh-hos/To_Lap_Trinh/issues/390

## [v.3.24.0605.1]()
- 🐛: Fix lỗi báo cáo sử dụng thuốc kho lẻ
- ☑: https://github.com/dh-hos/dhg.hospitalmedicine/issues/48

## [v.3.24.0605.0]()
- 🐛: Fix báo cáo sử dụng thuốc kho lẻ
- ☑: https://github.com/dh-hos/dhg.hospitalmedicine/issues/48

## [v.3.24.0603.0]()
- ✨: Cập nhật mới