# Chú Gác Trạm: tải về

Trang tải app Chú Gác Trạm cho kỹ thuật viên WeatherPlus: **https://vhkhuyen.github.io/chu-gac-tram-download/**

Repo này chỉ chứa trang tải và các bản phát hành (mục Releases), không chứa mã nguồn.

## Phát hành bản mới (cho người bảo trì)

1. Đóng gói từ repo mã nguồn `vhkhuyen/chu-gac-tram`: Windows `scripts/build_windows.ps1` (máy Windows),
   Mac `scripts/build_mac.sh`, Linux `scripts/build_linux.sh`, Android `flutter build apk --release`.
2. Tạo Release ở repo này, tag `vX.Y.Z`, đính kèm đúng 6 tên file: `ChuGacTram-Setup.exe`,
   `ChuGacTram-mac.dmg`, `ChuGacTram-mac-apple.zip`, `ChuGacTram-mac-intel.zip`, `ChuGacTram-linux-amd64.deb`, `ChuGacTram-android.apk`.

   ```
   gh release create vX.Y.Z <các file> --repo vhkhuyen/chu-gac-tram-download --title "Chú Gác Trạm X.Y.Z" --notes-file ghi-chu.md
   ```

3. Sửa `index.html`: số bản và ngày (dưới nút lớn và 4 dòng tải), mục **Có gì mới** (3 đến 5 dòng cho kỹ thuật viên).

Nút tải luôn trỏ tới bản mới nhất (`releases/latest/download/...`), không phải sửa link. Dòng macOS dùng
`ChuGacTram-mac.dmg`; vẫn đính kèm `ChuGacTram-mac-apple.zip` và `ChuGacTram-mac-intel.zip` (cùng một file
`ChuGacTram-mac.zip` do script tạo) vì app đã cài tìm các tên này để cập nhật.
`trang.css` là kiểu chữ chung của 3 trang.

Ảnh trong `anh/` chụp từ chế độ dữ liệu mẫu của app (`--dart-define=DEMO=true`), có bản sáng và tối (`-toi`).
