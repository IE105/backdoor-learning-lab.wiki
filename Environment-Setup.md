## Trước khi bắt đầu

| Công cụ | Dùng để làm gì? | Khi nào cần? |
| --- | --- | --- |
| Git | Đồng bộ và truy vết mã nguồn, cấu hình | Ngay khi làm việc nhóm |
| Python | Chạy pipeline xử lý dữ liệu, huấn luyện và đánh giá | Trước khi viết code ML |
| `venv` | Tách thư viện dự án khỏi Python hệ thống | Khi bắt đầu Python |
| `pip` | Cài và quản lý thư viện | Khi setup dependencies |
| PyTorch / torchvision | Huấn luyện mô hình và xử lý ảnh | Trước E0 |
| Các thư viện phân tích | Tổng hợp số liệu, biểu đồ, kiểm thử | Theo nhu cầu |

Yêu cầu ban đầu: có quyền truy cập repository `backdoor-learning-lab`, kết nối Internet để cài package, và một phiên bản Python tương thích với bộ thư viện được nhóm thống nhất. **Không bắt buộc cài riêng Python 3.11 nếu máy đã có phiên bản phù hợp.**

> Trong các lệnh bên dưới, thay `OWNER` bằng tài khoản hoặc tổ chức sở hữu GitHub repository. Với repo private, hãy xác thực GitHub bằng credential manager hoặc SSH phù hợp; không sử dụng mật khẩu tài khoản GitHub làm mật khẩu Git HTTPS.

---
# Environment Setup

**Backdoor Learning Lab · Developer & Experimental Environment Guide**

Tài liệu này giúp thành viên thiết lập môi trường cho các thí nghiệm **Clean Baseline → Backdoor Attack → Defense → Evaluation**. Không cần cài mọi thứ ngay trong giai đoạn Literature Review; hãy chuẩn bị môi trường trước khi bắt đầu triển khai E0.

## Bạn đang dùng hệ điều hành nào?

**Chọn một hướng dẫn bên dưới.** Liên kết sẽ đưa bạn thẳng đến các lệnh phù hợp; không cần làm cả bốn phiên bản.

