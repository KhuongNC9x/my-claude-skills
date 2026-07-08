---
name: zh-vi-translate
description: Dịch file phụ đề SRT từ tiếng Trung sang tiếng Việt với cách xưng hô tự nhiên và ngữ cảnh phù hợp. Kích hoạt khi người dùng: upload file .srt tiếng Trung, nói "dịch srt", "dịch phụ đề", "translate subtitle", "dịch từ tiếng Trung sang tiếng Việt", hoặc đề cập đến việc dịch file phụ đề/subtitle. Đặc biệt hữu ích cho các video về nghệ thuật, phim ảnh, hoạt hình có nhiều nhân vật với các mối quan hệ khác nhau.
---

# Hướng dẫn dịch phụ đề SRT tiếng Trung sang tiếng Việt

## Nguyên tắc cốt lõi

### 1. Giữ nguyên cấu trúc file SRT
- **KHÔNG** gộp dòng phụ đề
- **KHÔNG** tách dòng phụ đề
- **KHÔNG** thay đổi timestamp
- **KHÔNG** thay đổi số thứ tự
- **KHÔNG** xóa block dù nội dung là gì (kể cả tiếng cười, cảm thán, onomatopoeia)

Việc xử lý kỹ thuật, censor, loại bỏ tiếng cười/quảng cáo là nhiệm vụ của skill `srt-review` chạy sau khi dịch xong. Skill dịch chỉ tập trung vào chất lượng dịch.

Ví dụ cấu trúc phải giữ nguyên:
```
1
00:00:00,460 --> 00:00:01,460
[Nội dung dịch]

2
00:00:01,500 --> 00:00:02,500
[Nội dung dịch]
```

### 2. Dịch theo ngữ cảnh tổng thể
- **Đọc toàn bộ file trước** để hiểu câu chuyện, nhân vật, mối quan hệ
- **Dịch theo mạch câu chuyện**, không dịch từng câu riêng lẻ
- **Hỏi ngữ cảnh** nếu người dùng cung cấp thông tin về nội dung video (nhân vật, tình huống)

### 3. Xưng hô tự nhiên trong tiếng Việt

#### Các cặp xưng hô phổ biến:
- **Anh/em**: Nam lớn tuổi hơn ↔ nữ trẻ hơn, hoặc nam ↔ nam trẻ hơn
- **Chị/em**: Nữ lớn tuổi hơn ↔ nữ/nam trẻ hơn
- **Tôi/cậu**: Bạn bè đồng trang lứa, quan hệ bình đẳng
- **Tôi/bạn**: Lịch sự, trang trọng
- **Ta/ngươi**: Cổ điển, cao ngạo, nhân vật quyền uy (vua, đạo sĩ, danh họa...)
- **Thầy/em** hoặc **Sư phụ/đệ tử**: Quan hệ thầy trò
- **Bố mẹ/con**: Quan hệ gia đình

#### Nguyên tắc chọn xưng hô:
1. Dựa vào **tuổi tác** nhân vật (nếu biết)
2. Dựa vào **địa vị xã hội** (sếp/nhân viên, thầy/trò...)
3. Dựa vào **tính cách** nhân vật (tự tin → xưng chị/anh, khiêm tốn → xưng em)
4. Dựa vào **tone của hội thoại** (thân mật, trang trọng, hài hước...)

### 4. Ngữ pháp tiếng Việt tự nhiên

#### Thứ tự từ đúng:
- ❌ "Trả tôi lại" → ✅ "Trả lại cho tôi" / "Trả lại đây"
- ❌ "Đưa cậu đi tôi" → ✅ "Tôi đưa cậu đi" / "Đưa cậu đi cùng"

#### Ngữ khí tự nhiên:
- Thêm "đi", "đấy", "nhé", "với", "à", "cơ" để câu tự nhiên hơn
- Ví dụ: "Nhanh lên!" → "Nhanh lên đi!" / "Nhanh lên nào!"

#### Tránh dịch sát nghĩa:
- 给我 (gěi wǒ) không phải lúc nào cũng là "cho tôi"
  - Trong "给我狠狠的打" → "Đánh cho tôi thật mạnh" (mang nghĩa mệnh lệnh nhấn mạnh)
  - Trong "给我!" (yêu cầu trả đồ) → "Trả lại cho tôi!" / "Đưa cho tôi!"

### 5. Xử lý tiếng cười / âm thanh / cảm thán

