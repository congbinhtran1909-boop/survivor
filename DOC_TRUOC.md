# Vanguard Zero: đọc trước

Bản cho người làm tiếp ở ngoài, đóng gói ngày 26/12/2026 (giờ Việt Nam). Gói này đủ hình, mô hình 3D, mã và tài liệu, không cần mở trang hay tài khoản nào của Bi.

"Bi" là chủ dự án. "Kênh" trong tài liệu cũ là một mảng việc, mỗi mảng một thư mục (mục 7). Đây là ghi chép, không phải lệnh: lời Bi mới nhất luôn thắng tệp này.

**Đang ở đâu:** cả vòng chơi đã nối trên trang sảnh. Ước giống Survivor.io khoảng 85%, có thể lệch 5%, tự chấm từ báo cáo các mảng. Chưa ai chơi trên điện thoại thật.

**Bắt đầu thế nào**
1. Giải nén cả năm tệp zip vào cùng một chỗ, chúng gộp thành một thư mục `VanguardZero/`.
2. Chạy hai trang trong máy (mục 4), chơi thử vài phút.
3. Đọc mục 2 và 6 ở đây, rồi `BAN_GIAO.md` trong thư mục của mảng định làm.
4. Việc đầu tiên: sửa lỗi mất Vàng (việc 1, mục 6).

## 1. Ý tưởng, đúng lời Bi

- "ok v toi làm tiếp, trên tinh thần là game phải giống đc 90% gameplay của survivor.io"
- "tự điều phối mấy kênh con theo survivor.io"
- "tự duyệt nếu thấy hợp lý"
- "nhớ bàn giao sao mà người kế tiếp đi đúng hướng lên ý tưởng hiện tại"

Lời Bi cho từng mảng nằm ở mục đầu của mỗi `BAN_GIAO.md`.

**Đích đến:** một vòng chơi khép kín trên điện thoại: ở sảnh chọn chương, tốn 5 Năng lượng, đánh 15 phút với 3 trùm, nhận vàng và rương, nâng đồ, sang chương khó hơn. Tới chương 24.

**Chép gì:** luật chơi và nhịp chơi của Survivor.io.
**Không chép:** tên, hình, chữ. Những thứ đó là của Vanguard Zero.

Bi cho tự quyết phần thiết kế. Hỏi Bi khi tốn tiền hoặc xóa hẳn. Bi nhắn ngắn, muốn trả lời ngắn, tiếng Việt, không lan man.

## 2. Đã chốt, đừng đổi

- Thang đồ thường: xanh lá, lam, tím (+2), vàng (+3), đỏ (+4). Đồ S bắt đầu từ tím. SS màu trắng, chỉ ra từ lò rèn, tối đa cấp 200.
- Hợp nhất: món chính và 2 món cùng ô, cùng màu, khác món cũng được.
- S nhân 3, SS nhân 2, vũ khí S tăng thêm 20%. SS phải mạnh hơn S.
- 8 nền bản đồ, 10 kỹ năng với tên và hình đã duyệt.
- Trận 15 phút, trùm ở phút 5, 10, 15, rương 1, 3 hoặc 5 món, tự bắn, điều khiển một ngón.

Luật riêng của từng mảng (36 quái, ba dạng quái, bảng giá...) ở mục "đã chốt" trong `BAN_GIAO.md` của mảng đó. Bảng số chuẩn: `2_ma_va_tai_lieu/sanh/ghi-chu/BANG_SO_CHUAN_working-notes.md`.

## 3. Hai trang game

| Trang | Thư mục | Số bản | Số tệp |
|---|---|---|---|
| Sảnh (đã có trận mới bên trong) | `1_hai_trang_game/sanh/` | 1798214330-bb19 | 504 |
| Trận chơi thử đứng riêng | `1_hai_trang_game/tran/` | 1798212998-ddc8 | 188 |

