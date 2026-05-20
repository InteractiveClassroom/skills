# 答题器

## 发起答题（老师/助教）

```typescript
import { TencentClassroom, TEvent, QuestionType } from '@tencent-classroom/sdk';
import type { StartQuizParam, QuizStat } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;

// 发起单选题
const result = await classroom.startQuiz({
  question: '以下哪个是正确答案？',
  type: QuestionType.Single,     // 单选
  options: ['A', 'B', 'C', 'D'], // 选项
  answer: 'B',                   // 正确答案
  duration: 60,                  // 答题时长（秒），0=不限时
});
if (!result.ok) {
  console.warn('发起答题失败:', result.message);
}

// 发起多选题
await classroom.startQuiz({
  question: '以下哪些是前端框架？',
  type: QuestionType.Multiple,   // 多选
  options: ['Vue', 'Node.js', 'React', 'MySQL'],
  answer: 'AC',                  // 多选答案拼接
  duration: 30,
});
```

## 结束答题 & 获取统计

```typescript
// 结束答题
const endResult = await classroom.endQuiz();

// 获取答题统计
const statResult = await classroom.getQuizStat();
if (statResult.ok) {
  const stat: QuizStat = statResult.data;
  // stat.totalCount   — 参与人数
  // stat.correctCount — 正确人数
  // stat.options      — 各选项选择人数
  renderQuizResult(stat);
}
```

## 学生端答题

```typescript
// 监听答题器状态
classroom.state.quizStatus$.subscribe((status) => {
  if (status === 'active') {
    showQuizPanel(); // 展示答题面板
  } else if (status === 'closed') {
    showQuizResult(); // 展示结果
  }
});

// 提交答案
const submitResult = await classroom.submitQuizAnswer('B');
if (!submitResult.ok) {
  console.warn('提交答案失败:', submitResult.message);
}
```
