# Laughter Filter — Patterns & Logic

## LAUGHTER_ONLY_PATTERNS (block-level, dùng re.match full text)

```python
LAUGHTER_ONLY_PATTERNS = [
    # Tiếng Việt
    r'^[Hh]a([\s,.!?]*[Hh]a)*[\s,.!?]*$',           # Ha / Ha ha / Ha ha ha...
    r'^[Hh]ề([\s,.!?]*[Hh]ề)*[\s,.!?]*$',           # Hề hề
    r'^[Hh]ì([\s,.!?]*[Hh]ì)*[\s,.!?]*$',           # Hì hì
    r'^[Hh]i([\s,.!?]*[Hh]i)*[\s,.!?]*$',           # Hi hi
    r'^[Hh]e([\s,.!?]*[Hh]e)*[\s,.!?]*$',           # He he
    r'^[Hh]o([\s,.!?]*[Hh]o)*[\s,.!?]*$',           # Ho ho
    r'^[Kk]hà([\s,.!?]*[Kk]hà)*[\s,.!?]*$',         # Khà khà
    # Tiếng Trung còn sót
    r'^[哈嘿呵嘻嘎嗤嗯哼啊啧]+[\s,.!?]*$',
]
```

## LAUGHTER_INLINE_PATTERNS (prefix/suffix trong block hỗn hợp)

```python
LAUGHTER_INLINE_PATTERNS = [
    # Đầu câu
    (r'^[Hh]a([\s]*[Hh]a)+[\s,.!?]*', ''),
    (r'^[Hh]ề([\s]*[Hh]ề)+[\s,.!?]*', ''),
    (r'^[Hh]ì([\s]*[Hh]ì)+[\s,.!?]*', ''),
    (r'^[Hh]i([\s]*[Hh]i)+[\s,.!?]*', ''),
    (r'^[Hh]e([\s]*[Hh]e)+[\s,.!?]*', ''),
    (r'^[Kk]hà([\s]*[Kk]hà)+[\s,.!?]*', ''),
    (r'^[哈嘿呵嘻厎]+[\s,.!?]*', ''),
    # Cuối câu
    (r'[\s,]*[Hh]a([\s]*[Hh]a)+[\s.!?]*$', ''),
    (r'[\s,]*[Hh]ề([\s]*[Hh]ề)+[\s.!?]*$', ''),
    (r'[\s,]*[Hh]ì([\s]*[Hh]ì)+[\s.!?]*$', ''),
    (r'[\s,]*[Hh]i([\s]*[Hh]i)+[\s.!?]*$', ''),
    (r'[\s,]*[Hh]e([\s]*[Hh]e)+[\s.!?]*$', ''),
]

LAUGHTER_PATTERNS_PREFIX = [pat for pat, _ in LAUGHTER_INLINE_PATTERNS if pat.startswith('^')]
LAUGHTER_PATTERNS_SUFFIX = [pat for pat, _ in LAUGHTER_INLINE_PATTERNS if pat.endswith('$')]
```

## Slot shrink logic

```python
def clean_inline_laughter_with_info(text):
    original_len = len(text)
    cleaned = text

    prefix_cut = 0
    for pat in LAUGHTER_PATTERNS_PREFIX:
        m = re.match(pat, cleaned)
        if m:
            prefix_cut += len(m.group(0))
            cleaned = cleaned[m.end():]

    suffix_cut = 0
    for pat in LAUGHTER_PATTERNS_SUFFIX:
        m = re.search(pat, cleaned)
        if m:
            suffix_cut += len(m.group(0))
            cleaned = cleaned[:m.start()]

    return cleaned.strip(), prefix_cut, suffix_cut

# Áp dụng + co slot
for i_p, p in enumerate(parsed):
    if is_laughter_only(p['text']):
        laughter_stats['removed'] += 1
        continue  # bỏ block này

    cleaned, prefix_cut, suffix_cut = clean_inline_laughter_with_info(p['text'])
    if cleaned != p['text'] and cleaned.strip():
        total_cut = prefix_cut + suffix_cut
        if total_cut > 0 and p['start_ms'] and p['end_ms']:
            slot_ms = p['end_ms'] - p['start_ms']
            ratio = total_cut / max(len(p['text']), 1)
            shrink_ms = int(slot_ms * ratio)
            prefix_ratio = prefix_cut / max(total_cut, 1)
            prefix_shrink = int(shrink_ms * prefix_ratio)
            suffix_shrink = shrink_ms - prefix_shrink

            new_start_ms = p['start_ms'] + prefix_shrink
            new_end_ms   = p['end_ms']   - suffix_shrink

            # Safety: không lấn block kế tiếp
            if i_p + 1 < len(parsed):
                next_start = parsed[i_p + 1].get('start_ms', 0)
                if next_start > 0 and new_end_ms > next_start:
                    new_end_ms = next_start - 10

            # Safety: slot tối thiểu 500ms
            if new_end_ms - new_start_ms >= 500:
                p['start_ms'] = new_start_ms
                p['end_ms']   = new_end_ms
                p['start']    = ms_to_ts(new_start_ms)
                p['end']      = ms_to_ts(new_end_ms)
                laughter_stats['slot_shrunk_ms'] += (slot_ms - (new_end_ms - new_start_ms))

        p['text'] = cleaned
        laughter_stats['cleaned'] += 1
    parsed_after_laughter.append(p)

# RENUMBER bắt buộc
for i, p in enumerate(parsed_after_laughter):
    p['num'] = i + 1
parsed = parsed_after_laughter
```

## Ví dụ co slot

| Text trước | Slot trước | Text sau | Slot sau |
|---|---|---|---|
| `"Ha ha ha ha một thằng giao đồ ăn"` | 2.77s | `"một thằng giao đồ ăn"` | start +1.04s |
| `"Ta thắng rồi ha ha ha"` | 3.00s | `"Ta thắng rồi"` | end −1.29s |
| `"Ha ha ta thắng rồi he he"` | 4.00s | `"ta thắng rồi"` | start +1.33s, end −0.89s |

## Lưu ý

- **GIỮ NGUYÊN** thán từ có nghĩa: "Á!", "Ôi!", "Haiz", "Hừ", "Phì"
- Pattern dùng `^...$` để tránh false positive (vd: "Hà Nội" không bị match)
- Renumber bắt buộc sau khi xóa block
