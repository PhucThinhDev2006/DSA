<div align="center">

# 📚 Cấu Trúc Dữ Liệu và Giải Thuật (DSA)

*Kho lưu trữ mã nguồn, bài tập thực hành và ghi chú cá nhân trong quá trình học tập học phần **Cấu trúc dữ liệu và giải thuật (Data Structures & Algorithms)**.*

![Status](https://img.shields.io/badge/Status-In%20Progress-2ea44f?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91?style=for-the-badge&logo=visual-studio&logoColor=white)
![Subject](https://img.shields.io/badge/Course-DSA-orange?style=for-the-badge)

</div>

---

## 🎯 Mục tiêu học tập

Repository này được xây dựng nhằm rèn luyện tư duy lập trình cốt lõi và lưu giữ hành trình chinh phục môn **Cấu trúc dữ liệu và giải thuật**:

- Hiểu rõ bản chất, cách cài đặt và ứng dụng của từng **cấu trúc dữ liệu** cơ bản đến nâng cao.
- Nắm vững các **giải thuật** kinh điển (tìm kiếm, sắp xếp, đệ quy, duyệt đồ thị...).
- Biết cách phân tích **độ phức tạp thời gian** (Time Complexity) và **độ phức tạp không gian** (Space Complexity) bằng ký pháp **Big-O**.
- Rèn luyện thói quen viết mã nguồn sạch (Clean Code), có cấu trúc rõ ràng và quản lý phiên bản chuyên nghiệp bằng **Git/GitHub**.

---

## 🗺️ Lộ trình & Tiến độ học tập

| STT | Chủ đề | Nội dung chính | Trạng thái |
| :-: | :--- | :--- | :-: |
| 01 | **Tổng quan & Độ phức tạp** | Ký pháp Big-O, phân tích thuật toán, Đệ quy (Recursion) | ⬜ Chưa bắt đầu |
| 02 | **Tìm kiếm & Sắp xếp** | Linear Search, Binary Search, Interchange, Bubble, Selection, Insertion, Quick, Merge, Heap Sort | ⬜ Chưa bắt đầu |
| 03 | **Danh sách liên kết** | Singly Linked List, Doubly Linked List, Circular Linked List | ⬜ Chưa bắt đầu |
| 04 | **Ngăn xếp & Hàng đợi** | Stack, Queue, Deque, Priority Queue & Ứng dụng (hậu tố, BFS...) | ⬜ Chưa bắt đầu |
| 05 | **Cây (Tree)** | Cây nhị phân, Cây nhị phân tìm kiếm (BST), Cây cân bằng (AVL) | ⬜ Chưa bắt đầu |
| 06 | **Bảng băm (Hash Table)** | Hàm băm, xử lý đụng độ (Chaining, Linear/Quadratic Probing) | ⬜ Chưa bắt đầu |
| 07 | **Đồ thị (Graph)** | Biểu diễn đồ thị, BFS, DFS, Đường đi ngắn nhất (Dijkstra), Cây khung nhỏ nhất (Prim, Kruskal) | ⬜ Chưa bắt đầu |
| 08 | **Bài tập tổng hợp / Đồ án** | Ứng dụng kết hợp nhiều cấu trúc dữ liệu giải quyết bài toán thực tế | ⬜ Chưa bắt đầu |

> **Chú thích trạng thái:** ⬜ Chưa bắt đầu · 🟡 Đang học · ✅ Đã hoàn thành

---

## 🗂️ Cấu trúc thư mục dự kiến

```text
DSA/
├── 01_Complexity_Recursion/   # Độ phức tạp thuật toán & Đệ quy
├── 02_Searching_Sorting/      # Các thuật toán Tìm kiếm & Sắp xếp
├── 03_LinkedList/             # Danh sách liên kết (Đơn, Đôi, Vòng)
├── 04_Stack_Queue/            # Ngăn xếp & Hàng đợi
├── 05_Tree/                   # Cây nhị phân, BST, AVL
├── 06_HashTable/              # Bảng băm
├── 07_Graph/                  # Lý thuyết đồ thị & Thuật toán đồ thị
├── 08_Practice_Projects/      # Bài tập lớn / Luyện tập LeetCode
└── README.md                  # Tài liệu giới thiệu kho lưu trữ
```

---

## ⚙️ Hướng dẫn chạy mã nguồn

### 1. Clone repository về máy
```bash
git clone <link-repository-cua-ban>
cd DSA
```

### 2. Mở và chạy chương trình
- **Với Visual Studio:** Mở file `.sln` (Solution) của từng chương và nhấn `Ctrl + F5` để biên dịch và chạy.
- **Với trình biên dịch dòng lệnh (g++):**
  ```bash
  g++ -std=c++17 main.cpp -o main
  ./main
  ```

---

## 📐 Quy ước trong quá trình học tập

Để mã nguồn dễ đọc và dễ ôn tập lại trước kỳ thi, mỗi bài cài đặt trong repo này đều tuân thủ các nguyên tắc sau:

1. **Tự tư duy trước khi viết code:** Vẽ sơ đồ giấy / chạy tay (dry run) các trường hợp biên (mảng rỗng, 1 phần tử, phần tử trùng lặp...).
2. **Ghi chú độ phức tạp:** Đầu mỗi hàm/thuật toán đều có comment ngắn gọn về `Time Complexity` và `Space Complexity`.
3. **Đặt tên rõ ràng:** Không đặt tên biến mơ hồ (`a`, `b`, `c`); ưu tiên tên thể hiện đúng vai trò (`head`, `tail`, `mid`, `pivot`, `visited`...).
4. **Commit đều đặn:** Sau mỗi buổi học hoặc mỗi bài tập hoàn chỉnh đều commit kèm mô tả rõ ràng.

---

## 📖 Tài liệu tham khảo

- 📘 *Introduction to Algorithms (CLRS)* — Thomas H. Cormen et al.
- 🌐 [VisuAlgo](https://visualgo.net/en) — Trực quan hóa từng bước chạy của các cấu trúc dữ liệu và giải thuật.
- 🌐 [GeeksforGeeks - DSA](https://www.geeksforgeeks.org/dsa-tutorial-learn-data-structures-and-algorithms/) — Lý thuyết và ví dụ minh họa chi tiết.
- 💻 [LeetCode](https://leetcode.com/) — Nền tảng luyện tập giải thuật thực chiến.

---

## 👤 Thông tin sinh viên

- **Họ và tên:** `[Điền họ tên của bạn]`
- **MSSV:** `[Điền mã số sinh viên]`
- **Lớp / Trường:** `[Điền lớp - tên trường]`
- **Học kỳ:** `[Ví dụ: HK1 2026 - 2027]`

---

<div align="center">
  <i>“Bad programmers worry about the code. Good programmers worry about data structures and their relationships.” — Linus Torvalds</i>
</div>
