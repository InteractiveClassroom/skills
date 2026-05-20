<!--
  @generated from docs/.generated/sdk/groups/quiz.md
  @sdk-version 2.0.0-alpha.0
  Do not edit manually. Run "pnpm --filter @tencent-classroom/sdk-helper build" to regenerate.
-->
### getQuizStat()

查询答题统计（老师端）。

| 参数 | 类型 | 说明 |
|------|------|------|
| questionId | `string` | 题目 ID |

**返回值**: `Promise<TResult<QuizStat>>`

---

### startQuiz()

发起答题（老师端）。

| 参数 | 类型 | 说明 |
|------|------|------|
| param | [`StartQuizParam`](/sdk/types/StartQuizParam) | 答题参数（题目 ID、类型、选项等） |

**返回值**: `Promise<TResult<void>>`

---

### stopQuiz()

关闭答题（老师端）。

| 参数 | 类型 | 说明 |
|------|------|------|
| questionId | `string` | 要关闭的题目 ID |

**返回值**: `Promise<TResult<void>>`

---

### submitAnswer()

提交答案（学生端）。

| 参数 | 类型 | 说明 |
|------|------|------|
| questionId | `string` | 题目 ID |
| answer | `string` | 答案内容（选项 ID 或主观题文本） |

**返回值**: `Promise<TResult<void>>`

---