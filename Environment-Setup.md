
## 1. Mục tiêu và vai trò công cụ

| Công cụ | Vai trò | Khi cần |
| --- | --- | --- |
| Git | Clone, đồng bộ, review và truy vết code/config | Ngay khi bắt đầu nhóm |
| Python | Chạy chương trình xử lý dữ liệu và huấn luyện mô hình | Trước khi viết pipeline |
| `venv` | Cô lập packages của dự án, tránh ảnh hưởng Python hệ thống | Khi bắt đầu Python |
| `pip` | Cài và quản lý packages trong môi trường ảo | Khi cài dependencies |
| PyTorch / torchvision | Tensor, deep learning, phân loại ảnh | Trước E0 — Clean Baseline |
| NumPy / pandas / Matplotlib | Xử lý dữ liệu, kết quả và biểu đồ | Theo nhu cầu |
| pytest | Kiểm tra các thành phần code | Khi có tests |
| NVIDIA/CUDA | Tăng tốc huấn luyện nếu có GPU và driver phù hợp | Tùy chọn |

Sau setup, thành viên cần clone được repository, import được `torch`/`torchvision`, biết đang chạy CPU hay GPU và biết cách tái tạo môi trường theo cấu hình chung. **Smoke test thành công không có nghĩa đã huấn luyện hoặc đánh giá backdoor thành công.**

## 2. Tải repository về máy

### 2.1. Linux (Terminal)

Kiểm tra Git:

```bash
git --version
```

Nếu chưa có Git, dùng **một** lệnh phù hợp với bản phân phối:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install git

# Fedora / RHEL (đã cấu hình dnf)
sudo dnf install git

# Arch Linux
sudo pacman -S git
```

### 2.2. Windows (PowerShell)

Mở **Windows Terminal → PowerShell**, kiểm tra:

```powershell
git --version
```

Nếu chưa có Git, cài từ [Git for Windows](https://git-scm.com/download/win) hoặc dùng `winget` nếu khả dụng:

```powershell
winget install --id Git.Git -e
```

Sau khi cài Git, đóng và mở lại PowerShell rồi kiểm tra `git --version`.

### 2.3. Clone repository (cả Linux và Windows)

Chọn thư mục làm việc, sau đó chạy trong Terminal hoặc PowerShell:

```bash
git clone https://github.com/OWNER/backdoor-learning-lab.git
cd backdoor-learning-lab
```

Thay `OWNER` bằng tài khoản hoặc tổ chức GitHub. Nếu repository ở chế độ private, hãy đăng nhập bằng phương thức được GitHub hỗ trợ (ví dụ Git Credential Manager hoặc SSH); GitHub không chấp nhận mật khẩu tài khoản cho Git qua HTTPS.

**Vì sao cần Git?** Nhóm cùng làm trên một nguồn code có lịch sử thay đổi. Git không tự lưu lại đầy đủ điều kiện thực nghiệm; việc đó còn cần config, run ID và logs.

## 3. Python và Virtual Environment

### 3.1. Linux: kiểm tra Python

```bash
python3 --version
python3 -m pip --version
```

Nếu thiếu Python, pip hoặc module `venv`, cài gói tương ứng với **bản phân phối đang sử dụng**:

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install python3 python3-pip python3-venv

# Fedora / RHEL (đã cấu hình dnf)
sudo dnf install python3 python3-pip

# Arch Linux
sudo pacman -S python python-pip
```

Trên một số bản phân phối, package `venv` hoặc tên trình thông dịch có thể khác; nếu `python3 -m venv` báo thiếu module, dùng trình quản lý gói của bản phân phối để cài phần còn thiếu.

Tại thư mục gốc `backdoor-learning-lab`, tạo và kích hoạt môi trường:

```bash
python3 -m venv .venv
source .venv/bin/activate
python --version
command -v python
```

Đường dẫn từ `command -v python` nên trỏ đến `.../backdoor-learning-lab/.venv/bin/python`.

### 3.2. Windows: kiểm tra hoặc cài Python

Trong **PowerShell**:

```powershell
python --version
py --version
```

