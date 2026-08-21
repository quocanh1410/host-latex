# Hướng dẫn self-host Overleaf (LaTeX) trên Ubuntu/Debian

Hướng dẫn dành cho **dùng cá nhân**, truy cập qua SSH tunnel từ máy Windows. Tất cả các bước và lỗi thực tế đã được kiểm chứng.

> **Lưu ý tên gọi:** Overleaf bản mã nguồn mở tên là **Community Edition**, nhưng trong container/image vẫn mang tên cũ **sharelatex**. Đừng bối rối khi thấy chữ "sharelatex".

---

## Yêu cầu trước khi bắt đầu

- Máy Ubuntu/Debian (hoặc bản phái sinh).
- Quyền `sudo`.
- Dung lượng đĩa trống: **25–30 GB** (Docker image + TeX Live đầy đủ).
- RAM: **4 GB** khuyến nghị, tối thiểu 2 GB.
- CPU: **2 nhân** trở lên (tốc độ đơn nhân càng cao thì biên dịch càng nhanh).
- Kết nối Internet để tải lần đầu.

---

## Bước 1 — Cài Docker

### 1.1. Gỡ phiên bản Docker cũ (nếu có)

```bash
sudo apt remove docker docker-engine docker.io containerd runc 2>/dev/null
```

### 1.2. Cài Docker bằng script chính thức

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Script tự thêm repo chính thức và cài **Docker Engine + Docker Compose plugin**.

### 1.3. Cho phép chạy Docker không cần `sudo`

```bash
sudo usermod -aG docker $USER
```

> **Quan trọng:** Sau lệnh này phải **đăng xuất rồi đăng nhập lại** để quyền có hiệu lực. Hoặc chạy tạm `newgrp docker` trong terminal hiện tại.

### 1.4. Kiểm tra Docker

```bash
docker run hello-world
docker compose version
```

- Lệnh 1 phải in ra "Hello from Docker!".
- Lệnh 2 phải in ra phiên bản (ví dụ `Docker Compose version v2.x.x`).

Nếu báo lỗi `permission denied` → chưa đăng nhập lại sau bước 1.3.

---

## Bước 2 — Tải Overleaf Toolkit

```bash
cd ~
git clone https://github.com/overleaf/toolkit.git ./overleaf-toolkit
cd overleaf-toolkit
```

> **Lưu ý:** Từ giờ **mọi lệnh `bin/...` đều phải chạy bên trong thư mục `overleaf-toolkit`**. Nếu đang ở thư mục khác, `cd ~/overleaf-toolkit` trước.

---

## Bước 3 — Khởi tạo cấu hình

```bash
bin/init
```

Tạo thư mục `config/` với 3 file:
- `config/overleaf.rc` — cấu hình chính (cổng, tính năng).
- `config/variables.env` — biến môi trường.
- `config/version` — phiên bản Overleaf sẽ chạy (ví dụ `6.1.2`).

Dùng cá nhân thì **không cần sửa gì cả**.

---

## Bước 4 — Kiểm tra môi trường

```bash
bin/doctor
```

- Mọi dependency phải hiện `status: present`.
- Dòng cảnh báo `SIBLING_CONTAINERS_ENABLED=false` là **bình thường** với bản Community — bỏ qua.
- Để tắt cảnh báo này cho gọn, thêm dòng sau vào `config/overleaf.rc`:
  ```
  SIBLING_CONTAINERS_ENABLED=false
  ```

---

## Bước 5 — Khởi động Overleaf

```bash
bin/up
```

Lần đầu Docker tải image `mongo`, `redis`, `sharelatex/sharelatex` — mất vài đến vài chục phút tùy mạng.

Khi log ổn định (không còn lỗi đỏ), Overleaf đã chạy. Nhấn `Ctrl+C` để thoát log (Overleaf vẫn chạy nền).

Những lần sau dùng `bin/start` để chạy ngầm luôn, không chiếm terminal.

---

## Bước 6 — Truy cập từ máy Windows qua SSH Tunnel