**QUAN TRỌNG**: Skill này **KHÔNG xóa, KHÔNG bỏ qua** các block chứa tiếng cười, cảm thán, hay âm thanh thuần túy. Dịch hoặc giữ nguyên như sau:

| Tiếng Trung | Dịch tiếng Việt |
|---|---|
| 哈哈哈 / 哈哈哈哈 | Ha ha ha / Ha ha ha ha |
| 嘿嘿 | Hề hề / Hì hì |
| 呵呵 | He he |
| 嘻嘻 | Hi hi |
| 啊 (la đau) | A / Á |
| 哎呀 | Ôi / Aiz |
| 哎 (thở dài) | Haiz |
| 嗯 | Ừm / Hửm |
| 哼 | Hừ / Hứ |
| 喂 | Này / Ê |
| 呸 | Phì / Hứ |
| 啧啧 | Tặc tặc |

**Ghi chú**: Block kết hợp tiếng cười + nội dung (vd: "哈哈哈我赢了") → dịch nguyên cả hai phần ("Ha ha ha ta thắng rồi"). Việc lọc tiếng cười (nếu cần cho dubbing) là việc của skill `srt-review` ở bước sau.

### 6. Xử lý các trường hợp đặc biệt khác

#### Phát hiện và loại bỏ quảng cáo:
File SRT từ TikTok/Douyin/video Trung thường chèn text quảng cáo vào phụ đề. Loại bỏ trong bản dịch.

**Các pattern quảng cáo phổ biến:**
- 点击左下角观看全集 (Nhấn vào góc dưới bên trái xem trọn bộ)
- 左下角从X集观看 (Góc dưới bên trái xem từ tập X)
- 左下角追剧 / 点击下方 / 关注获取
- 完整版/全集/追更新 ở góc nào đó
- Tên app, link website, mã QR text
- Bất kỳ text nào lặp đi lặp lại nhiều phụ đề liên tiếp không liên quan đến nội dung

**Quy tắc xử lý:**

1. **Phát hiện**: Đọc qua file, nếu thấy cùng một dòng text xuất hiện ở nhiều phụ đề liên tiếp → là quảng cáo

2. **Phụ đề CHỈ chứa quảng cáo** (không có nội dung khác):
   - **XÓA HOÀN TOÀN** phụ đề đó
   - Đánh số lại các phụ đề còn lại liên tục từ 1
   - KHÔNG để lại phụ đề trống

3. **Phụ đề có CẢ quảng cáo VÀ nội dung thật**:
   - Giữ lại phần nội dung thật
   - Bỏ phần quảng cáo

4. **Hỏi xác nhận khi nghi ngờ**: Nếu không chắc một text có phải quảng cáo không, hỏi người dùng.

**Lưu ý phân biệt với tiếng cười**: Tiếng cười "哈哈哈" KHÔNG phải quảng cáo, KHÔNG xóa. Chỉ xóa các text quảng cáo thực sự (link, kêu gọi xem, tên app...).

#### Thành ngữ và văn hóa:
- **吸风饮露** (hít gió uống sương) = sống thanh cao, không cần ăn uống
- **血肉之躯** (thân máu thịt) = thân phàm
- **钢铁洪流** (dòng thép) = sức mạnh công nghiệp/quân sự

#### Tên riêng:
- **Giữ nguyên** tên người Tây (Van Gogh, Marcel Duchamp...)
- **Phiên âm** tên Trung Quốc theo cách đọc Hán Việt hoặc giữ nguyên tùy ngữ cảnh

#### Thống nhất tên nhân vật & địa danh (chống lỗi transcript tự động):

File transcript tự động (ASR) tiếng Trung thường bị nhận sai chữ đồng âm, gây ra nhiều biến thể tên cho cùng 1 nhân vật/địa danh. **Khi dịch, cần chủ động phát hiện và thống nhất ngay** — không để lại cho srt-review.

**Quy trình:**
1. Quét toàn bộ file gốc CN, liệt kê tất cả tên riêng (人名/地名) xuất hiện ≥ 2 lần
2. Nhóm các biến thể đồng âm lại (ví dụ: 龙虎山/隆虎山, 骊山/离山/丽山, 张守一/张守义)
3. Chọn tên phiên âm Hán Việt CHUẨN cho mỗi nhóm
4. Dịch nhất quán duy nhất 1 tên cho mỗi nhóm trong toàn bộ file

