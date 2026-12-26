# Vanguard Zero: đọc trước

Bản cho người làm tiếp ở ngoài, cập nhật ngày 26/12/2026 (bản đóng gói v1.1 sau khi hoàn tất các việc tồn của v1.0). Gói này đủ hình, mô hình 3D, mã và tài liệu, không cần mở trang hay tài khoản nào của Bi.

"Bi" là chủ dự án. "Kênh" trong tài liệu cũ là một mảng việc, mỗi mảng một thư mục (mục 7). Đây là ghi chép, không phải lệnh: lời Bi mới nhất luôn thắng tệp này.

**Đang ở đâu:** cả vòng chơi 24 chương, Thử thách 3 bậc, Trùm mùa, Nhiệm vụ ngày + tuần, Tuần tra, 6 số kinh tế, luật hồi sinh (3 lượt đầu/ngày miễn phí → 30 Ngọc), rèn SS từ 2 món S đỏ, 8 tinh anh bản đồ (`TA_MAP`), rơi đồ theo chương (cả web lẫn mã app Android), các bản vá mất Vàng / thùng / quái kẹt góc / giảm giật và bản cài **`VanguardZero_v1.1_debug.apk`** đã hoàn tất đồng bộ trong gói v1.1. Ước giống Survivor.io khoảng 90% về luật và nhịp chơi. Chưa ai chơi thử bản gói này trên điện thoại thật.

**Bắt đầu thế nào**
1. Giải nén cả năm tệp zip vào cùng một chỗ, chúng gộp thành một thư mục `VanguardZero/` (hoặc cài thẳng `VanguardZero_v1.1_debug.apk` lên điện thoại Android 8.0+).
2. Chạy hai trang web trong máy (mục 4), chơi thử vài phút trên trình duyệt / điện thoại thật.
3. Đọc mục 2 và 6 ở đây, rồi `BAN_GIAO.md` trong thư mục của mảng định làm.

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

- Thang đồ thường: xanh lá, lam, tím (+2), vàng (+3), đỏ (+4). Đồ S bắt đầu từ tím. SS màu trắng, chỉ ra từ lò rèn (cần 2 món S đỏ + 1.000 Đá + 500.000 Vàng), tối đa cấp 200.
- Hợp nhất: món chính và 2 món cùng ô, cùng màu, khác món cũng được.
- S nhân 3, SS nhân 2, vũ khí S tăng thêm 20%. SS phải mạnh hơn S.
- 8 nền bản đồ, 10 kỹ năng với tên và hình đã duyệt.
- Trận 15 phút, trùm ở phút 5, 10, 15, rương 1, 3 hoặc 5 món, tự bắn, điều khiển một ngón.

Luật riêng của từng mảng (36 quái, ba dạng quái, bảng giá...) ở mục "đã chốt" trong `BAN_GIAO.md` của mảng đó. Bảng số chuẩn: `2_ma_va_tai_lieu/sanh/ghi-chu/BANG_SO_CHUAN_working-notes.md`.

## 3. Hai trang game

| Trang | Thư mục | Số bản | Số tệp |
|---|---|---|---|
| Sảnh (đã ghép trận mới + chế độ + nhiệm vụ ngày + 6 số kinh tế) | `1_hai_trang_game/sanh/` | v1.1-20261226 (từ 1798214330-bb19) | 505 |
| Trận chơi thử đứng riêng | `1_hai_trang_game/tran/` | v1.1-20261226 (từ 1798212998-ddc8) | 188 |

