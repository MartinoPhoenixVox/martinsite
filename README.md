<p align="center">
  <img src="https://raw.githubusercontent.com/MartinoPhoenixVox/martinsite/main/assets/img/martinsite-banner.webp" alt="Martinsite Banner" width="100%" />
</p>

<p align="center">
  <strong>Không gian cá nhân pastel sakura trên GitHub Pages</strong> — nơi lưu giữ bài viết, video &amp; playlist, sách, manga, portfolio và dự án của <code>MartinoPhoenixVox</code>.
</p>

<p align="center">
  <a href="https://martinophoenixvox.github.io/martinsite/">🌸 Mở Website Martinsite</a> ·
  <a href="https://martinophoenixvox.github.io/martinsite/search/">🔎 Tìm kiếm</a> ·
  <a href="https://github.com/MartinoPhoenixVox/martinsite/actions">⚙️ Actions</a>
</p>

<div align="center">

<img src="https://raw.githubusercontent.com/MartinoPhoenixVox/martinsite/main/assets/img/logo-martinsite.webp" alt="Logo Martinsite" width="112" />

# ✿ Martinsite

**Không gian cá nhân tĩnh trên GitHub Pages** — blog, video & playlist YouTube, sách/tiểu thuyết, manga, portfolio, dự án/game và tìm kiếm đa khu vực.

[![Live Site](https://img.shields.io/badge/Website-Martinsite-e06d9b?style=for-the-badge)](https://martinophoenixvox.github.io/martinsite/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/MartinoPhoenixVox/martinsite/jekyll.yml?branch=main&style=for-the-badge&label=GitHub%20Pages)](https://github.com/MartinoPhoenixVox/martinsite/actions)

</div>

---

## 🗺️ Bản đồ khu vực

| Khu vực | Đường dẫn trên web | Thư mục / Tệp nguồn |
| :--- | :--- | :--- |
| Trang chủ | `/martinsite/` | `index.md` |
| Bài viết | `/martinsite/blog/` | `_posts/` |
| Video & Playlist | `/martinsite/videos/` | `_data/videos.yml`, `_data/playlists.yml` |
| Sách / Tiểu thuyết | `/martinsite/books/` | `_books/`, `_chapters/` |
| Manga | `/martinsite/manga/` | `_manga/`, `_manga_chapters/` |
| Portfolio | `/martinsite/portfolio/` | `_data/portfolio.yml` |
| Dự án & Game | `/martinsite/projects/` | `_projects/` |
| Tìm kiếm | `/martinsite/search/` | `search.md`, `assets/search-index.json` |

---

## ✨ Tính năng nổi bật

- **Nhận diện Pastel Sakura** + **Chế độ Sáng / Tối** (lưu `localStorage`, tôn trọng `prefers-reduced-motion`).
- **Trình đọc riêng** cho Sách (mục lục, trước/sau) và Manga (trang dọc, tối ưu mobile).
- **Playlist YouTube** phát trực tiếp ngay trên trang, không cần rời website.
- **Tìm kiếm & lọc đồng bộ** theo loại, danh mục, trạng thái và từ khóa không dấu.

---

## 🧠 Bảng nhớ nhanh: Muốn thêm gì thì bỏ vào đâu?

| Muốn làm gì? | Tạo / sửa tệp ở đâu? | Nhớ gì cho khỏi xịt? |
| :--- | :--- | :--- |
| Viết bài blog | `_posts/YYYY-MM-DD-ten-bai.md` | Có `date`, `title`, `categories` |
| Thêm video lẻ | `_data/videos.yml` | Chỉ lấy phần sau `v=` |
| Thêm playlist | `_data/playlists.yml` | Lấy ID sau `list=PL...` hoặc mảng `videos` |
| Thêm sách mới | `_books/ten-sach.md` | Có `status` để lọc ở `/books/` |
| Viết chương sách | `_chapters/ten-chuong.md` | Nhớ đánh số thứ tự chương |
| Thêm manga | `_manga/ten-truyen.md` | Có `cover` và `status` |
| Thêm chương manga | `_manga_chapters/ten-chap.md` | Liệt kê mảng ảnh theo thứ tự đọc |
| Thêm dự án | `_projects/ten-du-an.md` | Có `status`, `demo_url`, `repo_url` |
| Đổi menu trên | `_data/navigation.yml` | Dùng đường dẫn bắt đầu bằng `/` |
| Đổi màu / Dark mode | `assets/css/style.css` | Giữ biến `:root` và `[data-theme="dark"]` |
| Tạo môn học mới | `_courses/ten-mon.md` | Có `course_id`, `subject`, `title` |
| Thêm bài học mới | `_lessons/ma-so-ten-bai.md` | Khớp `course`, có `lesson_id`, `order`, `goal` |

---

## 📚 Cách thêm Môn học & Bài học cho chuẩn (đỡ quên)

### 1. Thêm 1 môn học (`_courses/ten-mon.md`)
```yaml
---
course_id: math        # Mã định danh dùng chung cho mọi bài thuộc môn này (VD: math, cs)
subject: Toán          # Tên hiển thị trên badge & bộ lọc
title: Môn Toán (15 bài)
description: Mô tả ngắn về môn học.
```

---

```yaml
---
course: math           # Phải khớp y hệt course_id ở môn học
lesson_id: math-01     # Mã riêng của bài (dùng để lưu tiến độ & lịch ôn)
subject: Toán
order: 1               # Số thứ tự 1..15 (Toán) hoặc 1..5 (Tin học)
title: "Bài 1: Tên bài học"
goal: "Sau bài này bạn làm được gì?"
recall_question: "Câu hỏi tự nhớ (chưa mở lại bài)?"
recall_answer: "Ý chính để tự đối chiếu."
exercises:
  - level: "Dễ"
    prompt: "Câu hỏi luyện tập?"
    options: ["Đáp án A", "Đáp án B", "Đáp án C"]
    answer_index: 0
    explanation: "Vì sao đúng / sai."
    fix_hint: "Gợi ý cách sửa nếu làm sai."
---
Nội dung ngắn gọn của bài học...
```

---

## ✅ Checklist trước khi bấm Commit

1. **Đường dẫn nội bộ:** luôn dùng `relative_url` (vì site chạy dưới `/martinsite/`).
2. **Tệp JSON tìm kiếm:** `assets/search-index.json` phải giữ `layout: null`.
3. **Logo & banner:** kiểm tra tệp ảnh tồn tại đúng trong `assets/img/`.
4. **Sau khi commit:** ngó tab **Actions** — đợi xanh rồi mới mở web kiểm tra.

---

## 📝 Quy trình cập nhật nhanh

1. Thêm file Markdown/YAML vào đúng thư mục ở bảng trên (không cần sửa layout).
2. Commit lên nhánh `main`.
3. Chờ **GitHub Actions** build & deploy xong là tự cập nhật lên GitHub Pages.
