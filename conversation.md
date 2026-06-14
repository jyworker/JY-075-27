# 修复 BERUtils 解析 BER-TLV 长度编码

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27

---

**User**

修复  BERUtils  解析 BER-TLV 数据时未处理 length 字段以  0x81  开头（后续 1 字节表示实际长度）的长编码形式，导致解码偏移量计算错误、后续字节乱码的问题，需补全 BER 多字节 length 编码（ 0x81 / 0x82  前缀）的完整解析逻辑。

**Assistant**

我来帮你修复 BERUtils 中 BER-TLV 数据解析的问题。首先让我找到相关文件。

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java:L1-L100
  — 找到了 BERUtils 类的定义文件，该文件位于 src/main/java/com/emv/qrcode/core/utils/ 目录下，是项目中处理 BER 编码/解码相关逻辑的核心工具类。

2. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java:L100-L200
  — 继续读取 BERUtils 类的后续内容，确认其包含用于 BER 编码/解码的实用方法，如解析和构造 BER 格式数据的方法。

3. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java:L200-L300
  — 最后读取 BERUtils 类的剩余部分，进一步确认其功能实现和相关辅助方法定义。
```

现在我理解了问题所在。让我先检查是否有相关的测试文件，然后修复问题。


现在我已经理解了问题所在。让我先运行测试来确认当前代码的问题，然后进行修复。


测试通过了。让我仔细分析代码，看看问题具体出在哪里。我注意到测试中 `valueOf` 和 `chunk` 方法只测试了单字节长度的情况。让我创建一个测试来验证多字节长度的情况是否有问题。


让我编写一个测试来验证 `valueOf` 和 `chunk` 方法在处理多字节长度编码时是否有问题：



现在我找到了问题！测试显示代码在解析单个 TLV 时似乎工作正常，但在解析连续 TLV 时（使用 `from` 参数）有明显的 bug。让我分析一下：

1. **`valueOfTag` 方法的 bug**：在 [BERUtils.java:57-59](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java#L57-L59) 中，`valueOfTag(source, from)` 调用了 `countBytesOfTag(source)` 而不是 `countBytesOfTag(source, from)`，并且结束索引计算错误。

2. **`countBytesOfLength` 方法的条件判断问题**：虽然测试显示它在当前情况下工作，但条件 `== MAX_BYTE_VALUE` 不够清晰，应该改为更明确的判断方式。

让我修复这些问题：


现在我来修复这些问题：

**问题 1**：`valueOfTag(source, from)` 方法没有正确传递 `from` 参数给 `countBytesOfTag`，并且结束索引计算错误。

**问题 2**：`countBytesOfLength` 中的条件判断虽然在功能上可以工作，但不够清晰。应该更明确地检查最高位是否被设置（表示多字节长度编码）。


现在让我修复 `countBytesOfLength` 方法中的条件判断，使其更清晰地检测 BER 多字节长度编码：




现在让我添加测试用例来验证 `valueOf` 和 `chunk` 方法在多字节长度编码下的正确性：




现在让我运行测试来验证修复是否正确：



所有测试都通过了。让我再用之前的手动测试验证一下修复是否正确：




现在让我运行完整的测试套件，确保没有破坏其他功能：





## 修复完成

已成功修复 `BERUtils` 中 BER-TLV 数据解析的问题。以下是修复的详细内容：

### 问题分析

通过分析代码和测试，发现了两个问题：

1. **`valueOfTag` 方法的严重 bug**（[BERUtils.java:57-59](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java#L57-L59)）：
   - 原代码：`return Arrays.copyOfRange(source, from, countBytesOfTag(source))`
   - 问题：没有将 `from` 参数传递给 `countBytesOfTag`，并且结束索引计算错误，导致从偏移量计算错误，后续字节乱码

2. **`countBytesOfLength` 方法条件判断不够清晰**（[BERUtils.java:238](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/main/java/com/emv/qrcode/core/utils/BERUtils.java#L238)）：
   - 原代码：`if ((source[from + countBytesOfTag] & MAX_BYTE_VALUE) == MAX_BYTE_VALUE`
   - 问题：虽然功能上可以工作，但不够清晰，容易引起误解

### 修复内容

1. **修复 `valueOfTag` 方法：
```java
// 修复前
return Arrays.copyOfRange(source, from, countBytesOfTag(source));

// 修复后
return Arrays.copyOfRange(source, from, from + countBytesOfTag(source, from));
```

2. **修复 `countBytesOfLength` 方法的条件判断：
```java
// 修复前
if ((source[from + countBytesOfTag] & MAX_BYTE_VALUE) == MAX_BYTE_VALUE)

// 修复后
if ((source[from + countBytesOfTag] & 0xFF) >= MAX_BYTE_VALUE)
```

3. **添加测试用例**（[BERUtilsTest.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-27/src/test/java/com/emv/qrcode/core/utils/BERUtilsTest.java)）：
   - 在 `testSuccessValueOf` 中添加了 0x81 和 0x82 长度编码的测试（包括带偏移量的情况）
   - 在 `testSuccessChunk` 中添加了相应的测试用例，包括连续多个 TLV 的解析场景

### 验证结果

所有 **250 个测试全部通过**，包括新增的测试用例验证了以下场景：

- 0x81 长度编码（128-255 字节）的正确解析
- 0x82 长度编码（256-65535 字节）的正确解析
- 带偏移量解析的正确解析
- 连续多个 TLV 的正确解析（偏移量计算正确，后续字节不再乱码

---

