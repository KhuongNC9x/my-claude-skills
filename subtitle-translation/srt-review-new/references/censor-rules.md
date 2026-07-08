# Censor Rules & Platform Risk

## Rule Set 1: Từ thô tục → thay (giữ nghĩa, bỏ thô)

```python
profanity_rules = [
    (r'\bMẹ kiếp\b', 'Trời ơi'),   (r'\bmẹ kiếp\b', 'trời ơi'),
    (r'\bMẹ mày\b',  'Này mày'),   (r'\bmẹ mày\b',  'này mày'),
    (r'\bMẹ\b,',     'Ôi,'),       (r'\bmẹ\b,',     'ôi,'),
    (r'\bTMD\b',     'Trời đất'),  (r'\btmd\b',     'trời đất'),
    (r'đào mả mày',  'mày chờ đó'), (r'Đào mả mày', 'Mày chờ đó'),
    (r'\bchó đẻ\b',  'đồ tệ'),     (r'\bChó đẻ\b',  'Đồ tệ'),
    (r'\blão tử\b',  'tao'),        (r'\bLão tử\b',  'Tao'),
    (r'\bcon chó\b', 'đồ này'),    (r'\bCon chó\b', 'Đồ này'),
]
```

## Rule Set 2: Bạo lực rõ → làm mềm

```python
violence_rules = [
    (r'ngã xuống trong (vũng )?máu', 'ngã xuống'),
    (r'máu phun ra',                 'bị thương'),
    (r'máu nhuộm đỏ',                'đổ xuống'),
    (r'máu trào ra',                 'bị thương nặng'),
    (r'máu chảy',                    'bị thương'),
    (r'xác người la liệt',           'thương vong khắp nơi'),
    (r'xác quân\b',                  'quân'),
    (r'la liệt',                     'khắp nơi'),
    (r'dùi cui điện',                'vũ khí'),
    (r'chích điện',                  'trừng phạt'),
    (r'bị chích',                    'bị trừng phạt'),
    (r'\btra tấn\b',                 'đối xử tàn nhẫn'),
    (r'\bTra tấn\b',                 'Đối xử tàn nhẫn'),
    (r'\bhành hạ\b',                 'đối xử tệ'),
    (r'\bHành hạ\b',                 'Đối xử tệ'),
    (r'nhốt trong chuồng',           'giam giữ'),
    (r'chuồng chó',                  'phòng giam'),
    (r'hầm nước',                    'nơi giam'),
    (r'bị trói vào cột',             'bị giam giữ'),
    (r'vặn gãy cổ',                  'hạ gục'),
    (r'Vặn gãy cổ',                  'Hạ gục'),
    (r'bẻ gãy cổ',                   'hạ gục'),
    (r'cổ vẹo vẹo',                  'bất động'),
    (r'bắn thành mảnh vụn',          'bị tiêu diệt'),
    (r'thổi thành mảnh vụn',         'bị tiêu diệt'),
    (r'bị thổi bay thành mảnh vụn',  'bị tiêu diệt'),
    (r'thổi bay thành mảnh vụn',     'bị tiêu diệt hoàn toàn'),
    (r'thiệt mạng trong biển lửa',   'kết thúc trong ngọn lửa'),
    (r'tiêu tan trong biển lửa',     'kết thúc trong ngọn lửa'),
    (r'tiếng la hét thảm thiết xé lòng', 'tiếng la hét vang lên'),
    (r'tiếng la hét thảm thiết',     'tiếng la hét'),
    (r'tiếng thét thảm thiết',       'tiếng la hét'),
    (r'xé lòng',                     'vang lên'),
    (r'đau đớn thảm thiết',          'đau đớn'),
]
```

## Rule Set 3: Tình dục / gợi cảm → làm mềm

