# 词典数据说明 · Data Dictionary

本文档说明 `TangutTranslator2.0.zip` 中四份 JSON 文件的结构、字段与统计口径。以下数字依据当前发行压缩包的数据统计。

## 1. 文件概览

| 文件 | 结构 | 记录数 / 键数 | 用途 |
| --- | --- | ---: | --- |
| `data/all_entries.json` | JSON array | 6,245 条 | 主词条集合 |
| `data/chinese_to_tangut.json` | JSON object | 2,576 个键 | 中文到西夏文索引 |
| `data/tangut_to_chinese.json` | JSON object | 3,396 个键 | 西夏文到中文索引 |
| `data/tangut_to_pronunciation.json` | JSON object | 5,862 个键 | 拟音索引 |

记录数、索引键数、映射目标数和不同西夏文字符串数量是不同统计口径，不应混为一谈。

## 2. all_entries.json

顶层为数组，每个元素表示一条词条记录。

| 字段 | 含义 |
| --- | --- |
| `tangut` | 西夏文字符或复合字符串 |
| `chinese` | 中文释义 |
| `english` | 英文释义 |
| `keyword` | 辅助检索关键词 |
| `phonetics` | 原始音标或转写信息 |
| `li_fanwen_number` | 李范文词典编号 |
| `part_of_speech` | 词性标记 |
| `unicode` | 数据中记录的 Unicode 数值字符串 |
| `source` | 词条来源类别 |
| `pronunciation_ghc` | GHC 拟音字段 |
| `pronunciation_gx` | GX202411 拟音字段 |
| `homophones` | 同音字信息 |
| `speech_hint` | 语音合成提示文本 |
| `literal_tangut_meaning` | 复合词字面构词含义 |
| `modern_concept` | 复合词对应的现代概念说明 |

字段可能缺失或为空，不应假定每条记录都包含所有字段。

### 来源类别与数量

| `source` | 记录数 | 说明 |
| --- | ---: | --- |
| `LiFanwenTangutList` | 6,000 | 基础词表记录 |
| `TangutCompoundWordsProposed` | 245 | 标记为复合词提案的记录 |

复合词提案应与基础词表记录区分；不应仅凭其被收录在数据集中，就推断其已获学界普遍确认。

### 字段覆盖情况

以下为字段非空的记录数：

| 字段 | 非空记录数 |
| --- | ---: |
| `chinese` | 3,433 |
| `english` | 5,964 |
| `keyword` | 2,038 |
| `phonetics` | 5,996 |
| `part_of_speech` | 5,842 |
| `li_fanwen_number` | 6,000 |
| `unicode` | 6,000 |
| `pronunciation_ghc` | 5,885 |
| `pronunciation_gx` | 5,885 |
| `homophones` | 5,885 |
| `speech_hint` | 5,885 |
| `literal_tangut_meaning` | 245 |
| `modern_concept` | 245 |

主词条集合共有 6,245 条记录，其中 `tangut` 字段有 6,194 个不同取值。因此记录数不能直接称为不同字形数量。

## 3. chinese_to_tangut.json

顶层为 JSON object：
- 键：中文检索词。
- 值：对应的西夏文字符串数组。

结构示例：

```json
{
  "中文检索词": ["西夏文形式一", "西夏文形式二"]
}
```

当前有 2,576 个中文键，映射目标合计 3,429 个。一个中文词可以对应多个西夏文形式。

前端中文检索先尝试该索引的精确匹配，再检查主词条中的中文释义、英文释义和关键词，执行包含式模糊匹配。

## 4. tangut_to_chinese.json

顶层为 JSON object：
- 键：西夏文字符串。
- 值：对应的中文释义字符串。

当前有 3,396 个键。该文件提供西夏文到中文的映射数据。当前前端反查逻辑主要遍历 `all_entries.json`，检查 `tangut` 字段是否包含查询字符串。

## 5. tangut_to_pronunciation.json

顶层为 JSON object：
- 键：西夏文字符串。
- 值：拟音与语音提示对象。

对象字段：

| 字段 | 含义 |
| --- | --- |
| `ghc` | GHC 拟音 |
| `gx` | GX202411 拟音 |
| `speech` | 语音合成使用的提示文本 |

当前有 5,862 个键。前端根据所选体系显示 `ghc` 或 `gx`；发音请求会将相应文本交给本地语音接口处理。

## 6. 检索逻辑与边界

- **中文精确检索：** 使用 `chinese_to_tangut.json`。
- **中文模糊检索：** 检查主词条的 `chinese`、`english` 和 `keyword` 字段。
- **西夏文反查：** 检查主词条 `tangut` 字段是否包含输入字符串。
- **全量浏览：** 使用 `all_entries.json`，可筛选西夏文、中文、英文和关键词。
- **拟音展示：** 使用 `pronunciation_ghc` 与 `pronunciation_gx` 字段。
- **拟音播放：** 结合拟音数据和本地 `/api/pronounce` 服务。

普通查询模式最多显示 200 条结果；浏览模式每页显示 50 条。这些机制提供的是词条级检索和辅助查询，不是整句翻译、OCR、手写识别或语义消歧系统。

## 7. 数据来源与学术使用

数据保留来源类别字段。程序界面标注李范文《夏汉字典》和龚煌城拟音资料，另包含 GX202411 拟音字段。正式研究或引用时，应回到相应版本的原始出版物核对释义、编号和拟音，并按学术规范注明出处。

项目维护者确认当前词典数据具有公开发布权限。压缩包同时包含第三方字体与 eSpeak-NG 组件，这些组件应分别遵循各自适用的许可与署名要求。词典数据可公开发布，不代表第三方组件自动获得相同授权。

当前仓库未提供统一的仓库级开源许可证。请勿将数据可公开访问等同于所有内容均可任意改编或商业再分发。