Vì server Linux không có trình duyệt, bạn cần tạo đường hầm SSH để truy cập từ máy Windows.

> **Lỗi hay gặp:** KHÔNG chạy lệnh tunnel trong cửa sổ đang SSH vào VM — phải mở cửa sổ **mới trên Windows**.

### Mở cửa sổ PowerShell/Terminal MỚI trên Windows

Dấu nhắc phải là `PS C:\Users\...>` (không phải `user@vm:~$`).

```powershell
ssh -L 8080:localhost:80 user@ip-cua-vm
```

Thay `user@ip-cua-vm` bằng thông tin SSH thực tế (ví dụ `qanh2@192.168.122.18`).

Nhập mật khẩu, **để yên cửa sổ này mở**. Sau đó mở trình duyệt trên Windows:

```
http://localhost:8080/launchpad     ← tạo admin lần đầu
http://localhost:8080               ← dùng bình thường
```

> **Nếu báo "Address already in use":** cổng 8080 bị ứng dụng khác chiếm. Đổi sang cổng khác: `ssh -L 8090:localhost:80 user@ip-cua-vm` rồi vào `http://localhost:8090`.

---

## Bước 7 — Tạo tài khoản admin

Vào `http://localhost:8080/launchpad`:
1. Nhập email (email thật hoặc giả đều được, ví dụ `admin@local.test`).
2. Đặt mật khẩu.
3. Nhấn tạo tài khoản.

> **Lưu ý:** Bản Community Edition mặc định không gửi email (SMTP chưa cấu hình), nên chức năng "quên mật khẩu" không hoạt động. Hãy **nhớ kỹ mật khẩu** hoặc lưu vào trình quản lý mật khẩu.

Đăng nhập tại `http://localhost:8080`, tạo project và bắt đầu viết LaTeX.

---

## Bước 8 — Cài TeX Live đầy đủ (BẮT BUỘC)

Image mặc định chỉ có TeX Live tối giản. Hầu hết tài liệu thật sẽ báo lỗi `File 'xxx.sty' not found`. Cần cài đầy đủ một lần cho xong.

### 8.1. Đổi repository sang bản lưu trữ đúng năm

> **Quan trọng:** Repository mặc định của `tlmgr` luôn trỏ về bản mới nhất (ví dụ 2026), trong khi TeX Live trong container là bản cũ hơn (ví dụ 2025). `tlmgr` sẽ từ chối cài với lỗi "Cross release updates not supported". Phải trỏ về đúng bản lưu trữ.

Kiểm tra năm TeX Live trong container:

```bash
docker exec sharelatex tlmgr --version | head -3
```

Nếu là TeX Live 2025, đổi repository:

```bash
docker exec sharelatex tlmgr option repository https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2025/tlnet-final
```

### 8.2. Cài scheme-full (chạy nền để không mất nếu rớt SSH)

> **Lỗi hay gặp:** Nếu chạy `docker exec -it sharelatex bash` rồi `tlmgr install scheme-full` thông thường, khi SSH bị rớt giữa chừng, tiến trình sẽ bị dừng và phải chạy lại. Dùng `-d` để chạy nền độc lập khỏi phiên SSH.

```bash
docker exec -d sharelatex sh -c "tlmgr install scheme-full > /tmp/tlmgr.log 2>&1"
```

Theo dõi tiến độ bất kỳ lúc nào:

```bash
docker exec sharelatex tail -20 /tmp/tlmgr.log
```

Kiểm tra đã xong chưa (xong khi số gói đạt ~4800+):

```bash
docker exec sharelatex tlmgr list --only-installed | wc -l
```

Kiểm tra tiến trình còn sống không:

```bash
docker exec sharelatex ps aux | grep tlmgr
```

Quá trình cài mất khoảng **30–60 phút** tùy mạng và máy. Cứ để chạy, không cần giữ terminal.

### 8.3. Sau khi cài xong — đóng băng vào image

> **Quan trọng:** Gói cài bằng `tlmgr` chỉ nằm trong lớp tạm của container. Nếu không commit, tắt/bật container sẽ mất toàn bộ. Phải commit để gói tồn tại bền.