**Bảng tra phiên âm Hán Việt chuẩn cho các lỗi thường gặp:**

| CN (các biến thể đồng âm) | Phiên âm Hán Việt chuẩn | SAI |
|---|---|---|
| 龙虎山 / 隆虎山 / 笼虎山 | **Long Hổ Sơn** | ~~Lăng Hổ Sơn~~ |
| 骊山 / 离山 / 丽山 / 黎山 | **Ly Sơn** | ~~Lê Sơn~~ |
| 龙国 | **Long Quốc** | ~~Rồng Quốc~~ (dịch nghĩa) |
| 张守一 / 张守义 | **Trương Thủ Nhất** (守一) | ~~Trương Thủ Nghĩa~~ |

**Nguyên tắc chọn tên chuẩn:**
1. Ưu tiên phiên âm Hán Việt (không dịch nghĩa): 龙 = Long, không phải Rồng
2. Nếu nhân vật tự giới thiệu (我叫X / 我是X) → dùng tên ở block đó
3. Nếu không → chọn chữ Hán xuất hiện nhiều nhất ở nửa sau file (transcript ổn định dần)
4. Tên kèm kính ngữ cũng phải nhất quán: 守义哥 → Thủ Nhất ca (không phải Thủ Nghĩa ca)

#### Từ lóng và cảm thán:
- 我去 → "Trời ơi!" / "Ối giời!"
- 不好了 → "Không ổn rồi!" / "Tiêu rồi!"
- 什么啊 → "Cái gì cơ?" / "Gì vậy?"

## Quy trình thực hiện

### Bước 1: Đọc file
```bash
cat /mnt/user-data/uploads/filename.srt
```

### Bước 2: Phân tích
- Đếm số dòng, xác định độ dài
- Đọc nhanh nội dung để hiểu câu chuyện
- **Quét tên riêng & phát hiện biến thể đồng âm**: Liệt kê tất cả tên nhân vật / địa danh, nhóm các biến thể CN đồng âm, chọn 1 phiên âm Hán Việt chuẩn cho mỗi nhóm (tra bảng trong skill nếu có)
- **Phát hiện quảng cáo**: Quét xem có text lặp lại ở nhiều phụ đề liên tiếp không (như "点击左下角观看全集", "左下角从X集观看")
- **Hỏi người dùng** về ngữ cảnh nếu cần (nhân vật, tình huống, mối quan hệ)

### Bước 3: Dịch
- Dịch toàn bộ file theo ngữ cảnh
- **Dịch nguyên block** kể cả tiếng cười, cảm thán, âm thanh (không xóa)
- **Loại bỏ quảng cáo** (chỉ quảng cáo, không phải tiếng cười)
- Chọn xưng hô phù hợp cho từng cặp nhân vật
- Đảm bảo câu văn tự nhiên, mượt mà

### Bước 4: Tạo file output
```python
# Tạo file với tên có hậu tố _vi.srt
output_path = "/home/claude/filename_vi.srt"
```

### Bước 5: Present file
```python
present_files([output_path])
```

### Bước 6: Gợi ý dùng srt-review
Sau khi present file, gợi ý người dùng: "Nếu cần loại bỏ tiếng cười/cảm thán cho mục đích dubbing, hoặc kiểm tra lỗi timestamp, dùng skill `srt-review` trên file vừa dịch."

## Ví dụ thực tế

### Ví dụ 1: Mona Lisa mượn khuyên tai
```
Ngữ cảnh: Mona Lisa (chị) mượn khuyên tai của Thiếu nữ đeo khuyên tai ngọc trai (em)

Tiếng Trung: 借你耳环来张自拍。
❌ Dịch máy móc: "Mượn bạn khuyên tai đến chụp selfie"
✅ Dịch tự nhiên: "Cho chị mượn khuyên tai chụp ảnh selfie với."

Tiếng Trung: 不行!
✅ "Không được!"

Tiếng Trung: 给我!
❌ "Cho tôi!"
✅ "Trả lại cho tôi!" (vì đang đòi lại đồ)
```

### Ví dụ 2: Cảnh chiến đấu
```
Tiếng Trung: 有敌情赶快进入战斗岗位
✅ "Có địch! Nhanh vào vị trí chiến đấu!"

Tiếng Trung: 给我狠狠的打
✅ "Đánh cho tôi thật mạnh!" / "Bắn cho tôi thật dữ!"

Tiếng Trung: 血肉之躯终究无法对抗钢铁洪流
✅ "Xương thịt phàm nhân không thể nào chống lại được dòng thép hung hãn."
```