| Hệ điều hành | Bắt đầu |
| --- | --- |
| **Windows** — PowerShell | **[Hướng dẫn Windows](#windows-powershell)** |
| **Ubuntu / Debian** | **[Hướng dẫn Ubuntu–Debian](#ubuntu-debian)** |
| **Fedora** | **[Hướng dẫn Fedora](#fedora)** |
| **Arch Linux** | **[Hướng dẫn Arch Linux](#arch-linux)** |

Nếu sử dụng bản phân phối Linux khác, hãy dùng phần tương ứng gần nhất và điều chỉnh lệnh cài package theo trình quản lý của hệ thống.

**Sau khi hoàn thành hướng dẫn hệ điều hành**, tiếp tục chọn cách chạy PyTorch: **[CPU](#pytorch-cpu)** hoặc **[NVIDIA GPU](#pytorch-nvidia-gpu)**. Các bước kiểm tra và tái lập kết quả được dùng chung cho tất cả thành viên.

---



## Windows-PowerShell

*Dành cho Windows 10/11 dùng PowerShell hoặc Windows Terminal.*

### W1. Kiểm tra Git và Python

```powershell
git --version
python --version
py --version
```

Nếu chưa có Git, cài từ [Git for Windows](https://git-scm.com/download/win) hoặc dùng:

```powershell
winget install --id Git.Git -e
```

Nếu chưa có Python, cài qua [Python for Windows](https://www.python.org/downloads/windows/). Mở lại PowerShell sau khi cài rồi kiểm tra lại. Nếu `python` không hoạt động nhưng `py` hoạt động, có thể dùng `py` thay cho `python` khi tạo môi trường.

### W2. Clone repository và tạo môi trường riêng

```powershell
git clone https://github.com/OWNER/backdoor-learning-lab.git
cd backdoor-learning-lab

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Nếu lệnh `python -m venv .venv` không nhận Python, thử `py -m venv .venv`.

**Nếu PowerShell chặn `Activate.ps1`:** Không cần đổi execution policy của toàn máy. Có thể gọi trực tiếp Python trong venv mà không kích hoạt:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

Với cách này, ở những lệnh tiếp theo hãy thay `python` bằng `.\.venv\Scripts\python.exe`.

### W3. Xác nhận đúng Python của dự án

```powershell
(Get-Command python).Source
```

Nếu đã kích hoạt venv, đường dẫn phải nằm trong `backdoor-learning-lab\.venv\Scripts\python.exe`.

**Tiếp theo:** [Cài PyTorch CPU](#pytorch-cpu) · [Cài PyTorch NVIDIA GPU](#pytorch-nvidia-gpu)

[↑ Chọn lại hệ điều hành](#bạn-đang-dùng-hệ-điều-hành-nào)

---

## Ubuntu-Debian

*Dành cho Ubuntu, Debian và các bản phân phối tương thích APT.*

### U1. Cài Git, Python, pip và venv nếu còn thiếu

```bash
git --version
python3 --version

sudo apt update
sudo apt install -y git python3 python3-pip python3-venv
```

Nếu các công cụ đã có và hoạt động, không cần cài lại. Gói `python3-venv` giúp tạo môi trường ảo trên các bản phân phối dùng APT.

### U2. Clone repository và tạo môi trường riêng

```bash
git clone https://github.com/OWNER/backdoor-learning-lab.git
cd backdoor-learning-lab

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### U3. Xác nhận đúng Python của dự án

```bash
command -v python
```

Kết quả nên trỏ về `.../backdoor-learning-lab/.venv/bin/python`.

**Tiếp theo:** [Cài PyTorch CPU](#pytorch-cpu) · [Cài PyTorch NVIDIA GPU](#pytorch-nvidia-gpu)

[↑ Chọn lại hệ điều hành](#bạn-đang-dùng-hệ-điều-hành-nào)

---

## Fedora

*Dành cho Fedora và các môi trường Linux sử dụng DNF tương thích.*

### F1. Cài Git, Python và pip nếu còn thiếu

```bash
git --version
python3 --version

sudo dnf install git python3 python3-pip
```

Fedora thường đã có Python. Không nên cài packages của dự án trực tiếp vào Python hệ thống.

### F2. Clone repository và tạo môi trường riêng

```bash
git clone https://github.com/OWNER/backdoor-learning-lab.git
cd backdoor-learning-lab

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### F3. Xác nhận đúng Python của dự án

```bash
command -v python
```

Kết quả nên trỏ về `.../backdoor-learning-lab/.venv/bin/python`.

**Tiếp theo:** [Cài PyTorch CPU](#pytorch-cpu) · [Cài PyTorch NVIDIA GPU](#pytorch-nvidia-gpu)

[↑ Chọn lại hệ điều hành](#bạn-đang-dùng-hệ-điều-hành-nào)

---

## Arch-Linux

*Dành cho Arch Linux và các bản phân phối tương thích pacman.*

### A1. Cài Git, Python và pip nếu còn thiếu

```bash
git --version
python --version

sudo pacman -S --needed git python python-pip
```

### A2. Clone repository và tạo môi trường riêng

```bash
git clone https://github.com/OWNER/backdoor-learning-lab.git
cd backdoor-learning-lab

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### A3. Xác nhận đúng Python của dự án

```bash
command -v python
```

Kết quả nên trỏ về `.../backdoor-learning-lab/.venv/bin/python`.

**Tiếp theo:** [Cài PyTorch CPU](#pytorch-cpu) · [Cài PyTorch NVIDIA GPU](#pytorch-nvidia-gpu)

[↑ Chọn lại hệ điều hành](#bạn-đang-dùng-hệ-điều-hành-nào)

---

## Chọn nền tảng tính toán cho PyTorch

Bạn muốn chạy mô hình bằng gì?

| Phương án | Phù hợp khi | Hướng dẫn |
| --- | --- | --- |
| **CPU** | Kiểm tra cài đặt, thử pipeline hoặc chưa có NVIDIA GPU phù hợp | [Cài CPU](#pytorch-cpu) |
| **NVIDIA GPU** | Cần tăng tốc huấn luyện và đã có driver tương thích | [Cài GPU](#pytorch-nvidia-gpu) |

**Chỉ chọn một phương án ban đầu.** Khi đã khóa cấu hình cho thí nghiệm chính thức, cần cố định phiên bản thư viện và ghi lại cách cài tương ứng.

## PyTorch-CPU

Cài phiên bản CPU trong môi trường ảo đã tạo. Lệnh dưới đây dùng được trong **Linux Terminal và Windows PowerShell** vì viết trên một dòng:

```text
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

`torch` cung cấp tensor, tự động tính gradient và công cụ huấn luyện. `torchvision` cung cấp dữ liệu, image transforms và một số mô hình Computer Vision.

**Tiếp theo:** [Cài thư viện hỗ trợ](#cài-thư-viện-hỗ-trợ)

## PyTorch-NVIDIA-GPU

Trước tiên kiểm tra driver NVIDIA trong Terminal hoặc PowerShell:

```text
nvidia-smi
```

Nếu không nhận lệnh, cần kiểm tra driver trước; chưa thể kết luận máy không có GPU. Không tự thay đổi driver nếu hệ thống hiện chưa ổn định.

Mở **[PyTorch — Start Locally](https://pytorch.org/get-started/locally/)**, chọn OS tương ứng, `Pip`, `Python` và CUDA tương thích phần cứng/driver, rồi chạy **lệnh do trang chính thức cung cấp** trong `.venv`.

Không chép tùy tiện URL wheel CUDA từ máy khác. Thông thường không cần cài toàn bộ CUDA Toolkit hệ thống để dùng PyTorch wheel dựng sẵn, nhưng cần driver NVIDIA phù hợp.

**Tiếp theo:** [Cài thư viện hỗ trợ](#cài-thư-viện-hỗ-trợ)

---

## Cài thư viện hỗ trợ

Sau khi cài PyTorch, chạy **trên Linux hoặc PowerShell** (môi trường ảo đang hoạt động):

```text
python -m pip install numpy pandas matplotlib scikit-learn pyyaml tqdm pytest
```

| Package | Vai trò |
| --- | --- |
| `numpy` | Tính toán trên mảng |
| `pandas` | Tổng hợp bảng kết quả |
| `matplotlib` | Vẽ biểu đồ loss, ACC, ASR |
| `scikit-learn` | Hàm hỗ trợ đánh giá và phân tích |
| `pyyaml` | Đọc cấu hình YAML |
| `tqdm` | Hiển thị tiến độ xử lý và huấn luyện |
| `pytest` | Viết và chạy kiểm thử |

Notebook là lựa chọn, không bắt buộc: `python -m pip install jupyter`. Chưa cần cài tất cả thư viện cho attack/defense nếu nhóm chưa chọn phương pháp.

## Kiểm tra cài đặt

Chạy trong môi trường ảo (Linux Terminal hoặc PowerShell):

```text
python -c "import torch, torchvision; x = torch.randn(4, 3); y = x @ x.T; print('torch:', torch.__version__); print('torchvision:', torchvision.__version__); print('shape:', tuple(y.shape)); print('device:', y.device); print('CUDA available:', torch.cuda.is_available())"
```

**Kết quả đạt:** không báo lỗi import, có phiên bản thư viện và `shape: (4, 4)`. `CUDA available: False` là bình thường nếu chọn bản CPU. Đây chỉ là *smoke test*, chưa chứng minh mô hình được huấn luyện đúng.

### Chọn interpreter trong VS Code

1. Mở thư mục `backdoor-learning-lab`.
2. Cài extension **Python** của Microsoft nếu chưa có.
3. Mở Command Palette → **Python: Select Interpreter**.
4. Chọn `.venv/bin/python` trên Linux hoặc `.venv\Scripts\python.exe` trên Windows.

Làm vậy để VS Code dùng đúng môi trường đã cài package.

## Đồng bộ môi trường trong nhóm

Khi nhóm đã xác minh và quyết định phiên bản baseline, lưu lại dependencies:

```text
python -m pip freeze > requirements.txt
```

Commit file sau khi review:

```text
git add requirements.txt
git commit -m "chore: record experiment dependencies"
git push
```

Máy khác có thể tạo lại `.venv` và cài từ danh sách:

```text
python -m pip install -r requirements.txt
```

**Lưu ý về Windows ↔ Linux:** `requirements.txt` từ một máy không bảo đảm mọi wheel đều tương thích trên máy khác, đặc biệt khi PyTorch dùng CPU hoặc CUDA wheel khác nhau. Nhóm cần ghi rõ phiên bản Python, PyTorch, nền tảng, GPU/driver và nguồn cài PyTorch trong repo. Không ghi đè `requirements.txt` đã khóa chỉ vì `pip freeze` trên máy cá nhân cho kết quả khác.

Nên thêm vào `.gitignore` của main repository:

```gitignore
.venv/
__pycache__/
.pytest_cache/
.ipynb_checkpoints/
.env
/data/
/outputs/
```

`.venv` là môi trường cục bộ; **không copy nó giữa Windows và Linux**. Tránh commit dữ liệu thô, checkpoints lớn, logs tạm và secrets. Dùng Git để lưu mã nguồn, configs và kết quả tổng hợp phù hợp.

## Ghi nhận điều kiện chạy thí nghiệm E0–E3

Mỗi lần chạy chính thức cần ghi lại tối thiểu:

- Git commit, run ID và thời điểm chạy.
- OS, Python/PyTorch/torchvision versions, CPU/GPU, driver và CUDA wheel nếu có.
- Dataset/version/splits, preprocessing, model và checkpoint đầu vào.
- Random seed, optimizer, learning rate, batch size, epochs.
- Thông số attack (trigger, target class, poisoning ratio) và defense.
- ACC, ASR, logs và đường dẫn artifact liên quan.

Các thông tin này giúp truy vết số liệu trong báo cáo. Cùng seed và phiên bản chưa chắc bảo đảm kết quả giống hệt giữa các GPU, môi trường và phép toán không tất định.

## Lỗi thường gặp

| Vấn đề | Cách xử lý |
| --- | --- |
| Windows không nhận `python` hoặc `py` | Kiểm tra cài đặt, mở lại PowerShell, PATH/App Execution Aliases |
| PowerShell chặn `Activate.ps1` | Gọi trực tiếp `.\.venv\Scripts\python.exe` như hướng dẫn Windows |
| Linux báo thiếu module `venv` | Cài gói venv tương ứng của bản phân phối |
| `No module named torch` | Kiểm tra đúng venv/interpreter và `python -m pip show torch` |
| `torch.cuda.is_available()` là `False` | Bình thường với CPU wheel; nếu dùng GPU, kiểm tra driver và wheel |
| VS Code không nhận packages | Chọn lại Python interpreter trong `.venv` |
| Hai máy có số liệu khác nhau | Kiểm tra dataset split, seed, config, versions, phần cứng |

## Tài liệu chính thức

- [PyTorch — Start Locally](https://pytorch.org/get-started/locally/)
- [Python — Virtual Environments](https://docs.python.org/3/library/venv.html)
- [Python — Using Python on Windows](https://docs.python.org/3/using/windows.html)
- [PyTorch — Reproducibility](https://docs.pytorch.org/docs/stable/notes/randomness.html)
- [Git for Windows](https://git-scm.com/download/win)
