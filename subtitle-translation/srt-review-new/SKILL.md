---
name: srt-review_new
description: >
  Review toàn diện file .srt đã dịch: kỹ thuật timestamp + nội dung vi phạm nền tảng + lọc tiếng cười cho dubbing + thống nhất tên nhân vật.
  Kích hoạt khi người dùng: upload file .srt và nói "review", "kiểm tra", "fix lỗi",
  "check srt", "timestamp sai", "overlap", "vi phạm tiktok/youtube/fb", "censor",
  "check nội dung", "lọc tiếng cười", "bỏ haha", "xóa cảm thán cho dubbing",
  "thống nhất xưng hô", "thống nhất nhân vật", "tên nhân vật bị lẫn",
  "nói quá nhanh", "dubbing speed", "tốc độ lồng tiếng", "rút gọn cho dubbing",
  hoặc sau khi dịch xong muốn kiểm tra chất lượng file.
  Skill này làm 7 việc: (1) fix timestamp, (2) thống nhất tên nhân vật khi có file gốc CN,
  (3) lọc tiếng cười cho dubbing, (4) phát hiện nội dung nhạy cảm TikTok/YouTube/Facebook,
  (5) censor từ thô tục + làm mềm bạo lực, (6) kiểm tra tốc độ lồng tiếng (dubbing speed) + tự động rút gọn block quá nhanh khi có file gốc CN, (7) xuất file _censored.srt đã renumber.
  KHÔNG dịch — dùng skill zh-vi-translate để dịch.
---

# Skill: SRT Review & Auto-fix

Review kỹ thuật + nội dung toàn diện, lọc tiếng cười, censor, dubbing speed check, xuất file sạch.

> **References** (load khi cần):
> - `references/timestamp-fix.md` — parse, detect issues, auto-fix code
> - `references/character-unify.md` — thống nhất tên nhân vật (cần file gốc CN)
> - `references/laughter-patterns.md` — regex patterns + slot shrink logic
> - `references/censor-rules.md` — profanity/violence/sexual rules + platform risk table

---

## Flow tổng quan

```
Upload .srt (+ file gốc CN nếu có)
    ↓
[1] Fix kỹ thuật       → load references/timestamp-fix.md
    ↓
[2] Thống nhất tên     → load references/character-unify.md  (chỉ khi có file CN)
    ↓
[3] Lọc tiếng cười     → load references/laughter-patterns.md  (LUÔN làm)
    ↓
[4] Censor             → load references/censor-rules.md  (LUÔN làm)
    ↓
[5] Platform report    → dùng categories/PLATFORM_RISK từ censor-rules.md
    ↓
[6] Dubbing speed      → so sánh VI vs CN, rút gọn block >22 c/s  (chỉ khi có file CN)
    ↓
[7] Xuất file + report
```

---

## Bước 1: Fix kỹ thuật

Load `references/timestamp-fix.md`. Thực hiện theo thứ tự:
1. Parse tất cả blocks
2. Detect: zero-duration, overlap, sai giờ, chữ Hán sót, dòng dài >42 ký tự
3. Auto-fix: wrong-hour → zero-duration → overlap (cascade-aware) → chữ Hán

---

## Bước 2: Thống nhất tên nhân vật *(chỉ khi có file gốc CN)*

Load `references/character-unify.md`. Quét biến thể CN → đối chiếu block-by-block → chọn tên chuẩn VI → apply replace.

---

## Bước 3: Lọc tiếng cười *(LUÔN làm)*

Load `references/laughter-patterns.md`.

- Block laughter-only → **XÓA HOÀN TOÀN**
- Block hỗn hợp → **bỏ phần laughter**, **co slot** theo tỷ lệ ký tự bị cắt (tránh khoảng lặng trong dubbing)
- **RENUMBER** bắt buộc sau khi xóa

---

## Bước 4: Censor *(LUÔN làm)*

Load `references/censor-rules.md`. Apply 3 rule sets theo thứ tự: profanity → violence → sexual.

---

## Bước 5: Platform report

Dùng `categories` và `PLATFORM_RISK` từ `references/censor-rules.md`.
Scan censored content, đếm hits, output emoji flag + platform risk.

---

## Bước 5.5: Dubbing speed check *(chỉ khi có file gốc CN)*

| Tốc độ (ký tự/giây) | Đánh giá | Hành động |
|---|---|---|
| ≤ 16 | ✅ Thoải mái | Không xử lý |
| 17–22 | 🟡 Hơi nhanh | Ghi nhận, báo cáo |
| > 22 | ⚠️ Quá nhanh | **Tự động rút gọn** |

**Nguyên tắc rút gọn:**
1. Bỏ từ đệm/thừa: "của", "đã", "rồi", "một", "cái", "thì", "mà", "lại", "vậy"
2. Rút gọn cụm dài: "Chủ tịch chúng tôi có nhắn rằng" → "Chủ tịch nhắn rằng"
3. Giản lược chủ ngữ thừa khi ngữ cảnh đã rõ
4. **KHÔNG thay đổi nghĩa** — chỉ rút gọn, không dịch lại
5. **KHÔNG đổi timestamp**

---

## Bước 6: Xuất file & báo cáo

```python
output_name = '<tên_gốc>_censored.srt'
with open(f'/mnt/user-data/outputs/{output_name}', 'w', encoding='utf-8') as f:
    f.write(censored)
```

**Bảng tóm tắt output:**

| Hạng mục | Kết quả |
|---|---|
| Tổng blocks ban đầu / sau xử lý | N / M |
| 🔴 Fix timestamp (sai giờ, zero, overlap) | N block |
| 🔴 Fix chữ Hán còn sót | N block |
| 🔤 Thống nhất tên nhân vật | N blocks (nếu có file CN) |
| 😄 Xóa block laughter-only | N block |
| 😄 Clean inline laughter | N block |
| ⏱️ Co slot sau clean laughter | X.X giây |
| 🔢 Renumber liên tục | ✓ |
| 🟡 Dòng dài >42 ký tự (TikTok) | N block |
| ✂️ Censor (thô tục / bạo lực / gợi cảm) | N chỗ |
| 🎙️ Rút gọn block >22 c/s | N blocks (nếu có file CN) |
| 🎙️ Còn block 17–22 c/s | N blocks (báo cáo) |
| ⚠️ Còn rủi ro TikTok / YouTube / Facebook | N blocks |

Gọi `present_files` để người dùng tải file `_censored.srt`.

---

## Checklist

- [ ] Fix kỹ thuật: wrong-hour, zero-duration, overlap, chữ Hán sót
- [ ] Thống nhất tên nhân vật (nếu có file CN)
- [ ] Lọc tiếng cười: xóa laughter-only + clean inline + co slot + renumber
- [ ] Censor: profanity → violence → sexual
- [ ] Dubbing speed check + rút gọn >22 c/s (nếu có file CN)
- [ ] Platform report (TikTok / YouTube / Facebook)
- [ ] Xuất `_censored.srt` + present_files