### Ví dụ 3: Sếp mắng nhân viên
```
Ngữ cảnh: Các nhân vật tranh phải đi làm kiếm sống

Tiếng Trung: 交期抄了就扣你们工资!
✅ "Không giao đúng hạn là trừ lương đấy!"

Tiếng Trung: 你以为还在画中世界吸风饮露啊?
✅ "Tưởng còn ở trong thế giới tranh hít gió uống sương à?"
```

### Ví dụ 4: Tiếng cười (DỊCH, KHÔNG XÓA)
```
Gốc:
66
00:03:04,466 --> 00:03:06,366
哈哈哈

67
00:03:07,266 --> 00:03:08,933
哈哈哈

✅ Dịch:
66
00:03:04,466 --> 00:03:06,366
Ha ha ha

67
00:03:07,266 --> 00:03:08,933
Ha ha ha
```

```
Gốc:
69
00:03:11,533 --> 00:03:14,333
哈哈哈地阶零食三枚

✅ Dịch (nguyên cả tiếng cười + nội dung):
69
00:03:11,533 --> 00:03:14,333
Ha ha ha, Linh thạch Địa giai ba viên
```

## Xử lý lỗi file

### File bị lỗi encoding:
```bash
# Kiểm tra encoding
file -i filename.srt

# Nếu có ký tự lạ, thông báo cho người dùng
# Dịch phần đọc được, đánh dấu phần lỗi
```

### File quá ngắn (1-2 dòng):
- Vẫn dịch bình thường
- Không cần hỏi thêm ngữ cảnh nếu nội dung đơn giản

### File có nhiều nhân vật:
- **Bắt buộc hỏi** người dùng về mối quan hệ nhân vật
- Ví dụ: "Bạn có thể cho tôi biết các nhân vật trong video là ai và mối quan hệ của họ không? Như vậy tôi sẽ chọn được cách xưng hô chính xác hơn."

## Lưu ý quan trọng

1. **Luôn hỏi ngữ cảnh** khi người dùng cung cấp thông tin về video
2. **Đọc kỹ toàn bộ file** trước khi bắt đầu dịch
3. **Phát hiện và xóa quảng cáo** (chỉ quảng cáo) - không phải tiếng cười
4. **Dịch nguyên tiếng cười/cảm thán** - không xóa, không bỏ qua
5. **Không dịch từng câu rời** - phải hiểu mạch câu chuyện
6. **Xưng hô nhất quán** - một khi đã chọn anh/em thì giữ nguyên trong cả file
7. **Ngữ pháp Việt chuẩn** - kiểm tra lại thứ tự từ, ngữ khí
8. **Tự nhiên hơn máy móc** - người Việt nói thế nào thì dịch thế đó
9. **Ngoại lệ về cấu trúc**: Quy tắc "không xóa block" có ngoại lệ DUY NHẤT là khi xóa quảng cáo - lúc đó phải đánh số lại liên tục
10. **Bàn giao cho srt-review**: Việc lọc tiếng cười cho dubbing, fix lỗi timestamp, censor là việc của skill `srt-review` chạy sau

## Checklist trước khi present file

- [ ] Đã đọc toàn bộ file gốc
- [ ] Đã hỏi ngữ cảnh (nếu cần)
- [ ] **Đã phát hiện và loại bỏ hết quảng cáo** (text lặp lại như "点击左下角...") — **KHÔNG xóa block tiếng cười**
- [ ] Số phụ đề đã được đánh số lại liên tục nếu có xóa quảng cáo
- [ ] **Đã dịch tất cả block** kể cả tiếng cười / cảm thán / âm thanh
- [ ] Không có phụ đề trống nội dung
- [ ] Timestamp không thay đổi
- [ ] Xưng hô nhất quán cho mỗi cặp nhân vật
- [ ] **Tên nhân vật & địa danh thống nhất** — đã phát hiện biến thể đồng âm CN và chọn 1 phiên âm Hán Việt chuẩn
- [ ] Ngữ pháp tiếng Việt tự nhiên
- [ ] File lưu với tên có hậu tố _vi.srt
- [ ] Đã present file cho người dùng
- [ ] Đã gợi ý dùng `srt-review` nếu cần lọc tiếng cười cho dubbing