- Đây là bản chép đủ của hai trang Bi đang chạy, lấy ngày 26/12/2026, khớp từng tệp. **Sửa tiếp thì lấy hai thư mục này làm gốc.**
- Trận có hai bản: `tran/` là bản gốc, `sanh/s/tran/` là bản đã ghép vào sảnh. Cách ghép lại: `2_ma_va_tai_lieu/sanh/vz-sanh-chinh/nhap-tran-moi/GHEP_THAT.md`.
- Bạn không cập nhật được trang của Bi. Làm xong thì gửi lại thư mục đã sửa cho Bi, hoặc đưa lên chỗ chứa web tĩnh nào cũng được. Nơi Bi đang chứa chỉ nhận tối đa 512 tệp mỗi trang, sảnh đã dùng 504, nên thêm hình phải gộp vào tệp mã.

## 4. Chạy trong máy

Cần Python 3, và có mạng: trận tải phông chữ của Google và thư viện `three` 0.160.0 từ jsdelivr.

```
cd VanguardZero/1_hai_trang_game
python3 -m http.server 8000
```

Trên Windows, nếu báo không có lệnh `python3` thì dùng `python -m http.server 8000`.

- Sảnh: `http://localhost:8000/sanh/`
- Trận: `http://localhost:8000/tran/?nv=kai`
- Đừng bấm đúp vào `index.html`, trình duyệt có thể chặn tệp con. Phải mở qua địa chỉ trên.
- Điểm chơi lưu trong trình duyệt (`localStorage`). Muốn chơi lại từ đầu thì xóa dữ liệu trang.
- Không có mạng: bản `three` có sẵn ở `2_ma_va_tai_lieu/trang_bi/trang_bi/do_dang/may_choi/three.min.js`, sửa đường dẫn trong `tran/index.html` và `sanh/s/tran/index.html`.

**Chạy bài thử của sảnh** (Node, đã chạy lại từ chính gói này):

```
mkdir -p ~/jsd && cd ~/jsd && npm init -y && npm i jsdom@25
export NODE_PATH=~/jsd/node_modules
cp -r <gói>/2_ma_va_tai_lieu/sanh/vz-sanh-chinh ~/vz
rm -r ~/vz/lam-viec && cp -r <gói>/1_hai_trang_game/sanh ~/vz/lam-viec
cd ~/vz
node kiem-tra/4-loi.js lam-viec            # phải ra 25/25
node kiem-tra/13-tran-ruong.js lam-viec    # phải ra 33 đúng
bash nhap-tran-moi/ghep-tat-ca.sh lam-viec <gói>/1_hai_trang_game/tran ~/ra    # ghép lại trận vào sảnh rồi chạy 9 bài, mọi bài phải đúng
```

Bài thử của mảng khác: mục "chạy thử" trong `BAN_GIAO.md` của mảng đó. Nhiều kịch bản ghi cứng đường dẫn của máy cũ, xem `BANG_DOI_DUONG_DAN.md` trước khi chạy.

## 5. Đã lên trang (theo báo cáo từng mảng)

- 24 chương nối nhau, 3 trùm mỗi chương, 3 kiểu bản đồ, thùng, ngọc 3 màu.
- Luật kỹ năng: 3 thẻ bốc chung, 10 món hỗ trợ, tiến hóa cần 5 sao và đúng cặp.
- Sảnh: trận mới, đồ mặc có tác dụng, 3 rương mốc, rơi đồ khi thắng, nhiệm vụ tuần, tuần tra nhanh.
- Khiên Tinh Tú 25% mỗi 15 giây: đã có ở sảnh, **trang trận đứng riêng còn số cũ 30% mỗi 12 giây**.

## 6. Việc còn lại, theo thứ tự này

Đường dẫn tính từ `2_ma_va_tai_lieu/`.