```python
sexual_rules = [
    (r'chat khỏa thân',              'kênh trực tuyến'),
    (r'Chat khỏa thân',              'Kênh trực tuyến'),
    (r'\bkhỏa thân\b',               'nhạy cảm'),
    (r'\bKhỏa thân\b',               'Nhạy cảm'),
    (r'lõa thể',                     'nhạy cảm'),
    (r'Lõa thể',                     'Nhạy cảm'),
    (r'một đêm mây mưa',             'một đêm'),
    (r'Cảnh không dành cho trẻ em',  'Cảnh nhạy cảm'),
]
```

## Apply censor

```python
censored = fixed_content
stats = {'profanity': 0, 'violence': 0, 'sexual': 0}
for pattern, replacement in profanity_rules:
    censored, n = re.subn(pattern, replacement, censored); stats['profanity'] += n
for pattern, replacement in violence_rules:
    censored, n = re.subn(pattern, replacement, censored); stats['violence'] += n
for pattern, replacement in sexual_rules:
    censored, n = re.subn(pattern, replacement, censored); stats['sexual'] += n
```

**Nguyên tắc:**
- Bạo lực quy mô lớn (chiến tranh, súng, pháo) → **giữ nguyên** — platform detect qua video, không qua phụ đề
- `mẹ ơi` (cảm thán) → **giữ nguyên**

## Platform risk categories

```python
categories = {
    'Bạo lực / chiến tranh': ['giết', 'bắn', 'đạn', 'pháo', 'xe tăng', 'chết', 'máu', 'xác', 'nổ', 'ném bom', 'tàn sát', 'thương vong', 'tiêu diệt'],
    'Tình dục / gợi cảm':    ['khỏa thân', 'gợi cảm', 'mây mưa', 'lõa thể'],
    'Ma túy':                 ['ma túy', 'thuốc phiện', 'heroin', 'cocaine'],
    'Cờ bạc':                 ['sòng bạc', 'cờ bạc', 'đánh bạc', 'casino'],
    'Lừa đảo (mô tả)':        ['lừa đảo', 'điện đảo'],
    'Ngôn từ thô tục':        ['mẹ kiếp', 'mẹ mày', 'chó đẻ', 'đào mả', 'tmd'],
    'Buôn người / tra tấn':   ['bắt cóc', 'nhốt', 'tra tấn', 'hành hạ', 'dùi cui'],
    'Buôn bán nội tạng':      ['buôn bán nội tạng', 'mổ lấy', 'bán nội tạng'],
}

PLATFORM_RISK = {
    'TikTok':   ['Bạo lực / chiến tranh', 'Tình dục / gợi cảm', 'Ma túy', 'Cờ bạc', 'Ngôn từ thô tục', 'Buôn người / tra tấn', 'Buôn bán nội tạng'],
    'YouTube':  ['Tình dục / gợi cảm', 'Ma túy', 'Buôn bán nội tạng'],
    'Facebook': ['Bạo lực / chiến tranh', 'Tình dục / gợi cảm', 'Ma túy', 'Ngôn từ thô tục'],
}
```

## Bảng rủi ro nhanh

| Danh mục | TikTok | YouTube | Facebook |
|---|---|---|---|
| Bạo lực / chiến tranh | 🔴 Gỡ/shadowban | 🟠 Demonetize | 🔴 Hạn chế reach |
| Tình dục / gợi cảm | 🔴 Gỡ | 🔴 Age-restrict | 🔴 Gỡ |
| Ma túy | 🔴 Gỡ | 🔴 Gỡ | 🔴 Gỡ |
| Cờ bạc | 🟠 Hạn chế | 🟡 OK | 🟡 OK |
| Ngôn từ thô tục | 🔴 Shadowban | 🟡 OK | 🟠 Hạn chế |
| Lừa đảo (phê phán) | 🟡 OK | 🟢 OK | 🟡 OK |
| Buôn người / tra tấn | 🔴 Gỡ | 🟡 OK | 🟡 OK |
| Buôn bán nội tạng | 🔴 Gỡ | 🟠 Demonetize | 🟡 OK |
