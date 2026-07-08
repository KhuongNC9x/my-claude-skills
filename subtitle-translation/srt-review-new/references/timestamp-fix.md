# Timestamp Fix — Code Reference

## Helper functions

```python
import re

def ts_to_ms(ts):
    m = re.match(r'(\d+):(\d+):(\d+)[,.](\d+)', ts)
    if m:
        return (int(m.group(1))*3600+int(m.group(2))*60+int(m.group(3)))*1000+int(m.group(4))
    return 0

def ms_to_ts(ms):
    h = ms // 3600000; ms %= 3600000
    m = ms // 60000;   ms %= 60000
    s = ms // 1000;    ms %= 1000
    return f'{h:02d}:{m:02d}:{s:02d},{ms:03d}'
```

## Parse blocks

```python
with open('<file.srt>', 'r', encoding='utf-8-sig') as f:
    content = f.read()

blocks = content.strip().split('\n\n')

parsed = []
for i, block in enumerate(blocks):
    lines = block.strip().split('\n')
    m = re.match(r'(\d+:\d+:\d+[,.]\d+) --> (\d+:\d+:\d+[,.]\d+)', lines[1]) if len(lines) >= 2 else None
    parsed.append({
        'num': i+1, 'raw': lines,
        'start': m.group(1) if m else None,
        'end': m.group(2) if m else None,
        'start_ms': ts_to_ms(m.group(1)) if m else 0,
        'end_ms': ts_to_ms(m.group(2)) if m else 0,
        'text': '\n'.join(lines[2:]) if len(lines) >= 3 else ''
    })
```

## Detect issues

```python
issues = {'zero': [], 'overlap': [], 'numbering': [], 'empty': [], 'chinese': [], 'long_line': []}
prev_end_ms = 0

for i, block in enumerate(blocks):
    lines = block.strip().split('\n')
    try:
        num = int(lines[0])
        if num != i + 1:
            issues['numbering'].append((i+1, num))
    except:
        issues['numbering'].append((i+1, lines[0] if lines else '?'))

    if len(lines) < 3:
        issues['empty'].append(i+1)
        continue

    m = re.match(r'(\d+:\d+:\d+[,.]\d+) --> (\d+:\d+:\d+[,.]\d+)', lines[1])
    if not m:
        continue

    s_ms = ts_to_ms(m.group(1))
    e_ms = ts_to_ms(m.group(2))
    text = '\n'.join(lines[2:])

    if e_ms <= s_ms:
        issues['zero'].append((i+1, m.group(1), m.group(2), text[:50]))
    elif s_ms < prev_end_ms:
        issues['overlap'].append((i+1, m.group(1), m.group(2), text[:50]))

    if any('\u4e00' <= c <= '\u9fff' for c in text):
        issues['chinese'].append(i+1)

    for line in lines[2:]:
        if len(line) > 42:
            issues['long_line'].append((i+1, len(line), line[:50]))
            break

    prev_end_ms = e_ms
```

## Auto-fix

```python
changes = []

# Pass 1: fix zero-duration — detect wrong-hour first
for i, p in enumerate(parsed):
    if p['start'] and p['end_ms'] <= p['start_ms']:
        start_h = p['start_ms'] // 3600000
        end_parts = re.match(r'(\d+):(\d+:\d+[,.]\d+)', p['end'])
        if end_parts:
            fixed_end = f"{start_h:02d}:{end_parts.group(2)}"
            fixed_end_ms = ts_to_ms(fixed_end)
            next_start = parsed[i+1]['start_ms'] if i+1 < len(parsed) else p['start_ms'] + 10000
            if p['start_ms'] < fixed_end_ms <= next_start:
                changes.append(f"Block {p['num']} WRONG-HOUR: {p['end']} → {fixed_end}")
                p['end'] = fixed_end
                p['end_ms'] = fixed_end_ms
                continue
        next_start = parsed[i+1]['start_ms'] if i+1 < len(parsed) else p['start_ms'] + 2000
        new_end_ms = min(p['start_ms'] + 500, next_start - 10)
        changes.append(f"Block {p['num']} ZERO: end → {ms_to_ts(new_end_ms)}")
        p['end'] = ms_to_ts(new_end_ms)
        p['end_ms'] = new_end_ms

# Pass 2: fix overlaps (cascade-aware)
for i in range(len(parsed) - 1):
    cur, nxt = parsed[i], parsed[i+1]
    if not cur['start'] or not nxt['start']:
        continue
    if nxt['start_ms'] < cur['end_ms']:
        duration = max(nxt['end_ms'] - nxt['start_ms'], 500)
        new_start_ms = cur['end_ms']
        new_end_ms = new_start_ms + duration
        changes.append(f"Block {nxt['num']} OVERLAP fixed")
        nxt['start'] = ms_to_ts(new_start_ms)
        nxt['end'] = ms_to_ts(new_end_ms)
        nxt['start_ms'] = new_start_ms
        nxt['end_ms'] = new_end_ms

# Fix chữ Hán còn sót
for p in parsed:
    if any('\u4e00' <= c <= '\u9fff' for c in p['text']):
        p['text'] = p['text'].replace('畏', 'úy').replace('誰', 'ai').replace('嗎', '')
        changes.append(f"Block {p['num']} CHINESE fixed")
```

## Fix rules table

| Lỗi | Cách xử lý |
|-----|-----------|
| Sai giờ (end < start do typo) | Sửa giờ end = giờ start, kiểm tra hợp lệ trước |
| Zero duration (thực sự) | +500ms vào end, không vượt start block tiếp |
| Overlap | Dời start block sau ngay sau end block trước, giữ duration |
| Cascade | Tiếp tục dời block tiếp theo cho đến hết overlap |
| Chữ Hán sót | Thay thế các ký tự Hán phổ biến còn sót |