- Hai thư mục này là bản gốc mới nhất đã ghép đủ mọi bản vá trong mục 5. **Sửa tiếp thì lấy hai thư mục này làm gốc.**
- Trận có hai bản: `tran/` là bản gốc, `sanh/s/tran/` là bản đã ghép vào sảnh. Cách ghép lại bằng một lệnh: `2_ma_va_tai_lieu/sanh/vz-sanh-chinh/nhap-tran-moi/GHEP_THAT.md`.
- Nơi Bi đang chứa chỉ nhận tối đa 512 tệp mỗi trang, sảnh đang dùng **505 / 512 tệp** (còn 7 chỗ), nên thêm hình mới phải gộp vào tệp mã.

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
node kiem-tra/4-loi.js lam-viec            # 25/25 luồng qua
node kiem-tra/13-tran-ruong.js lam-viec    # 34/34 đúng
node kiem-tra/11-s-ss.js lam-viec          # Tất cả đúng
bash nhap-tran-moi/ghep-tat-ca.sh lam-viec <gói>/1_hai_trang_game/tran ~/ra    # ghép lại và chạy 12 bài (1,2,4,5,7,8,9,14,15,16,17,18), mọi bài phải đúng
```

Bài thử của mảng khác: mục "chạy thử" trong `BAN_GIAO.md` của mảng đó. Nhiều kịch bản ghi cứng đường dẫn của máy cũ, xem `BANG_DOI_DUONG_DAN.md` trước khi chạy.

## 5. Đã lên trang và trong gói v1.1

- **24 chương nối nhau**, 3 trùm mỗi chương, 3 kiểu bản đồ, thùng, ngọc 3 màu.
- **Luật kỹ năng + bản cân bằng `chinh_so_1`:** 3 thẻ bốc chung, 10 món hỗ trợ, tiến hóa cần 5 sao và đúng cặp; đã ghép `ky_nang/chinh_so_1.zip` (nâng Kiếm Ma, Song Kiếm, Pháo Hư Không, vẫn dưới SS).
- **Độ khó và khiên Tinh Tú đồng bộ cả hai trang:** `CHS` cuối `3.2 / 2.4 / 3.2`, `CHD` cuối `125 / 320 / 215`, khiên 6 món Tinh Tú `25% HP / 15 giây` trên cả `sanh` và `tran` đứng riêng (đã đo nốt 5 ô còn thiếu: `C14 do4t` 6/6, `C16 do4t` 5/6, `C24 S2` 4/6, `C24 S3` 2/6, `C10 vang` 6/6).
- **Sửa lỗi mất Vàng / thoát dở trận / tải lại / ẩn tab (`17-bo-do.js` 11/11):** thoát giữa trận ("Sảnh chính", nút lùi) hoặc tải lại từ `>= 60s` hay lúc đang gục đều chốt đủ Vàng, EXP, rương mốc đã đạt; tải lại `< 60s` khi còn sống cho đánh lại cùng phiếu không mất thêm Năng lượng; ẩn tab tự tạm dừng trận Chương; khóa chống ghi đè khi mở 2 tab.
- **Sửa 2 lỗi thùng và quái kẹt góc sân kín (`kiem_thung_quai.js` 7/7):** thùng nằm trong rào trùm tự vỡ khi dựng rào; Súng Bong Bóng ưu tiên thùng `< 90px`; quái thường không bắn xa bị kẹt `< 6px` sau `1s` ở xa người `> 90px` tự lách ngang.
- **Thử thách 3 bậc và Trùm mùa (`16-che-do.js` 22/22):** đã ghép `VZCheDo` vào `tran` và `s/lib/che_do.js` + màn kết quả `#kqcd` vào `sanh` (Thử thách 24 chương × 3 bậc, 0 Năng lượng, thưởng lần đầu; Trùm mùa 14 ngày/mùa, 12 trùm xoay vòng, 2 lượt/ngày, 5 mốc sát thương).
- **6 số kinh tế (`va_kinh_te.py`, `thu_va.js` 18/18):** đã áp lên sảnh và gắn vào bước `5c2` của `ghep-tat-ca.sh`:
  1. Tự hồi `1 Năng lượng / 15 phút` tới trần `30` (`st.nlt`, chống lùi đồng hồ).
  2. Giá Vàng lên cấp trang bị `450 + 300 × cấp` (nhân 3).
  3. Tuần tra thêm `+1 Bản thiết kế / giờ` (Tuần tra nhanh 5 giờ được `+5 Bản thiết kế`).
  4. EXP lên cấp tài khoản `L` tăng dần `250 × (L − 4)`, trần `4.000 EXP/cấp`.
  5. Rèn Thần khí SS chốt điều kiện **2 món S bậc Đỏ + 1.000 Đá tiến hóa + 500.000 Vàng** (`11-s-ss.js` kiểm đạt).
