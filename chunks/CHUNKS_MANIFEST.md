# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13994 字节，SHA-256 `1a8f097ddaaa17a3a9870a23df5d57971a4c022c7d3cc61cc1890fddcbd1a67c`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 18660 个字符的 base64 串；`base64.b64decode(...)` 后应为 13994 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `daaacbb40d045022858e55417696dda11f91de3ad5fba7e779f46abeaaa3f3dc` | 6000 | `aac9b7e0866e8d7c93903319ae98eaecdc6f503e21865a0431eac298a6558208` |
| `part02.txt` | 8000 | `7f22788c59a440e0b524c8abc8ccb902a5a5cd0da1621fc79010bc44c8cfe5dc` | 6000 | `bf9ba96e31c9eb7e98749d9a48004d5a688cd1f85a735c585aa95f284027cdef` |
| `part03.txt` | 2660 | `2399986ff95f401b4a645c716e748e44c7f81debce02654d832453e54c31739f` | 1994 | `e6bfaa8015187c10b67171faa0f62f2fd23b6d7c00f04741007d38e0e38143b9` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "daaacbb40d045022858e55417696dda11f91de3ad5fba7e779f46abeaaa3f3dc", "decoded_bytes": 6000, "decoded_sha256": "aac9b7e0866e8d7c93903319ae98eaecdc6f503e21865a0431eac298a6558208"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "7f22788c59a440e0b524c8abc8ccb902a5a5cd0da1621fc79010bc44c8cfe5dc", "decoded_bytes": 6000, "decoded_sha256": "bf9ba96e31c9eb7e98749d9a48004d5a688cd1f85a735c585aa95f284027cdef"}, {"part": "part03.txt", "chars": 2660, "text_sha256": "2399986ff95f401b4a645c716e748e44c7f81debce02654d832453e54c31739f", "decoded_bytes": 1994, "decoded_sha256": "e6bfaa8015187c10b67171faa0f62f2fd23b6d7c00f04741007d38e0e38143b9"}]
```

