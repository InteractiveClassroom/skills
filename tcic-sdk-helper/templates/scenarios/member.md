# 成员管理

## 获取成员列表

```typescript
import { TencentClassroom, MemberActionType, TEvent } from '@tencent-classroom/sdk';
import type { MemberInfo } from '@tencent-classroom/sdk';

const classroom = TencentClassroom.instance;

// 获取分页花名册
const result = await classroom.getMemberList(1); // 页码从 1 开始
if (result.ok) {
  renderMemberList(result.data);
}

// 响应式订阅成员数量
classroom.state.memberCount$.subscribe((count) => {
  updateMemberCountBadge(count);
});

// 订阅台上成员列表
classroom.state.stageList$.subscribe((stageMembers: MemberInfo[]) => {
  renderStageArea(stageMembers);
});
```

## 成员操作（老师/助教）

```typescript
// 邀请学生上台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Up,
});

// 请学生下台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Down,
});

// 踢出学生（临时）
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Kick_Out,
});

// 开启/关闭学生摄像头
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Camera_Open,
});
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Camera_Close,
});

// 开启/关闭学生麦克风
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Mic_Open,
});
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Mic_Close,
});

// 授予/收回白板涂鸦权限
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Board_Enable,
});
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Board_Disable,
});
```

## 举手连麦（学生端）

```typescript
// 学生举手
const handUpResult = await classroom.handUp();
if (!handUpResult.ok) {
  console.warn('举手失败:', handUpResult.message);
}

// 取消举手
await classroom.handUpCancel();

// 监听举手状态
classroom.state.askStageStatus$.subscribe((status) => {
  // 'idle' | 'requesting' | 'approved' | 'rejected' | 'timeout'
  updateHandUpUI(status);
});
```

## 处理举手列表（老师/助教端）

```typescript
// 获取举手列表
classroom.state.handUpList$.subscribe((list: MemberInfo[]) => {
  renderHandUpPanel(list);
});

// 同意上台
await classroom.memberAction({
  userId: 'student_001',
  action: MemberActionType.Stage_Up,
});

// 清空所有举手
await classroom.clearHandUpList();
```

## 循环上台

```typescript
// 开启循环上台（按顺序轮流）
await classroom.startStageLoop({
  duration: 60,       // 每人上台时长（秒）
  autoMic: true,      // 上台自动开麦
  autoCamera: false,  // 不自动开摄像头
});

// 停止循环上台
await classroom.stopStageLoop();
```

## 全员操作（老师/助教）

```typescript
// 全员静音
await classroom.muteAudioAll(true);
// 取消全员静音
await classroom.muteAudioAll(false);

// 全员关闭视频
await classroom.muteVideoAll(true);
```

## 监听成员变化事件

```typescript
classroom.on(TEvent.MEMBER_JOIN, (member: MemberInfo) => {
  showToast(`${member.nickName} 加入课堂`);
});

classroom.on(TEvent.MEMBER_LEAVE, (member: MemberInfo) => {
  showToast(`${member.nickName} 离开课堂`);
});
```
