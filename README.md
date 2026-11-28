# Tower-Of-Fantasy-Mod-Tool-Yomi

> Extension **Tower of Fantasy** cho [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) — 3Dmigoto (bo3b) + quản lý mod skin .pak cho Tower of Fantasy.
> Extension **Tower of Fantasy** for Yomi-Game Mod Launcher — 3Dmigoto (bo3b) + .pak skin mod manager for Tower of Fantasy.

## Mục lục / Table of contents
- [Giới thiệu](#giới-thiệu--about)
- [Cài đặt](#cài-đặt--installation)
- [Định dạng](#định-dạng-extensionjson--format)
- [Đóng góp](#đóng-góp--contributing)
- [Giấy phép](#giấy-phép--license)

## Giới thiệu / About
Mỗi game trong Yomi-Game Mod Launcher là một *extension* (theo mô hình kho extension của Aniyomi / Mangayomi).
Kho này chỉ chứa tệp mô tả `extension.json` — **không chứa mã thực thi**. Launcher đọc tệp qua
`https://raw.githubusercontent.com/YomiHub-Project/Tower-Of-Fantasy-Mod-Tool-Yomi/main/extension.json`.

- Mã extension: `tof` · phiên bản `1.0.0` · cần launcher ≥ `0.0.2`
- Importer 3Dmigoto: `3DMIGOTO` (gói `bo3b/3Dmigoto`)
- Tệp thực thi game: `QRSL.exe`, `tof_launcher.exe`
- Nguồn tìm mod / Mod search: Nexus Mods (`toweroffantasy`)
- Mod `.pak` (Unreal) folder: `Hotta\Content\Paks\~mods`

## Cài đặt / Installation
Extension chính thức được nhúng sẵn trong launcher 0.0.2+. Để cập nhật hoặc cài lại:
**Cài đặt → Extension → Kiểm tra cập nhật extension** (hoặc **Thêm repo extension** và nhập `YomiHub-Project/Tower-Of-Fantasy-Mod-Tool-Yomi`).

The official extension ships inside launcher 0.0.2+. To update/reinstall: **Settings → Extensions → Check for extension updates**
(or **Add extension repo** → `YomiHub-Project/Tower-Of-Fantasy-Mod-Tool-Yomi`).

## Định dạng `extension.json` / Format
Xem đặc tả đầy đủ tại [`docs/SPEC_0.0.2.md` §3](https://github.com/YomiHub-Project/Yomi-Game-Mode/blob/main/docs/SPEC_0.0.2.md).
Quy tắc bảo mật: chỉ nhận repo `github.com`, `id` dạng `[a-z0-9_-]{1,24}`, `package` chỉ là tên kho GitHub (launcher không chạy mã từ extension).

## Đóng góp / Contributing
Mở issue / pull request. Khi đổi `extension.json` hãy tăng `version` để launcher nhận bản cập nhật.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE). Tên và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.
Chỉ hỗ trợ mod hình ảnh (3Dmigoto / .pak skin); không hỗ trợ cheat hay vượt anti-cheat.
