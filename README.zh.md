# 教案构建器

主文档（English）：[README.md](./README.md)

## 快速开始

输入主题、学习者水平、课时长度、班级规模和限制条件，Skill 会生成一节可以直接执行的教案。

```bash
npx skills add <github-user>/<repo> --skill lesson-plan-builder
```

示例见 [run-01.md](../../output/examples/lesson-plan-builder/run-01.md)。

## 做什么

- 生成单课时目标、活动流程和成功标准。
- 在练习前后安排讲解、反馈和形成性评估。
- 为不同准备度的学习者提供支持与拓展路径。
- 补充材料清单、教师提示和技术故障预案。

## 运行选项

输出语言遵循 `lang`，默认是 `en`。

| 名称 | 可选值 | 默认值 |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `duration` | 30m · 45m · 60m · 90m | `45m` |
| `level` | beginner · intermediate · mixed | `mixed` |

## 使用边界

适合课堂和培训工作坊，不替代学生保护、无障碍政策，也不根据单节课结果判断学生能力。

## 许可

MIT 许可，详见 [LICENSE](./LICENSE)。