```bash
# Liên kết đường dẫn
docker exec sharelatex tlmgr path add

# Xem phiên bản hiện tại (ví dụ: 6.1.2)
cat ~/overleaf-toolkit/config/version

# Commit đè lên image hiện tại (thay 6.1.2 bằng version thực tế của bạn)
docker commit sharelatex sharelatex/sharelatex:6.1.2
```

> **Lưu ý:** Lệnh `docker commit` với image ~10GB sẽ chạy **rất lâu (10–30 phút)**, không có thanh tiến độ — đây là bình thường. KHÔNG nhấn Ctrl+C. Theo dõi tiến trình bằng `ps aux | grep "docker commit"` từ cửa sổ SSH khác.

> **Lỗi "invalid version":** Bản toolkit mới kiểm tra định dạng version chặt — KHÔNG được thêm đuôi như `6.1.2-with-packages`. Chỉ dùng đúng số version gốc và commit đè lên tag đó.

Sau khi commit xong, tạo lại container:

```bash
cd ~/overleaf-toolkit
bin/up -d
```

Xác nhận gói đã bền sau khi tạo lại container:

```bash
docker exec sharelatex kpsewhich fancybox.sty
# Phải in ra đường dẫn, không được trống
```

---

## Bước 9 — Mang project có sẵn vào

### Từ overleaf.com (có project đang làm dở)

1. Trên overleaf.com, mở project → **Menu** → **Download** → **Source** → tải về file `.zip`.
2. Trên Overleaf local → **New Project** → **Upload Project** → chọn file `.zip`.

### Từ file `.tex` trên máy

- Nếu có nhiều file: nén thành `.zip` → **New Project** → **Upload Project**.
- Nếu chỉ 1 file: tạo **Blank Project** → **Upload** từng file vào.

### Đổi compiler (quan trọng nếu dùng tiếng Việt)

Vào **Menu** (góc trên trái trong editor) → **Compiler** → chọn **XeLaTeX** hoặc **LuaLaTeX** nếu tài liệu dùng font Unicode / tiếng Việt.

---

## Bước 10 — Vận hành hằng ngày

Tất cả lệnh chạy trong thư mục `~/overleaf-toolkit`:

| Lệnh | Tác dụng |
|------|----------|
| `bin/start` | Chạy ngầm (không chiếm terminal) |
| `bin/stop` | Dừng Overleaf |
| `bin/up` | Chạy và xem log trực tiếp |
| `bin/logs -f` | Xem log khi đang chạy ngầm |
| `bin/doctor` | Chẩn đoán lỗi |
| `bin/upgrade` | Nâng cấp lên phiên bản Overleaf mới |

**Quy trình hằng ngày:**
1. SSH vào VM: `ssh user@ip-cua-vm` (cửa sổ 1, dùng để quản lý).
2. Tạo tunnel: `ssh -L 8080:localhost:80 user@ip-cua-vm` (cửa sổ 2, giữ mở).
3. Mở trình duyệt Windows vào `http://localhost:8080`.
4. Xong việc, đóng cửa sổ tunnel là đủ (Overleaf trên VM vẫn chạy nền).

Docker tự khởi động lại container khi VM reboot — không cần `bin/start` thủ công sau reboot.

---

## Bước 11 — Sao lưu dữ liệu

Toàn bộ project và tài khoản nằm trong thư mục `data/` của toolkit:

```bash
cd ~/overleaf-toolkit
bin/stop

# Nén thư mục data kèm ngày tháng
tar czf ~/overleaf-backup-$(date +%F).tar.gz -C ~/overleaf-toolkit data

bin/start
```

**Khôi phục:** dừng Overleaf, giải nén đè lại thư mục `data/`, rồi `bin/start`.

---

## Tùy chỉnh nâng cao (không bắt buộc)

Sửa `config/overleaf.rc`:

```bash
# Đổi cổng (nếu cổng 80 bị chiếm)
OVERLEAF_PORT=8080

# Cho phép truy cập từ mạng LAN
OVERLEAF_LISTEN_IP=0.0.0.0

# Tắt cảnh báo sibling containers
SIBLING_CONTAINERS_ENABLED=false
```

Sau khi sửa: `bin/stop && bin/start`.

---

## Xử lý sự cố thường gặp

### `permission denied` khi gõ lệnh `docker`
→ Chưa đăng xuất/đăng nhập lại sau khi thêm nhóm docker. Gõ `newgrp docker` hoặc đăng nhập lại.

### Cổng 80 bị chiếm (`port already in use`)
→ Apache/Nginx đang dùng cổng 80. Đổi cổng trong `config/overleaf.rc` hoặc tắt ứng dụng kia.

### SSH tunnel báo `Address already in use`
→ Bạn đang chạy lệnh tunnel **trong VM** thay vì trên **Windows**. Kiểm tra dấu nhắc lệnh — phải là `C:\Users\...>` không phải `user@vm:~$`.

### Vào `http://localhost:8080` thấy trắng trang / 502
→ Container đang khởi tạo. Đợi 1–2 phút rồi tải lại. Xem log bằng `bin/logs -f`.

### `File 'xxx.sty' not found` khi biên dịch
→ Thiếu gói LaTeX. Xem Bước 8. Nếu đã cài `scheme-full` nhưng vẫn báo, kiểm tra đã commit chưa.

### `tlmgr` báo "Local TeX Live (20XX) is older than remote repository (20YY)"
→ Repository mặc định đã lên version mới. Trỏ về bản lưu trữ đúng năm:
```bash
docker exec sharelatex tlmgr option repository https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/20XX/tlnet-final
```
Thay `20XX` bằng năm TeX Live của container (kiểm tra bằng `docker exec sharelatex tlmgr --version`).

### Gói cài xong nhưng mất sau khi tắt/bật lại
→ Chưa chạy `docker commit`. Làm lại Bước 8.3.

### `bin/upgrade` xong thấy thiếu gói LaTeX
→ Upgrade tạo container mới từ image gốc, mất bản custom. Làm lại Bước 8 (không cần cài lại `scheme-full` từ đầu — có thể cài `scheme-full` trên image mới rồi commit lại).

---

## Cheat sheet — Tóm tắt toàn bộ

```bash
# ===== CÀI ĐẶT LẦN ĐẦU =====

# 1. Cài Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Đăng xuất rồi đăng nhập lại

# 2. Cài Overleaf
git clone https://github.com/overleaf/toolkit.git ~/overleaf-toolkit
cd ~/overleaf-toolkit
bin/init
bin/doctor
bin/up            # đợi tải xong, Ctrl+C để thoát log

# 3. Truy cập (từ Windows, cửa sổ terminal MỚI)
ssh -L 8080:localhost:80 user@ip-cua-vm
# Mở trình duyệt: http://localhost:8080/launchpad → tạo admin

# 4. Cài TeX Live đầy đủ
docker exec sharelatex tlmgr option repository https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2025/tlnet-final
docker exec -d sharelatex sh -c "tlmgr install scheme-full > /tmp/tlmgr.log 2>&1"
# Đợi 30-60 phút, theo dõi: docker exec sharelatex tail -20 /tmp/tlmgr.log

# 5. Commit để gói không mất (sau khi scheme-full xong)
docker exec sharelatex tlmgr path add
docker commit sharelatex sharelatex/sharelatex:$(cat config/version)
bin/up -d

# ===== VẬN HÀNH HẰNG NGÀY =====
cd ~/overleaf-toolkit
bin/start         # bật ngầm
bin/stop          # tắt

# Truy cập từ Windows (mở cửa sổ terminal mới)
ssh -L 8080:localhost:80 user@ip-cua-vm
# Vào http://localhost:8080

# ===== SAO LƯU =====
bin/stop
tar czf ~/overleaf-backup-$(date +%F).tar.gz -C ~/overleaf-toolkit data
bin/start
```