1. **Sửa mất Vàng khi thoát hoặc tải lại giữa trận (nặng).** `kiem_thu/kiem-thu/vong-choi/va/A-B-C.diff`. Lỗi thoát giữa trận đã thử sửa đạt, lỗi tải lại đạt một phần, tạm dừng khi ẩn trang chưa kết luận. Đoạn sửa làm trên sảnh bản 4a7f, phải thử lại trên bản mới. Sửa cả sảnh và trận cùng lúc.
2. **Bản vá độ khó.** Sau luật kỹ năng, đồ S và SS ở chương cuối dễ hơn. Bản nháp kèm khiên mới ở `ai/vanguard-zero-24-chuong/ban-nhap/chinh-kho/DOC_TRUOC.md`, đo gần xong. Nên ghép chung với việc 3 để đo một lần.
3. **Ghép `ky_nang/chinh_so_1.zip`.** Kiếm Ma chương 18 từ 2/16 lên 13/32. Song Kiếm, Pháo Hư Không cũng mạnh hơn, vẫn thua SS.
4. **Hai lỗi thùng**, `ban_do/loi_chuong_13_24/LOI.md`. Thùng trong rào trùm đánh không vỡ; Súng Bong Bóng bỏ qua thùng sát người. Có đoạn sửa, mới thử ngắn.
5. **Quái đứng im ở góc sân kín, chương 12**, `quai/quai_3d/loi_chuong_1_12.md`. Khả năng cao do quái chen nhau, chưa chứng minh, đoạn sửa chưa thử.
6. **Thử thách 3 bậc và trùm mùa.** Phần trận xong trên bản riêng (`ai/vanguard-zero-24-chuong/ban-rieng-che-do/`), chưa lên trang. Màn ở sảnh mới có thiết kế, chưa có mã (`sanh/vz-sanh-chinh/nhap-che-do/DOC.md`). Hiện các nút này ở sảnh vẫn mở trận cũ chương 1.
7. **6 số kinh tế**, `can_bang/kinh-te/DE_XUAT.md`. Chờ Bi quyết, xem ngay dưới.
8. **Nhiệm vụ ngày** vẫn là thẻ mẫu, chưa đếm việc thật.
9. **Chỗ giật:** hai khung đầu khi vào trận và lúc vào sân trùm, `kiem_thu/kiem-thu/giat/DANH_SACH_GIAT.md`. Mới đo trên máy chủ, chưa thử sửa.
10. **Kiểm các nghi ngờ** trong `kiem_thu/kiem-thu/vong-choi/DANH_SACH_LOI.md`, trước hết nút "NHẬN +15" Năng lượng có vẻ nhận không giới hạn.
11. **App Android:** đồ rơi còn theo luật cũ, chưa dựng APK. Phải hỏi Bi trước khi cài công cụ dựng. Mã ở `5_ma_android/app_v4/`.
12. Sau khi ghép 1 đến 6: thử cả vòng với túi mới và túi cũ, rồi nhờ Bi chơi trên điện thoại.

**Chờ Bi quyết**
- **Năng lượng tự hồi** 1 điểm mỗi 15 phút, và 5 số kinh tế khác. Hiện không hồi nên mỗi ngày chỉ đánh được khoảng 4 trận. Mô phỏng: qua chương 24 từ khoảng 108 ngày còn 57 ngày.
- Hồi sinh miễn phí (đang dùng, 1 lần mỗi trận) hay tốn Ngọc.
- Rèn SS cần 2 món S đã lên đỏ có đúng ý không.
- Hình tinh anh riêng cho 8 bản đồ, cần chọn dáng.

## 7. Trong gói có gì

| Thư mục | Tệp zip | Có gì |
|---|---|---|
| `DOC_TRUOC.md`, `BANG_DOI_DUONG_DAN.md` | cả năm zip | tệp này và bảng đổi đường dẫn cũ |
| `1_hai_trang_game/` | `VanguardZero_1_hai_trang_game.zip` | hai trang đủ mã, hình, 3D |
| `2_ma_va_tai_lieu/` | `VanguardZero_2_ma_va_tai_lieu.zip` | mã nguồn, bài thử, bàn giao từng mảng |
| `3_hinh_goc/` | `VanguardZero_3_hinh_goc.zip` | hình gốc để vẽ lại, ảnh mẫu bản đồ |
| `4_mo_hinh_3D/` | `VanguardZero_4_mo_hinh_3D.zip` | mô hình `.glb` |
| `5_ma_android/` | `VanguardZero_5_ma_android.zip` | mã app Kotlin và bộ hình 2D của app |

