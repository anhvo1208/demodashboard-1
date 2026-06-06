# HR Dashboard – TechBank Vietnam

Dashboard phân tích nhân sự tương tác, build bằng HTML thuần — không cần server, không cần cài đặt.

## 🚀 Deploy lên GitHub Pages

### Bước 1: Tạo repository
1. Vào [github.com](https://github.com) → **New repository**
2. Đặt tên repo (ví dụ: `hr-dashboard-techbank`)
3. Chọn **Public**
4. Nhấn **Create repository**

### Bước 2: Upload file
1. Trong repo vừa tạo, nhấn **Add file → Upload files**
2. Upload 2 file: `index.html` và `README.md`
3. Nhấn **Commit changes**

### Bước 3: Bật GitHub Pages
1. Vào tab **Settings** của repo
2. Chọn **Pages** (menu bên trái)
3. Mục **Source** → chọn **Deploy from a branch**
4. Branch: **main** / Folder: **/ (root)**
5. Nhấn **Save**

### Bước 4: Truy cập dashboard
Sau 1–2 phút, dashboard sẽ live tại:
```
https://<your-username>.github.io/<repo-name>/
```

---

## 📊 Tính năng

| Tính năng | Mô tả |
|---|---|
| Upload dữ liệu | Tải file `.xlsx` mới bất kỳ lúc nào |
| Date range | Lọc theo kỳ báo cáo tùy chỉnh |
| Filter | Phòng ban / Giới tính / Cấp bậc |
| KPI Cards | Active, Gender %, Turnover, New Hires, Leavers, Engagement |
| Charts | 5 biểu đồ tương tác (Bar, Horizontal Bar, Donut) |
| Key Insights | Tự động phân tích theo filter hiện tại |

## 📁 Cấu trúc dữ liệu (Dataset.xlsx)

File Excel cần có các cột sau:

| Cột | Mô tả |
|---|---|
| `Status` | "Active" hoặc "Left" |
| `Gender` | "Male" hoặc "Female" |
| `Age` | Số tuổi |
| `DepartmentName` | Tên phòng ban |
| `JobLevel` | 1–6 (Junior → Director) |
| `HireDate` | Ngày vào (Excel serial) |
| `TerminationDate` | Ngày nghỉ (Excel serial, để trống nếu còn làm) |
| `Leavers_Period` | 1 = nghỉ trong kỳ |
| `NewHire_Period` | 1 = tuyển trong kỳ |
| `Status_Start` | 1 = đang làm đầu kỳ |
| `Status_End` | 1 = đang làm cuối kỳ |
| `EngagementScore_Q32025` | Điểm gắn kết (1–5) |
| `TerminationReason_Group` | "Voluntary" / "Involuntary" |
| `TerminationReason` | Lý do nghỉ cụ thể |
| `VoluntaryFlag` | 1 = tự nguyện |

## 🛠 Tech Stack

- **Chart.js 4.4** — biểu đồ
- **SheetJS (xlsx)** — đọc file Excel
- **Google Fonts** — DM Sans + DM Mono
- Không framework, không build step, không server

---

*Built for TechBank Vietnam HR Analytics Training Program*