Nếu chưa có Python, cài từ [Python for Windows](https://www.python.org/downloads/windows/) (Python Install Manager) rồi mở lại PowerShell. Trên Windows, Python **không được cài sẵn mặc định**. Nếu đã có phiên bản tương thích với PyTorch và các thư viện dự án, **không cần cài thêm Python 3.11**.

Kiểm tra pip:

```powershell
python -m pip --version
```

Tại thư mục gốc repo, tạo môi trường:

```powershell
python -m venv .venv
```

Kích hoạt bằng PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python --version
(Get-Command python).Source
```

Sau khi kích hoạt, đường dẫn Python phải nằm trong `backdoor-learning-lab\.venv\Scripts\python.exe`.

**Nếu PowerShell chặn `Activate.ps1`:** Không cần thay đổi chính sách bảo mật của máy. Có thể bỏ qua bước kích hoạt và gọi trực tiếp Python trong môi trường:

```powershell
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe --version
```

Đối với các lệnh cài đặt/chạy Python ở những bước sau, thay `python` bằng `.\.venv\Scripts\python.exe` nếu chọn cách không kích hoạt. Tài liệu Python cũng mô tả tùy chọn điều chỉnh execution policy cho tài khoản, nhưng **không bắt buộc** để dùng `venv`.

Nếu dùng **Command Prompt (cmd)** thay PowerShell, lệnh kích hoạt tại thư mục gốc repo là `.venv\Scripts\activate.bat`.

### 3.3. Vì sao cần `venv`?

- Mỗi dự án có bộ package riêng, tránh xung đột phiên bản.
- Không cài package trực tiếp vào Python hệ thống.
- Khi đổi máy, tạo lại `.venv` từ dependencies thay vì copy thư mục môi trường.

**Lưu ý:** Không commit `.venv/`. Linux dùng `.venv/bin/`, còn Windows dùng `.venv\Scripts\`; không copy một `.venv` giữa hai hệ điều hành.

### 3.4. Cập nhật pip (cả Linux và Windows, trong venv)

```bash
python -m pip install --upgrade pip
```

`pip` là công cụ cài package; nâng cấp pip không đồng nghĩa nâng cấp Python. Nếu Windows không kích hoạt venv, dùng đường dẫn `.\.venv\Scripts\python.exe` như phần trên.

## 4. Cài PyTorch: chọn CPU hoặc NVIDIA GPU

**Chỉ chọn một phương án ban đầu.** Cài CPU để kiểm tra tính hoạt động trước là lựa chọn đơn giản; GPU hữu ích cho huấn luyện nhưng không bắt buộc để setup.

### 4.1. CPU — Linux (Terminal)

```bash
python -m pip install torch torchvision \
  --index-url https://download.pytorch.org/whl/cpu
```

### 4.2. CPU — Windows (PowerShell)

> PowerShell **không** dùng dấu `\` ở cuối dòng để nối lệnh như Bash; hãy dùng một dòng:

```powershell
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

Các lệnh này cài `torch` (tensor, autograd, huấn luyện) và `torchvision` (dataset, image transforms, model). Khi nhóm khóa phiên bản thí nghiệm, cần cài **phiên bản được chỉ định**, thay vì tự động lấy bản mới nhất.

### 4.3. NVIDIA GPU — áp dụng cho cả hai OS

Kiểm tra GPU và driver:

```text
nvidia-smi
```

Chạy lệnh trên trong Terminal hoặc PowerShell. Nếu báo không tìm thấy lệnh, chưa thể kết luận máy không có NVIDIA GPU; có thể chưa cài hoặc driver chưa hoạt động.

Truy cập [PyTorch — Start Locally](https://pytorch.org/get-started/locally/), chọn:

| Trường | Linux | Windows |
| --- | --- | --- |
| OS | Linux | Windows |
| Package | Pip | Pip |
| Language | Python | Python |
| Compute Platform | CUDA tương thích driver/GPU | CUDA tương thích driver/GPU |

Sau đó chạy **lệnh được trang chính thức cung cấp** trong `.venv`. Không tự chọn một CUDA index bất kỳ và không cài wheel CPU/CUDA chồng lên nhau mà không kiểm soát phiên bản.

**Vì sao không bắt buộc CUDA?** CUDA giúp tăng tốc khi có NVIDIA GPU tương thích, nhưng tính khả thi ban đầu có thể kiểm tra bằng CPU. Các thí nghiệm nặng có thể chạy trên máy GPU khác hoặc dịch vụ cloud. Không nhất thiết phải cài toàn bộ CUDA Toolkit hệ thống để dùng PyTorch wheel dựng sẵn; cần driver tương thích theo hướng dẫn chính thức.

## 5. Cài thư viện hỗ trợ

**Linux (Bash):**

```bash
python -m pip install numpy pandas matplotlib \
  scikit-learn pyyaml tqdm pytest
```

**Windows (PowerShell):**

```powershell
python -m pip install numpy pandas matplotlib scikit-learn pyyaml tqdm pytest
```

| Package | Vai trò trong nghiên cứu |
| --- | --- |
| `numpy` | Tính toán trên mảng |
| `pandas` | Tổng hợp bảng kết quả |
| `matplotlib` | Vẽ biểu đồ loss, ACC, ASR |
| `scikit-learn` | Tiện ích phân tích và đo lường |
| `pyyaml` | Đọc file cấu hình YAML |
| `tqdm` | Hiển thị tiến độ huấn luyện |
| `pytest` | Viết và chạy unit tests |

Nếu cần notebook, cài thêm `python -m pip install jupyter`; không bắt buộc trong giai đoạn đầu. Chưa cần cài mọi thư viện attack/defense khi nhóm chưa chốt phương pháp.

## 6. Kiểm tra môi trường

### 6.1. Smoke test — cùng một lệnh trên Linux và Windows

```bash
python -c "import torch, torchvision; x = torch.randn(4, 3); y = x @ x.T; print('torch:', torch.__version__); print('torchvision:', torchvision.__version__); print('shape:', tuple(y.shape)); print('device:', y.device); print('CUDA available:', torch.cuda.is_available())"
```

**Đạt:** không báo lỗi import, in được phiên bản, `shape: (4, 4)` và device. `CUDA available: False` là **bình thường khi dùng bản CPU**.

**Chưa đạt nghĩa gì?** Lệnh này chỉ xác nhận cài đặt cơ bản. Nó không chứng minh model huấn luyện đúng hoặc kết quả backdoor tái lập được.

### 6.2. Chọn môi trường Python trong VS Code

1. Mở thư mục `backdoor-learning-lab` trong VS Code.
2. Cài extension **Python** của Microsoft (nếu chưa có).
3. Mở Command Palette → **Python: Select Interpreter**.
4. Chọn đường dẫn theo OS:
   - Linux: `.venv/bin/python`
   - Windows: `.venv\Scripts\python.exe`

**Tại sao cần?** Tránh tình trạng Terminal cài thư viện vào `.venv` nhưng VS Code lại chạy một Python khác rồi báo `ModuleNotFoundError`.

## 7. Chia sẻ và cố định dependencies

Khi nhóm đã kiểm tra stack và chuẩn bị khóa baseline:

```bash
python -m pip freeze > requirements.txt
```

Commit file cùng cấu hình liên quan:

```bash
git add requirements.txt
git commit -m "chore: record experiment dependencies"
git push
```

Trên máy khác, tạo `.venv` rồi cài:

```bash
python -m pip install -r requirements.txt
```

**Quan trọng:** File `requirements.txt` được xuất từ một hệ điều hành **không bảo đảm** cài nguyên vẹn trên hệ điều hành khác, nhất là với packages phụ thuộc OS, CUDA/CPU wheels. Nhóm phải thống nhất những phiên bản tương thích và ghi rõ trong repo: Python version, OS, nguồn PyTorch wheel, GPU/driver và các bước cài đặc thù. Không tự ghi đè `requirements.txt` chung bằng `pip freeze` từ máy cá nhân khi đã khóa.

### `.gitignore` trong main repository

```gitignore
.venv/
__pycache__/
.pytest_cache/
.ipynb_checkpoints/
.env
/data/
/outputs/
```

Giữ mã nguồn, configs và kết quả tổng hợp có ý nghĩa trong Git; dataset thô, checkpoint lớn và log tạm cần quản lý riêng. **Không** commit `.env` chứa secrets.

## 8. Ghi nhận cho từng lần chạy E0–E3

Trước các thí nghiệm chính thức, ghi lại ít nhất:

- Git commit, run ID, timestamp và người chạy.
- OS, Python/PyTorch/torchvision versions; CPU/GPU, driver và CUDA wheel nếu liên quan.
- Dataset/version/splits, preprocessing, model và checkpoint đầu vào.
- Seed, optimizer, learning rate, batch size, epochs và các config khác.
- Attack: trigger, target label, poisoning ratio và quy tắc đánh giá.
- Defense: dữ liệu được phép sử dụng, thiết lập và điều kiện so sánh.
- ACC, ASR, các phép đo khác, đường dẫn logs và artifact.

**Lý do:** Nhóm phải truy vết được các số liệu trong báo cáo về đúng lần chạy và cấu hình. Cùng seed/version vẫn có thể có chênh lệch vì thiết bị hoặc phép tính không tất định.

## 9. Lỗi thường gặp

| Hiện tượng | Hướng xử lý |
| --- | --- |
| Linux: `python3: command not found` | Cài Python bằng `apt`, `dnf`, `pacman` hoặc trình quản lý gói tương ứng |
| Windows: `python`/`py` không nhận | Cài Python từ trang chính thức, mở lại PowerShell; kiểm tra PATH/App Execution Aliases nếu cần |
| Windows: `Activate.ps1 cannot be loaded` | Dùng trực tiếp `.\.venv\Scripts\python.exe`; không bắt buộc bật script execution |
| `No module named torch` | Kiểm tra interpreter/venv; `python -m pip show torch` |
| Windows chạy lệnh Bash có `\` và lỗi | Chạy bản PowerShell một dòng tương ứng |
| VS Code báo thiếu package | Chọn đúng interpreter `.venv/bin/python` hoặc `.venv\Scripts\python.exe` |
| `torch.cuda.is_available() == False` | Bình thường nếu cài CPU wheel; nếu mong CUDA, kiểm tra driver, wheel và `nvidia-smi` |
| Hai máy cho số liệu khác | Kiểm tra split, seed, versions, config, GPU và các phép toán không tất định |


---

## Tài liệu tham khảo chính thức

- [PyTorch — Start Locally](https://pytorch.org/get-started/locally/)
- [Python — Using Python on Windows](https://docs.python.org/3/using/windows.html)
- [Python — venv](https://docs.python.org/3/library/venv.html)
- [PyTorch — Reproducibility](https://docs.pytorch.org/docs/stable/notes/randomness.html)
- [Git for Windows](https://git-scm.com/download/win)
