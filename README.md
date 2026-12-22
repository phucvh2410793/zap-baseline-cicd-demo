# Demo DAST với ZAP Baseline và GitHub Actions

Mỗi lần mở hoặc cập nhật pull request vào `main`, GitHub Actions khởi động app Python trên runner Ubuntu, đợi HTTP 200 rồi chạy ZAP Baseline. Demo so sánh hai commit trên cùng một pull request. Commit đầu thiếu header `X-Content-Type-Options`. Commit thứ hai bổ sung header và chạy lại cùng workflow.

## 1. Chạy app trên máy

App chỉ dùng thư viện chuẩn của Python 3. Để chạy app từ PowerShell:

```powershell
Set-Location D:\Pentest
python app.py
```

Mở PowerShell khác để xem header của phản hồi GET:

```powershell
curl.exe -fsS -D - -o NUL http://127.0.0.1:8000/
```

Bạn sẽ thấy `200 OK` và `Content-Type: text/html; charset=utf-8`. Bản ban đầu chưa có `X-Content-Type-Options`. Nhấn `Ctrl+C` ở terminal chạy app để dừng. Docker chỉ được dùng trên runner GitHub cho phần demo này.

## 2. Đưa demo lên repo GitHub

Tạo một repo demo trên GitHub, khởi tạo bằng README và để nhánh mặc định là `main`. Chạy các lệnh dưới đây từ thư mục cha của repo muốn clone. Thay `OWNER` và `REPO` bằng thông tin repo của nhóm.

```powershell
git clone https://github.com/OWNER/REPO.git zap-demo
Set-Location zap-demo
git switch -c demo/zap-baseline

New-Item -ItemType Directory -Force .github/workflows | Out-Null
Copy-Item -LiteralPath 'D:\Pentest\app.py','D:\Pentest\README.md' -Destination .
Copy-Item -LiteralPath 'D:\Pentest\.github\workflows\zap-baseline.yml' -Destination .github/workflows/

git add app.py README.md .github/workflows/zap-baseline.yml
git commit -m "Add Python app and ZAP Baseline workflow"
git push -u origin demo/zap-baseline
```

Trên GitHub, mở pull request từ `demo/zap-baseline` vào `main`. Trong tab **Checks**, mở job **ZAP Baseline** và đợi chạy xong trước khi sửa app.

## 3. Lưu kết quả trước khi sửa

1. Trong log của bước **Start app and run ZAP Baseline**, tìm `10021` và `ZAP exit code: 1`. Rule `10021` có mức rủi ro **Low** trong ZAP. Workflow đặt riêng rule này thành `FAIL` để minh họa chính sách chặn.
2. Mở trang **Summary** của workflow run rồi tải artifact `zap-baseline-…` trong mục **Artifacts**. Giải nén vào thư mục `before` bên ngoài repo.
3. Mở `report.html` và tìm **X-Content-Type-Options Header Missing**. Trong `report.json`, tìm mã rule `10021`. Mở `response-headers.txt` để kiểm tra header thực tế.

## 4. Sửa header rồi chạy lại

Trong bản `app.py` đã clone, thêm phương thức sau vào class `DemoHandler`, cùng mức thụt lề với `do_GET`. Đặt ở `end_headers()` để header xuất hiện trên cả phản hồi thành công và phản hồi lỗi.

```python
    def end_headers(self):
        self.send_header("X-Content-Type-Options", "nosniff")
        super().end_headers()
```

Chỉ commit thay đổi của app và giữ nguyên workflow để so sánh hai lần chạy:

```powershell
git add app.py
git commit -m "Set X-Content-Type-Options on HTTP responses"
git push
```

GitHub chạy lại workflow trên cùng pull request. Mở run của commit mới nhất trong **Checks**, tải artifact và giải nén vào thư mục `after`.

## 5. So sánh hai lần chạy

| Bằng chứng | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| `response-headers.txt` | Thiếu `X-Content-Type-Options` | Có `X-Content-Type-Options: nosniff` |
| `report.html` và `report.json` | Có cảnh báo `10021` | Cảnh báo `10021` biến mất |
| Log ZAP | Kỳ vọng `ZAP exit code: 1` | Kỳ vọng `ZAP exit code: 0` |
| Check trên pull request | Đỏ | Xanh |

Khi trình bày, chụp trạng thái check và đặt hai báo cáo cạnh nhau. Đối chiếu cảnh báo theo mã `10021`. Tổng số cảnh báo có thể vẫn lớn hơn 0 vì workflow cho phép các mục `WARN` khác.

Nếu job đỏ mà thiếu báo cáo, mở log của bước quét và xem `app.log` trong artifact nếu có. Mã `1` kèm báo cáo và rule `10021` là kết quả dự kiến ở lượt đầu. Lỗi khởi động app, tải image hoặc tạo báo cáo cần xử lý trước khi so sánh.

Nếu nhóm cần minh họa chặn merge, cấu hình **ZAP Baseline** làm *required status check* cho nhánh `main` sau khi GitHub đã nhận kết quả check đầu tiên.

## Tài liệu

- [ZAP Baseline Scan và mã thoát](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP Alert 10021](https://www.zaproxy.org/docs/alerts/10021/)
- [Lưu và tải workflow artifact trên GitHub](https://docs.github.com/en/actions/tutorials/store-and-share-data)
- [GitHub Required Status Checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)