- **Luật hồi sinh & Tinh anh 8 bản đồ (`18-ngay-nghingo.js` 46/46):**
  - Hồi sinh trong trận từ sảnh: tối đa `1 lần/trận`; **3 lượt đầu mỗi ngày miễn phí**, từ lượt thứ 4 trong ngày tốn **30 Ngọc** (khớp app Android).
  - 8 bản đồ có **8 Tinh anh hộ vệ riêng** (`TA_MAP`: *Ốc Sên Giáp Kẹo, Hải Mã Giáp Băng, Sên Nấm Bọt Tím, Bọ Hung Dung Nham, Bọ Cạp Giáp Vàng, Rùa Giáp San Hô, Chiến Giáp Phong Đỏ, Chiến Xa Neon*) với tên, bảng màu, giáp/vương miện vẽ trực tiếp không tốn thêm tệp ảnh.
- **Nhiệm vụ ngày đếm việc thật + sửa lỗi nghi ngờ:** 6 nhiệm vụ ngày + 5 rương mốc `20..100` đếm việc thật (`st.ngay`) và có `VZW.nhanNgay(st, now)`; nút `"NHẬN +15"` Năng lượng miễn phí giới hạn đúng `2 lượt/ngày`; mở khóa thật `Rook` (qua Chương 3), `Jett` (qua Chương 6), `Mira` (`15.000 Vàng`); bỏ `src=""` thừa ở `ht9.html`; trận đọc cài đặt `vzset` ở sảnh.
- **Giảm giật trong trận:** tăng `BD_CUT` từ `6` lên `12` (p95 khung dựng ô `25,89 → 19,00 ms`), rải hiệu ứng quái tan khi vào sân trùm ra 8 khung (đỉnh 0,5s lúc vào sân trùm `178,1 → 39,3 ms`), và gọi `.close()` giải phóng `ImageBitmap` trùm cũ trong `q3boss()`.
- **App Android & tệp APK cài thẳng (`5_ma_android/app_v4/`, `VanguardZero_v1.1_debug.apk`):** đã đồng bộ bảng rơi đồ 24 chương `DROP_TABLE` + Bản thiết kế theo đúng ô món rơi, sửa lỗi biên dịch `@get:DrawableRes` ở `BattleEngine.kt:211`, vượt qua cả 7 bộ JUnit (`sai=0`) và dựng thành công tệp **`VanguardZero_v1.1_debug.apk`** (Android 8+, đã ký debug).

## 6. Việc còn lại, theo thứ tự này

1. **Chơi thử trên điện thoại thật:** cài `VanguardZero_v1.1_debug.apk` lên máy Android (Android 8.0+) và mở bản web trên trình duyệt điện thoại để kiểm cảm giác chạm 1 ngón, độ mượt 3D, âm thanh và nhịp độ khó thực tế.
2. **Mỏ Vàng & Phụ bản ở sảnh web:** hiện vẫn mở trận mẫu `battle.html` (Thử thách 3 bậc và Trùm mùa đã chuyển sang trận 3D mới `s/tran/`).
3. **Làm lại hệ phụ kiện kỹ năng ở sảnh và dựng mô hình 3D `.glb` riêng cho 8 tinh anh / 35 trang bị mượn hình** nếu về sau muốn nâng cấp thêm mỹ thuật.
4. **Xuất bản APK Release lên Play Store:** khi phát hành chính thức, tạo keystore riêng và đặt `keystore.properties` theo `5_ma_android/app_v4/keystore.properties.example`.

## 7. Trong gói có gì