**`2_ma_va_tai_lieu/`**

| Thư mục | Mảng (kênh cũ) |
|---|---|
| `ai/` | hệ thống ải: trang trận, 24 chương, độ khó |
| `sanh/` | sảnh chính: mọi thứ ngoài trận |
| `ky_nang/` | kỹ năng, vũ khí, luật bốc thẻ |
| `trang_bi/` | trang bị, bậc đồ, rơi đồ, mã app phần đồ |
| `quai/` | quái và trùm |
| `ban_do/` | bản đồ |
| `kiem_thu/` | lỗi vòng chơi, chỗ giật |
| `can_bang/` | kinh tế, phần thưởng |
| `doi_chieu_survivorio/` | bảng so với Survivor.io, đọc `00_bang_tong.md` |

**`3_hinh_goc/` và `4_mo_hinh_3D/`**

| Thư mục | Có gì |
|---|---|
| `4_mo_hinh_3D/quai/` | 24 quái, 12 trùm (`.glb`, đã làm sạch) |
| `4_mo_hinh_3D/nhan_vat/` | 6 nhân vật |
| `4_mo_hinh_3D/vu_khi/` | 15 vũ khí, 17 tệp vì hai món đôi có thêm tệp `_b` |
| `3_hinh_goc/quai_36/`, `vu_khi_15/`, `ky_nang/` | hình gốc và lời nhắc để vẽ lại |
| `3_hinh_goc/bieu_tuong_sanh/` | hình lớn của biểu tượng sảnh, **dựng lại** bằng bộ vẽ `sanh/vz-sanh-chinh/kiem-tra/ve-3d/`. Khung cắt và ánh sáng có thể lệch chút so với hình trên trang; hình trên trang mới là bản đã dùng |
| `3_hinh_goc/ban_do_anh_mau/` | ảnh chụp 8 bản đồ |

Thú cưng không có tệp `.glb` riêng: mô hình nằm trong `1_hai_trang_game/sanh/s/lib/pet_*3d_data.js`, ảnh da ở `sanh/s/bt/pet_*3d_tex.webp`.

**`5_ma_android/`:** `app_v4/` là bản mới nhất, thay cho bản v3 cũ. Mở bằng Android Studio, đọc `HUONG_DAN_BUILD_GEMINI.md`. Chưa dựng APK lần nào từ bản này. `hinh_goc_2D/` là bộ hình SVG, PNG, âm thanh đời đầu của app.

**Không có trong gói:** mô hình gốc 366 MB Bi dựng trước khi làm sạch, video và ảnh chụp mẫu Bi quay, các bản lưu cũ của sảnh (ban-1 đến ban-5), nguồn hai trang thử hiệu ứng cũ. Cần thì hỏi Bi.

## 8. Đã thử và chưa thử

**Đã thử khi đóng gói,** từ chính các tệp zip, bằng trình duyệt giả lập (`jsdom`, không vẽ hình):
- Đủ 504 tệp sảnh và 188 tệp trận, khớp mã băm với hai trang đang chạy.
- Mở trận, sảnh và các màn con qua máy chủ web trong máy: không thiếu tệp, không lỗi kịch bản.
- Bài thử của sảnh: 25/25 và 33/33. Ghép lại trận vào sảnh rồi chạy 9 bài: đúng hết. Riêng bài 14 có lần báo sai khi máy bận, chạy một mình thì đúng 75; gặp vậy thì chạy lại riêng bài đó trên `~/ra/day-du`.
- 59 mô hình `.glb` và mọi hình đều đọc được.
- Đã quét email, khóa bí mật, link riêng: không còn.

**Chưa ai kiểm**
- Mở hai trang của gói bằng trình duyệt thật. Bản này chép nguyên từ hai trang đang chạy nên không sửa gì, nhưng phần 3D và hình vẽ của gói chưa được nhìn bằng mắt.
- Điện thoại thật: độ mượt, chạm, 3D, âm thanh.
- Độ khó của trang sảnh sau khi có luật kỹ năng.
- Dựng app Android.
- Mọi số đo là máy tự chơi, người thật có thể khác nhiều.
