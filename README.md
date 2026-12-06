# DA301 – Đề 09: AI Data Analytics Agent (Công ty Thành Công)

**Nhóm thực hiện:** Nhóm 8 — **Nguyễn Văn Việt**, **Hoàng Quốc Trung**, **Vũ Huy Hoàng**  
**Lưu ý:** Toàn bộ dữ liệu (`source_A.csv`, `source_B.csv`, `units.csv`, `items.csv`, `parties.csv`, `targets.csv`, `context.csv`, `events.csv`, `replay_batch.csv`) là dữ liệu giả lập phục vụ thi DA301 và được **giữ nguyên bản gốc**; mọi kết quả tính toán nằm riêng trong thư mục `outputs/` và `docs/`.

---

## 1. Cấu trúc Dự án & 4 Skills Độc lập
- `skills/data_prep_skill.py` (`Data_Prep_Skill` — Nguyễn Văn Việt): Chuẩn hóa, khử trùng lặp, cách ly lỗi có `source_file`/`source_row`/`reason`, bảo toàn ngoại lai hợp lệ, nối bảng chống Fan-out qua 3 Gates.
- `skills/eda_hypothesis_skill.py` (`EDA_Hypothesis_Skill` — Hoàng Quốc Trung): Thống kê mô tả trên `COMPLETED` (`ddof=1`), tương quan Spearman/Pearson, kiểm tra ngoại lai, lập 2 giả thuyết & 4 biểu đồ EDA.
- `skills/kpi_engine_skill.py` (`KPI_Engine_Skill` — Hoàng Quốc Trung): Tính 5 KPI chung + `Completion Rate` (Mục 5), tổng hợp cấp `(month, branch_id)` trước khi nối `targets.csv`, quy tắc mẫu số `0` trả về `NA`.
- `skills/root_cause_diagnosis_skill.py` (`Root_Cause_Diagnosis_Skill` — Vũ Huy Hoàng): Phân rã biến động $\Delta GP = GP_{Q4} - GP_{Q3}$ (khớp 100% ở mọi chiều), kiểm chứng H1/H2, ma trận nhóm KH, 3 Insights & 2 Hành động.
- `skills/agent_orchestrator.py`: Điều phối 4 Skills, bảo toàn trạng thái hợp lệ cũ nếu bị chặn tại Gate, hỗ trợ chạy lặp `replay_batch.csv` 2 lần.
- `tests/test_de09_agent.py`: Bộ **8 Test Cases tự động** + hàm **đối chiếu độc lập 6/6 KPI** bằng Python thuần (`csv` + `Decimal`).
- `index.html`, `app.py`, `vercel.json`: Web App trực tuyến chạy sống trên cả Localhost và Vercel (chọn dữ liệu Đề 09 hoặc tải lên CSV mới, kích hoạt 4 Skills & 3 Gates trực tiếp, xem biểu đồ tương tác, tải về `clean.csv`, `quarantine.csv`, `duplicates.csv`, `kpi_monthly_branch.csv`).

---

## 2. Hướng dẫn Cài đặt & Chạy Cục bộ (Localhost)

```bash
# 1. Cài đặt thư viện
pip install -r requirements.txt

# 2. Chạy toàn bộ Pipeline 4 Skills & xuất kết quả ra outputs/
python -B -c "from skills.agent_orchestrator import ThanhCongAnalyticsAgent; ThanhCongAnalyticsAgent('.').run_full_pipeline()"

# 3. Chạy Bộ 8 Test Cases + Đối chiếu Độc lập 6 KPI
python -B tests/test_de09_agent.py

# 4. Khởi động Web App tại http://localhost:8080
python -B app.py
```

---

## 3. Hướng dẫn Triển khai lên Vercel (Từ GitHub)
1. Đẩy toàn bộ mã nguồn, `index.html`, `vercel.json`, `schema_mapping.json`, `DATA_DICTIONARY.md` và các tệp `.csv` gốc lên GitHub (giữ nguyên `vercel.json` cấu hình `@vercel/static` + `{"handle": "filesystem"}` — **không thêm `pyproject.toml`** để tránh lỗi Python Serverless Timeout/500).
2. Kết nối kho GitHub vào **Vercel Dashboard** -> **Deploy**.
3. Truy cập URL Vercel để thao tác trực tiếp:
   - Bấm **"1. Chạy Agent Đề 09 (48.480 dòng)"** để kiểm chứng 3 Gates, xem biểu đồ, tải `clean.csv`, `quarantine.csv`, `duplicates.csv`.
   - Bấm **"2. Chạy Replay Batch 2 Lần"** để kiểm chứng idempotency trên `replay_batch.csv`.
   - Bấm **"3. Test Thiếu Cột (Chặn Gate 1)"** hoặc tải file CSV bất kỳ để kiểm chứng chốt chặn Schema.
