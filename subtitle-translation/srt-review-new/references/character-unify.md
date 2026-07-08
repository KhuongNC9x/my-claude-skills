# Character Name Unification — Code Reference

Chỉ thực hiện khi có cả file gốc tiếng Trung + file dịch tiếng Việt.

## Phát hiện biến thể tên CN

```python
from collections import Counter

with open('<file_goc_cn.srt>', 'r', encoding='utf-8-sig') as f:
    cn_content = f.read().replace('\r\n', '\n')
with open('<file_dich_vi.srt>', 'r', encoding='utf-8') as f:
    vi_content = f.read()

cn_blocks = cn_content.strip().split('\n\n')
vi_blocks = vi_content.strip().split('\n\n')

name_candidates = Counter()
for block in cn_blocks:
    lines = block.strip().split('\n')
    if len(lines) >= 3:
        text = '\n'.join(lines[2:])
        matches = re.findall(r'([\u4e00-\u9fff]{2,4})(?:说|道|叫|喊|问|答|笑)', text)
        name_candidates.update(matches)
        if len(text.strip()) <= 6 and all('\u4e00' <= c <= '\u9fff' for c in text.strip()):
            name_candidates[text.strip()] += 1

frequent_names = {name: count for name, count in name_candidates.items() if count >= 3}
```

## Đối chiếu CN → VI variants

```python
cn_to_vi_variants = {}  # {'何磊': {'Hà Lôi': 15, 'Hà Lỗi': 30}}

for cn_name in frequent_names:
    vi_variants = Counter()
    for i, cn_block in enumerate(cn_blocks):
        cn_lines = cn_block.strip().split('\n')
        if len(cn_lines) >= 3 and cn_name in '\n'.join(cn_lines[2:]):
            if i < len(vi_blocks):
                vi_lines = vi_blocks[i].strip().split('\n')
                vi_text = '\n'.join(vi_lines[2:]) if len(vi_lines) >= 3 else ''
                vi_names = re.findall(
                    r'[A-ZÀÁẠẢÃĂẮẰẶẲẴÂẤẦẬẨẪĐÈÉẸẺẼÊẾỀỆỂỄÌÍỊỈĨÒÓỌỎÕÔỐỒỘỔỖƠỚỜỢỞỠÙÚỤỦŨƯỨỪỰỬỮỲÝỴỶỸ]'
                    r'[a-zàáạảãăắằặẳẵâấầậẩẫđèéẹẻẽêếềệểễìíịỉĩòóọỏõôốồộổỗơớờợởỡùúụủũưứừựửữỳýỵỷỹ]+'
                    r'(?: [A-ZÀÁẠẢÃĂẮẰẶẲẴÂẤẦẬẨẪĐÈÉẸẺẼÊẾỀỆỂỄÌÍỊỈĨÒÓỌỎÕÔỐỒỘỔỖƠỚỜỢỞỠÙÚỤỦŨƯỨỪỰỬỮỲÝỴỶỸ]'
                    r'[a-zàáạảãăắằặẳẵâấầậẩẫđèéẹẻẽêếềệểễìíịỉĩòóọỏõôốồộổỗơớờợởỡùúụủũưứừựửữỳýỵỷỹ]+){1,3}',
                    vi_text)
                for vn in vi_names:
                    vi_variants[vn] += 1
    if vi_variants:
        cn_to_vi_variants[cn_name] = vi_variants
```

## Chọn tên chuẩn & áp dụng

```python
# Claude tự phân tích cn_to_vi_variants và build name_fixes:
# - Ưu tiên tên nhân vật TỰ GIỚI THIỆU (block "我叫X" / "我是X")
# - Không có tự giới thiệu → chọn biến thể xuất hiện NHIỀU NHẤT
# - Biến thể đầu vs cuối file → chọn biến thể sau (transcript ổn định hơn)

name_fixes = {
    # 'Tên sai': 'Tên chuẩn'
}

name_change_count = 0
for p in parsed:
    old_text = p['text']
    for wrong, correct in name_fixes.items():
        p['text'] = p['text'].replace(wrong, correct)
    if p['text'] != old_text:
        name_change_count += 1
```

## Bảng quy tắc

| Tình huống | Cách xử lý |
|---|---|
| Cùng 1 nhân vật, 2+ tên VI khác nhau | Chọn 1 tên chuẩn, replace toàn bộ biến thể |
| Nhân vật tự giới thiệu (我叫X) | Ưu tiên tên ở block tự giới thiệu |
| Không có tự giới thiệu | Biến thể xuất hiện nhiều nhất |
| Tên mô tả đầu → tên riêng sau (vd: "gã mặt sẹo" → "Đao Ba") | GIỮ CẢ HAI |
| Biệt danh / nickname (Mập, Béo) | Giữ cả hai nếu cùng nghĩa |
| Tên kèm kính ngữ (磊哥 = Lôi ca) | Thống nhất: Lỗi ca → Lôi ca |

**Lưu ý:**
- Cẩn thận tên ngắn trùng từ thường — chỉ replace tên đầy đủ, không replace từng chữ
- Báo cáo dạng bảng: Tên gốc CN | Tên cũ VI | Tên chuẩn VI | Số block thay đổi
