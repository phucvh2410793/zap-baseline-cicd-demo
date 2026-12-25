# Integrating DAST into CI/CD Pipelines with OWASP ZAP and GitHub Actions

**Group 7** — Python web application, ZAP Baseline, Docker and GitHub Actions.

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

### 1. Nhóm làm gì?

Nhóm tích hợp ZAP Baseline vào GitHub Actions để kiểm tra một ứng dụng web Python đơn giản khi mở hoặc cập nhật pull request vào `main`. Workflow khởi động app, đợi phản hồi HTTP, chạy ZAP trong Docker, giữ mã thoát của trình quét và tải báo cáo lên artifact ngay cả khi bước quét thất bại.

Demo trên **[PR #2](https://github.com/phucvh2410793/zap-baseline-cicd-demo/pull/2)** so sánh hai commit: bản đầu thiếu `X-Content-Type-Options`, bản sau thêm `X-Content-Type-Options: nosniff`. Phần đã triển khai là kiểm tra bảo mật trong CI; demo không có bước triển khai ứng dụng (CD).

```text
Open/update PR → Checkout → Start Python app → Wait for HTTP 200
              → ZAP Baseline in Docker → Evaluate exit code
              → Upload HTML, JSON, response headers and app log
              → Review the PR check and reports
```

### 2. Kết quả mới: PR #2, 7 → 5

Đây là cặp kết quả dùng trong báo cáo cuối của nhóm, thay cho cặp PR #1 trước đó. Hai phiên bản dùng cùng file workflow và cùng image ZAP được cố định bằng digest. JSON ghi nhận ZAP **2.17.1**.

| Bằng chứng | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| PR | #2 | #2 |
| Head commit | `f6b0617` | `699c2cc` |
| HTTP tại trang gốc | `200 OK` | `200 OK` |
| `X-Content-Type-Options` | Thiếu | `nosniff` |
| Rule `10021` | Có | Không còn |
| Số `pluginid` khác nhau trong JSON | **7** | **5** |
| Số dòng trong bảng HTML Alerts | **9** | **7** |
| Log `FAIL-NEW` | 1 | 0 |
| Log `WARN-NEW` | 6 | 5 |
| Mã thoát ZAP | `1` | `0` |
| Kết quả job | Failure | Success |
| Upload artifact | Success | Success |
| Lượt chạy | [51593366066](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066) | [51593659659](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659) |
| Job và log | [159463939998](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066/job/159463939998) | [159464900497](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659/job/159464900497) |
| Artifact | [Báo cáo trước khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066/artifacts/17771497565) | [Báo cáo sau khi sửa](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659/artifacts/17769684699) |

**Cách hiểu đúng kết quả:**

- **7 → 5** là số mã `pluginid` khác nhau trong JSON, không phải số URL hoặc số lỗ hổng đã xác nhận khai thác được.
- **9 → 7** là số dòng HTML Alerts. Plugin `90004` có ba biến thể COEP, COOP và CORP, nên xuất hiện thành ba dòng HTML nhưng chỉ tính một plugin ID.
- Việc thêm `nosniff` được xác nhận bằng header HTTP thực tế và việc rule `10021` biến mất.
- Rule `10020` cũng không xuất hiện trong báo cáo sau, nhưng nguyên nhân chưa được xác định. Không quy toàn bộ mức giảm 7 → 5 cho việc thêm `nosniff`.
- Check xanh nghĩa là đáp ứng chính sách đã cấu hình cho lần quét đó. Các phát hiện khác vẫn còn và cần xem xét.

| Plugin ID | Nhóm phát hiện | Trước / sau |
| --- | --- | --- |
| `10020` | Missing Anti-clickjacking Header | Có / không còn; chưa xác định nguyên nhân |
| `10021` | X-Content-Type-Options Header Missing | Có / không còn; đã xác nhận sửa header |
| `10036` | Server version information disclosure | Có / có |
| `10038` | Content Security Policy header missing | Có / có |
| `10049` | Storable and Cacheable Content | Có / có |
| `10063` | Permissions Policy header missing | Có / có |
| `90004` | Ba biến thể cross-origin policy | Có / có |

### 3. Mở và so sánh bằng chứng

1. Mở [PR #2](https://github.com/phucvh2410793/zap-baseline-cicd-demo/pull/2), xem hai commit trong tab **Commits**. Dùng link run cụ thể ở trên để xem cả lượt thất bại cũ.
2. Tải hai artifact, giải nén riêng thành `before` và `after`.
3. Mở `response-headers.txt`: bản trước thiếu header, bản sau có `X-Content-Type-Options: nosniff`.
4. Mở `report.html`, tìm **X-Content-Type-Options Header Missing** và đối chiếu rule `10021` trong `report.json`.
5. Xem log để đối chiếu mã thoát ZAP và trạng thái upload. Mỗi artifact gồm `report.html`, `report.json`, `response-headers.txt`, `app.log`.

Artifact trước có tên `zap-baseline-51593366066-1`; artifact sau là `zap-baseline-51593659659-1`. Tải artifact có thể yêu cầu đăng nhập GitHub. Artifact có thời hạn lưu trữ, nên giữ bản tải về cùng tài liệu nộp.

Đếm lại từ JSON bằng PowerShell, chạy tại thư mục chứa hai thư mục `before` và `after`:

```powershell
foreach ($phase in "before", "after") {
    $path = Join-Path $phase "report.json"
    $report = Get-Content -LiteralPath $path -Raw | ConvertFrom-Json
    $ids = @($report.site.alerts.pluginid | Sort-Object -Unique)
    "$phase : $($ids.Count) plugin IDs"
    $ids -join ", "
}
```

### 4. Lấy đúng phiên bản và chạy app trên máy

Cần Python 3 và Git. App dùng thư viện chuẩn, không cần cài package Python. Docker chạy trên runner cho quy trình CI bên dưới.

Mã app và workflow của thí nghiệm nằm trong các commit PR #2. Trong một thư mục mới, clone repo rồi tạo nhánh từ commit trước khi sửa:

```powershell
git clone https://github.com/phucvh2410793/zap-baseline-cicd-demo.git zap-demo
Set-Location zap-demo
git switch -c demo/local-pr2 f6b061717f6e0ec7324c63daae603f080896b93e
python app.py
```

Mở terminal khác tại thư mục repo và kiểm tra GET:

```powershell
curl.exe -fsS -D - -o NUL http://127.0.0.1:8000/
```

Nhấn `Ctrl+C` ở terminal chạy app để dừng. Để xem bản đã sửa trong nhánh thực hành, lấy riêng file app sau rồi chạy lại:

```powershell
git restore --source=699c2cc9fb4796461bca47feabd28779e686e415 -- app.py
python app.py
```

Lặp lại lệnh curl: phản hồi có `X-Content-Type-Options: nosniff`. Kiểm tra local này không tạo ra kết quả GitHub Actions mới.

### 5. Chạy lại trước–sau trên một PR mới

Dùng tài khoản có quyền ghi repo, hoặc fork repo và thay remote tương ứng. Actions phải được bật. Thực hiện trong một bản clone mới, không thay đổi nhánh lịch sử của PR #2.

```powershell
git clone https://github.com/phucvh2410793/zap-baseline-cicd-demo.git zap-demo-practice
Set-Location zap-demo-practice
git switch -c demo/reproduce-header
git restore --source=f6b061717f6e0ec7324c63daae603f080896b93e -- app.py .github/workflows/zap-baseline.yml
git add app.py .github/workflows/zap-baseline.yml
git commit -m "demo: add app without nosniff and tested ZAP workflow"
git push -u origin demo/reproduce-header
```

Mở PR từ nhánh thực hành vào `main`. Đợi lượt đầu hoàn tất và lưu artifact trước khi sửa.

Trong `DemoHandler`, thêm phương thức này cùng mức thụt lề với `do_GET`:

```python
    def end_headers(self):
        self.send_header("X-Content-Type-Options", "nosniff")
        super().end_headers()
```

`end_headers()` áp dụng header tại điểm hoàn tất header dùng chung, bao gồm các phản hồi lỗi đi qua handler. Bằng chứng HTTP trong thí nghiệm trực tiếp xác nhận đường dẫn trang gốc.

```powershell
python -m py_compile app.py
git diff -- app.py
git add app.py
git commit -m "fix: add nosniff response header"
git push
```

Push vào cùng nhánh để kích hoạt lượt tiếp theo trên cùng PR mới. Giữ nguyên workflow, tải artifact sau và so sánh theo mục 3. Lần thực hành mới có PR/run ID riêng; số phát hiện có thể thay đổi, hãy ghi kết quả thực tế thay vì ép về 7 → 5.

### 6. Chính sách, xử lý lỗi và giới hạn

- ZAP Baseline khám phá trang rồi kiểm tra thụ động lưu lượng thu được; nó không chạy giai đoạn tấn công chủ động của full scan.
- Workflow đặt rule `10021` thành `FAIL` dù mức rủi ro ZAP của rule là **Low**. Mức rủi ro và chính sách làm job thất bại là hai thuộc tính khác nhau.
- Cờ `-I` cho phép kết quả chỉ có WARN không làm scan thất bại. Mã thoát được giữ lại; upload dùng `if: ${{ !cancelled() }}` để vẫn lưu bằng chứng sau lỗi quét.
- Job đỏ kèm rule `10021`, báo cáo hợp lệ và mã thoát `1` là kết quả trước sửa dự kiến. Lỗi khởi động app, tải image hoặc tạo báo cáo phải được xử lý riêng.
- Demo chỉ kiểm tra app của nhóm trên runner. Không có xác thực, cơ sở dữ liệu hay kiểm thử đầy đủ luồng nghiệp vụ.
- Chưa xác minh cơ chế bắt buộc chặn merge. Muốn chặn merge cần cấu hình required status check qua branch protection/ruleset và kiểm tra cả quyền bypass.

[Xem workflow đã dùng](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/f6b061717f6e0ec7324c63daae603f080896b93e/.github/workflows/zap-baseline.yml) · [App trước](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/f6b061717f6e0ec7324c63daae603f080896b93e/app.py) · [App sau](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/699c2cc9fb4796461bca47feabd28779e686e415/app.py)

---

## English

### 1. What did the team build?

Group 7 integrated ZAP Baseline into GitHub Actions to check a small Python web application when a pull request is opened or updated against `main`. The workflow starts the app, waits for an HTTP response, runs ZAP in Docker, preserves the scanner exit status, and uploads reports even when the scan step fails.

The experiment on **[PR #2](https://github.com/phucvh2410793/zap-baseline-cicd-demo/pull/2)** compares two commits: the first omits `X-Content-Type-Options`; the second adds `X-Content-Type-Options: nosniff`. The implementation covers security checking in CI. It does not deploy an application as a CD stage.

```text
Open/update PR → Checkout → Start Python app → Wait for HTTP 200
              → ZAP Baseline in Docker → Evaluate exit code
              → Upload HTML, JSON, response headers and app log
              → Review the PR check and reports
```

### 2. Updated results: PR #2, 7 → 5

This is the evidence pair used in the team's final report, replacing the earlier PR #1 comparison. Both versions use the same workflow file and the same digest-pinned ZAP image. The JSON reports identify ZAP **2.17.1**.

| Evidence | Before the fix | After the fix |
| --- | --- | --- |
| PR | #2 | #2 |
| Head commit | `f6b0617` | `699c2cc` |
| Root HTTP status | `200 OK` | `200 OK` |
| `X-Content-Type-Options` | Missing | `nosniff` |
| Rule `10021` | Present | Absent |
| Distinct JSON `pluginid` values | **7** | **5** |
| Rows in the HTML Alerts table | **9** | **7** |
| Log `FAIL-NEW` | 1 | 0 |
| Log `WARN-NEW` | 6 | 5 |
| ZAP exit code | `1` | `0` |
| Job conclusion | Failure | Success |
| Artifact upload | Success | Success |
| Workflow run | [51593366066](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066) | [51593659659](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659) |
| Job and log | [159463939998](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066/job/159463939998) | [159464900497](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659/job/159464900497) |
| Artifact | [Before reports](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593366066/artifacts/17771497565) | [After reports](https://github.com/phucvh2410793/zap-baseline-cicd-demo/actions/runs/51593659659/artifacts/17769684699) |

**How to interpret the results:**

- **7 → 5** counts distinct `pluginid` values in JSON. It does not count URLs or confirmed exploitable vulnerabilities.
- **9 → 7** counts HTML Alerts rows. Plugin `90004` has three variants—COEP, COOP and CORP—which occupy three HTML rows but count as one distinct plugin ID.
- The actual HTTP header capture and disappearance of rule `10021` verify the intended `nosniff` correction.
- Rule `10020` is also absent from the later report, but the cause has not been established. The full 7 → 5 decrease cannot be attributed to adding `nosniff`.
- A passing check means the observed scan met its configured policy. Other findings remain and require review.

| Plugin ID | Finding group | Before / after |
| --- | --- | --- |
| `10020` | Missing Anti-clickjacking Header | Present / absent; cause unverified |
| `10021` | X-Content-Type-Options Header Missing | Present / absent; header fix verified |
| `10036` | Server version information disclosure | Present / present |
| `10038` | Content Security Policy header missing | Present / present |
| `10049` | Storable and Cacheable Content | Present / present |
| `10063` | Permissions Policy header missing | Present / present |
| `90004` | Three cross-origin policy variants | Present / present |

### 3. Inspect and compare the evidence

1. Open [PR #2](https://github.com/phucvh2410793/zap-baseline-cicd-demo/pull/2) and inspect its two commits under **Commits**. Use the specific run links above to inspect the earlier failed run.
2. Download both artifacts and extract them separately into `before` and `after`.
3. Open `response-headers.txt`: the earlier response lacks the header; the later response includes `X-Content-Type-Options: nosniff`.
4. Open `report.html`, find **X-Content-Type-Options Header Missing**, and check rule `10021` in `report.json`.
5. Compare ZAP exit codes and upload status in the logs. Each artifact contains `report.html`, `report.json`, `response-headers.txt` and `app.log`.

The earlier artifact is `zap-baseline-51593366066-1`; the later artifact is `zap-baseline-51593659659-1`. Artifact downloads may require GitHub sign-in. Retention is finite, so preserve downloaded copies with the submission materials.

To recount distinct plugin IDs in PowerShell, run this from the directory containing `before` and `after`:

```powershell
foreach ($phase in "before", "after") {
    $path = Join-Path $phase "report.json"
    $report = Get-Content -LiteralPath $path -Raw | ConvertFrom-Json
    $ids = @($report.site.alerts.pluginid | Sort-Object -Unique)
    "$phase : $($ids.Count) plugin IDs"
    $ids -join ", "
}
```

### 4. Get the correct version and run the app locally

Install Python 3 and Git. The app uses Python's standard library and needs no additional Python packages. Docker runs on the GitHub runner for the CI procedure below.

The experimental app and workflow are in the PR #2 commits. In a new directory, clone the repository and create a branch from the before-fix commit:

```powershell
git clone https://github.com/phucvh2410793/zap-baseline-cicd-demo.git zap-demo
Set-Location zap-demo
git switch -c demo/local-pr2 f6b061717f6e0ec7324c63daae603f080896b93e
python app.py
```

Open another terminal in the repository directory and issue a GET request:

```powershell
curl.exe -fsS -D - -o NUL http://127.0.0.1:8000/
```

Press `Ctrl+C` in the app terminal to stop it. To inspect the fixed version on the practice branch, restore only the later app file and restart:

```powershell
git restore --source=699c2cc9fb4796461bca47feabd28779e686e415 -- app.py
python app.py
```

Repeat curl: the response now includes `X-Content-Type-Options: nosniff`. This local check does not create a new GitHub Actions result.

### 5. Reproduce before and after on one new PR

Use an account with repository write access, or fork the repository and adjust the remote accordingly. Actions must be enabled. Work in a fresh clone and preserve the historical PR #2 branch.

```powershell
git clone https://github.com/phucvh2410793/zap-baseline-cicd-demo.git zap-demo-practice
Set-Location zap-demo-practice
git switch -c demo/reproduce-header
git restore --source=f6b061717f6e0ec7324c63daae603f080896b93e -- app.py .github/workflows/zap-baseline.yml
git add app.py .github/workflows/zap-baseline.yml
git commit -m "demo: add app without nosniff and tested ZAP workflow"
git push -u origin demo/reproduce-header
```

Open a PR from the practice branch into `main`. Wait for the first run to complete and save its artifact before applying the fix.

Add this method inside `DemoHandler`, at the same indentation level as `do_GET`:

```python
    def end_headers(self):
        self.send_header("X-Content-Type-Options", "nosniff")
        super().end_headers()
```

The shared `end_headers()` override also covers error responses that pass through the handler. The experiment's HTTP capture directly verifies the root-page response.

```powershell
python -m py_compile app.py
git diff -- app.py
git add app.py
git commit -m "fix: add nosniff response header"
git push
```

Push to the same branch to trigger the next run on the same new PR. Keep the workflow unchanged, download the later artifact, and compare as described in section 3. New attempts have their own PR/run IDs. Finding counts may differ; record the actual results instead of forcing 7 → 5.

### 6. Policy, troubleshooting and limitations

- ZAP Baseline discovers pages and passively checks collected traffic. It does not run the active attack phase of a full scan.
- The workflow maps rule `10021` to `FAIL`, although its ZAP risk rating is **Low**. Risk severity and job-failure policy are separate attributes.
- `-I` prevents warnings alone from failing the scan. The scanner exit code is preserved, and upload uses `if: ${{ !cancelled() }}` to retain evidence after scan failure.
- A failed job with rule `10021`, valid reports and exit code `1` is the expected before-fix outcome. App startup, image download and report-generation failures need separate investigation.
- The demo targets the team's own app on the runner. It does not cover authentication, a database or complete business workflows.
- Enforced merge blocking has not been verified. It requires a required status check through branch protection or a ruleset, including review of bypass permissions.

[Tested workflow](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/f6b061717f6e0ec7324c63daae603f080896b93e/.github/workflows/zap-baseline.yml) · [Before app](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/f6b061717f6e0ec7324c63daae603f080896b93e/app.py) · [After app](https://github.com/phucvh2410793/zap-baseline-cicd-demo/blob/699c2cc9fb4796461bca47feabd28779e686e415/app.py)

## Tài liệu tham khảo / References

- [OWASP DAST tools](https://devguide.owasp.org/en/06-verification/02-tools/01-dast/)
- [ZAP Baseline Scan and exit codes](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP alert 10021](https://www.zaproxy.org/docs/alerts/10021/)
- [MDN: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)
- [GitHub workflow artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data)
- [GitHub protected branches and required status checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
