

一、 20 分钟编程全流程 · 极简英文口语模板


节点 1：读题与确认边界（耗时约 30–45 秒）

读完题目后，用两句话确认你对输入输出和脏数据的理解，展示你的工程严谨性：
• 英文模板："Let me quickly confirm the input and edge cases. The first line is a header, so I will skip it. Should I ignore invalid rows, like empty lines or negative values?"
• 中文意思：我快速确认一下输入和边界情况。第一行是表头，我会跳过它。我应该忽略无效行吗（比如空行或负数）？

节点 2：动笔前先讲核心算法思路与复杂度（耗时约 45 秒 · 最关键得分点）

切记：在敲下第一行正式代码前必须说这段话，否则 Karat 评分表里的“Explains approach before coding”项会直接丢分：
• 英文模板："Here is my plan. First, I will parse each line and validate the fields. Second, I will use a hash map (defaultdict) to aggregate the counts and sums per group. Finally, I will sort the results as requested. The time complexity is O(N log N) due to sorting, and space complexity is O(N). Is this approach good to start?"
• 中文意思：这是我的计划。首先，我解析每一行并校验字段。其次，我用哈希表按组聚合计数和总和。最后，按要求排序输出。因为排序，时间复杂度是 O(N log N)，空间复杂度是 O(N)。我可以按这个思路开始写了吗？

节点 3：安静写码期（若中途思考超过 20 秒，用一句话报备）

拿到面试官的 "Sounds good" 后，你可以完全闭嘴、全身心快速写代码。只有当你卡住或停下来思考超过 20 秒时，才需要说一句过渡语防止冷场：
• 英文过渡句："I am now writing the helper logic to clean invalid numbers and calculate the average."（我现在正在写清洗无效数字和计算平均值的逻辑。）
"Give me ten seconds to double-check the sorting key syntax."（给我十秒钟确认一下排序键的语法。）

节点 4：运行代码、解读结果与复杂度复盘（耗时约 30 秒）

点击 Run 看到正确输出后，主动引导面试官看结果并准备迎接 Q2 Follow-up：
• 英文模板："The output matches the expected result. I also handled edge cases like division by zero and malformed lines. I'm ready for the next part whenever you are."
• 中文意思：输出结果符合预期。我也处理了除零和格式错误行等边界情况。如果没问题，我准备好进入下一小问了。

二、 突发情况“救场口语”（防紧张必备）

• 遇到报错（Bug）时不要慌张沉默，直接读出错误信息并定位："Aha, there is a ValueError on line 15 because of a trailing whitespace. Let me add .strip() and re-run."
• 如果 Q2 时间不够没写完，最后 1 分钟立刻停笔，用口语把剩余逻辑讲出来（照样能拿一半以上过程分）："I'm running out of time to finish typing, so let me explain the remaining two lines: I would filter the dictionary where the ratio is above 0.5, and return the sorted keys."