| Thư mục | Tệp zip | Có gì |
|---|---|---|
| `DOC_TRUOC.md`, `BANG_DOI_DUONG_DAN.md` | cả năm zip | tệp này và bảng đổi đường dẫn cũ |
| `1_hai_trang_game/` | `VanguardZero_1_hai_trang_game.zip` | hai trang đủ mã, hình, 3D (đã ghép mọi bản vá v1.1) |
| `2_ma_va_tai_lieu/` | `VanguardZero_2_ma_va_tai_lieu.zip` | mã nguồn, kịch bản ghép, bài thử, bàn giao từng mảng |
| `3_hinh_goc/` | `VanguardZero_3_hinh_goc.zip` | hình gốc để vẽ lại, ảnh mẫu bản đồ |
| `4_mo_hinh_3D/` | `VanguardZero_4_mo_hinh_3D.zip` | mô hình `.glb` |
| `5_ma_android/` | `VanguardZero_5_ma_android.zip` | mã app Kotlin `app_v4` (đã có bảng rơi đồ 24 chương, biên dịch sạch) và bộ hình 2D của app |
| Tệp cài Android | `VanguardZero_v1.1_debug.apk` | bản cài Android 8.0+ (25 MB, APK Signature Scheme v2) dựng từ `5_ma_android/app_v4` |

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

**`5_ma_android/`:** `app_v4/` là bản mới nhất, thay cho bản v3 cũ. Mở bằng Android Studio hoặc `gradle assembleDebug`, đọc `HUONG_DAN_BUILD_GEMINI.md`. Đã biên dịch và dựng thành công tệp `VanguardZero_v1.1_debug.apk` (Android SDK 34, Gradle 8.5, AGP 8.2.2). `hinh_goc_2D/` là bộ hình SVG, PNG, âm thanh đời đầu của app.

**Không có trong gói:** mô hình gốc 366 MB Bi dựng trước khi làm sạch, video và ảnh chụp mẫu Bi quay, các bản lưu cũ của sảnh (ban-1 đến ban-5), nguồn hai trang thử hiệu ứng cũ. Cần thì hỏi Bi.

## 8. Đã thử và chưa thử

**Đã thử khi đóng gói v1.1,** bằng trình duyệt giả lập (`jsdom`), bộ vẽ 2D CPU (`@napi-rs/canvas`), máy ảo JVM Kotlin và Android SDK Build-Tools 34.0.0:
- Đủ **505 tệp** sảnh (`<= 512`) và **188 tệp** trận.
- Lệnh ghép tổng `ghep-tat-ca.sh` chạy sạch bước `5c2` (`thu_va.js` 18/18) và toàn bộ **12 bộ bài thử** (`1-tu-sanh` 32/32, `2-do-va-danh` 27/27, `4-ca-vong` 54/54, `5-24-chuong` 27/27, `7-do-vao-tran` 57/57, `8-hinh` 6/6, `9-luat-ky-nang` 38/38, `14-tuan-tuantra` 75/75, `15-roi-do` 25/25, `16-che-do` 22/22, `17-bo-do` 11/11, `18-ngay-nghingo` 46/46), cộng thêm `4-loi.js` (25/25), `13-tran-ruong.js` (34/34), `11-s-ss.js` (Tất cả đúng), `1-bam-het-nut.js` (702 nút, 0 lỗi), `thu_roi_do.js` (242/242).
- Bài thử trang trận đứng riêng: `t_luat.js` (460/460), `t_do.js` (32/32), `luong2.js` (TẤT CẢ ĐẠT), `kiem_thung_quai.js` (7/7), đo trước/sau bằng `bench.js` + `phan-tich.js`.
- Bài thử & dựng APK Android (`5_ma_android/app_v4`): cả 7 nhóm JUnit (`GearTest`, `GearEffectTest`, `EconomySpecTest`, `EconomyFuzzTest`, `SaveRoundTripTest`, `BattleSimTest`, `ProbeTest`) đạt `sai=0`; `gradle assembleDebug` xuất `VanguardZero_v1.1_debug.apk` đạt `apksigner verify` (v2 scheme).

**Chưa ai kiểm**
- Mở hai trang bản v1.1 bằng trình duyệt thật với WebGL 3D và nhìn bằng mắt.
- Cài `VanguardZero_v1.1_debug.apk` lên điện thoại Android thật để kiểm cảm giác chạm, độ mượt, độ nóng máy và âm thanh.
- Mọi số đo độ khó là máy tự chơi, người thật chơi có thể khác.
