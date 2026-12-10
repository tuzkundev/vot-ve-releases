# Vợt Vé — bản phát hành desktop

Repo này chỉ chứa bản cài đặt của app **Vợt Vé** (macOS Apple Silicon). App tự kiểm tra bản mới tại đây mỗi lần mở.

## Cài đặt

1. Tải file `vot-ve-<phiên bản>-arm64.dmg` ở [bản mới nhất](https://github.com/tuzkundev/vot-ve-releases/releases/latest).
2. Mở file `.dmg`, kéo **Vợt Vé** vào thư mục **Applications**.
3. App chưa ký Developer ID nên lần đầu macOS sẽ chặn. Mở **System Settings → Privacy & Security**, bấm **Open Anyway**, hoặc chạy trong Terminal:

   ```bash
   xattr -cr "/Applications/Vợt Vé.app"
   ```

## Cập nhật

Khi có bản mới, app hỏi lúc khởi động. Bấm **Cập nhật ngay**: app tự tải bản mới, thay thế và mở lại. App phải nằm trong **Applications** thì mới tự thay được.
