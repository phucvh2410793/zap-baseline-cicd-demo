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

## 5. Kết quả trên GitHub Actions

Hai lượt chạy dùng ZAP Baseline 2.17.1 trên cùng [pull request #1](https://github.com/phucvh2410793/zap-baseline-cicd-demo/pull/1). Commit thứ hai thêm header `X-Content-Type-Options: nosniff` và dùng cùng cấu hình quét.

| Bằng chứng | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| Commit | `af58917` | `ea8ccf9` |
| Header trong `response-headers.txt` | Thiếu `X-Content-Type-Options` | `X-Content-Type-Options: nosniff` |
| Rule `10021` trong báo cáo | Có cảnh báo **X-Content-Type-Options Header Missing** | Cảnh báo biến mất |
| Số loại cảnh báo trong báo cáo JSON | 7 | 6 |
| Mã thoát ZAP | `1` | `0` |
| Trạng thái workflow | Thất bại theo chính sách kiểm tra | Thành công |
| Lượt chạy | [Xem run trước khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/50989007078) | [Xem run sau khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/50989383685) |
| Artifact | [Tải báo cáo trước khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/50989007078/artifacts/17517956873) | [Tải báo cáo sau khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/50989383685/artifacts/17517609496) |

Rule `10021` được đặt thành `FAIL` để minh họa điều kiện chặn. Sau khi sửa header, sáu loại cảnh báo còn lại ở mức `WARN` theo cấu hình pipeline, nên job trả mã `0` khi dùng cờ `-I`.

Mỗi artifact chứa `report.html`, `report.json`, `response-headers.txt` và `app.log`. Khi đưa kết quả vào báo cáo, dùng hai file header để xác nhận thay đổi HTTP và hai báo cáo ZAP để đối chiếu rule `10021`. Repo ở chế độ riêng tư, nên người tải cần đăng nhập GitHub và có quyền đọc repo.

Nếu job đỏ mà thiếu báo cáo, mở log của bước quét và xem `app.log` trong artifact nếu có. Mã `1` kèm báo cáo và rule `10021` là kết quả dự kiến ở lượt đầu. Lỗi khởi động app, tải image hoặc tạo báo cáo cần xử lý trước khi so sánh.

Nếu nhóm cần minh họa chặn merge, cấu hình **ZAP Baseline** làm *required status check* cho nhánh `main` sau khi GitHub đã nhận kết quả check đầu tiên.

## Tài liệu

- [ZAP Baseline Scan và mã thoát](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP Alert 10021](https://www.zaproxy.org/docs/alerts/10021/)
- [Lưu và tải workflow artifact trên GitHub](https://docs.github.com/en/actions/tutorials/store-and-share-data)
- [GitHub Required Status Checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)
