# Báo cáo Bài tập lớn Học phần Khai phá dữ liệu — Multimodal RAG

Báo cáo tổng quan, phân tích cơ chế và thực nghiệm kiểm chứng các phương pháp **Multimodal Retrieval-Augmented Generation (Multimodal RAG)** của **Nhóm 7**, Trường Đại học Công nghệ – ĐHQGHN (VNU-UET).

## Thông tin chung

- **Đề tài:** Tổng quan và phân tích các phương pháp Multimodal Retrieval-Augmented Generation
- **Học phần:** Khai phá dữ liệu
- **Giảng viên hướng dẫn:** TS. Lê Hoàng Quỳnh
- **Nhóm thực hiện:** Nhóm 7 (Phạm Thế Hùng, Nguyễn Tiên Phong, Nguyễn Minh Quân, Nguyễn Chí Phong, Bùi Quý Phúc)
- **Định dạng trình bày:** XeLaTeX, phông chữ Times New Roman cỡ 13pt, giãn dòng 1,3 line, căn lề chuẩn báo cáo học phần VNU-UET (`left=3.2cm`, `right=2.0cm`, `top=2.5cm`, `bottom=2.5cm`), có Mục lục, Danh mục hình ảnh, Danh mục bảng biểu và Danh mục từ viết tắt.

---

## Cấu trúc thư mục

| Đường dẫn | Nội dung |
| :--- | :--- |
| `main.tex`, `preamble.tex`, `latexmkrc` | Tệp gốc ghép nối báo cáo, cấu hình định dạng trang và biên dịch XeLaTeX |
| `references.bib` | Danh mục tài liệu tham khảo BibTeX |
| `figures/UET_logo.pdf` | Logo vector của Trường Đại học Công nghệ – ĐHQGHN |
| `figures/pipeline_overview.tex` | Sơ đồ TikZ quy trình xử lý tổng quát qua 5 bài báo trọng tâm (Hình 1.1) |
| `figures/repro_*.pdf` | Biểu đồ kết quả thực nghiệm kiểm chứng, bản đồ nhiệt MaxSim và phân tích lỗi (Chương 5) |
| `chapters/00_cover.tex` | Trang bìa báo cáo bài tập lớn (Nhóm 7, 5 sinh viên thực hiện) |
| `chapters/00_glossary.tex` | Danh mục từ viết tắt và quy ước thuật ngữ Anh–Việt |
| `chapters/01_introduction.tex` | Chương 1: Giới thiệu bài toán và định hướng nghiên cứu |
| `chapters/02_background.tex` | Chương 2: Tổng quan lĩnh vực và định vị các hướng tiếp cận nền tảng |
| `chapters/03_methods.tex` | Chương 3: Phân tích cơ chế và so sánh các phương pháp tiêu biểu |
| `chapters/03_1_universalrag.tex` | Mục 3.1: Tầng Pre-Retrieval — Định tuyến theo phương thức và mức độ chi tiết (UniversalRAG) |
| `chapters/03_2_vision_doc_rag.tex` | Mục 3.2: Tầng In-Corpus Visual Document RAG — Đối chứng ColPali và VisRAG |
| `chapters/03_3_core_mmrag.tex` | Mục 3.3: Tầng Post-Retrieval — Hòa giải xung đột tri thức đa nguồn (CoRe-MMRAG) |
| `chapters/03_4_integration.tex` | Mục 3.4: Tổng hợp mối liên hệ, độ phức tạp và kiến trúc tích hợp |
| `chapters/04_experiments.tex` | Chương 4: Dữ liệu, độ đo và phân tích kết quả thực nghiệm |
| `chapters/05_reproduction.tex` | Chương 5: Thực nghiệm kiểm chứng và phân tích lỗi |
| `chapters/06_conclusion.tex` | Chương 6: Kết luận, xu hướng và khoảng trống nghiên cứu |

---

## Hướng dẫn biên dịch

Biên dịch trực tiếp bằng **XeLaTeX** (TeX Live, MiKTeX hoặc Overleaf với trình biên dịch `XeLaTeX`):

```bash
latexmk -xelatex main.tex
```

hoặc chạy tuần tự để đồng bộ tài liệu tham khảo và mục lục:

```bash
xelatex -interaction=nonstopmode main.tex
bibtex main
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```
