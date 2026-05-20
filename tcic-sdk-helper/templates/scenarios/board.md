# 白板与课件

## 白板初始化

白板在 `joinClass` 时由 SDK 自动初始化（使用 `config.board.domId` 指定的容器）。

```typescript
const classroom = new TencentClassroom({
  board: {
    domId: 'board-container', // 白板挂载的 DOM 容器 ID
    style: {
      brushColor: '#ff0000',  // 画笔颜色
      brushThin: 100,         // 画笔粗细
    },
    ratio: '16:9',            // 白板比例
  },
});
```

## 白板工具操作（老师/助教/有权限学生）

```typescript
import { BoardToolType } from '@tencent-classroom/sdk';

// 切换工具
classroom.setBoardToolType(BoardToolType.Pen);      // 画笔
classroom.setBoardToolType(BoardToolType.Text);     // 文本
classroom.setBoardToolType(BoardToolType.Eraser);   // 橡皮擦
classroom.setBoardToolType(BoardToolType.Laser);    // 激光笔
classroom.setBoardToolType(BoardToolType.Mouse);    // 鼠标（选择）

// 设置画笔颜色和粗细
classroom.setBoardBrushColor('#0066ff');
classroom.setBoardBrushThin(150);

// 撤销 / 重做
classroom.boardUndo();
classroom.boardRedo();

// 清屏
classroom.boardClear();
```

## 课件管理（老师/助教）

```typescript
// 上传课件
const uploadResult = await classroom.uploadCourseware({
  file: selectedFile,          // File 对象
  name: '第一课.pptx',
  onProgress: (percent) => {
    updateProgressBar(percent); // 0-100
  },
});

// 获取课件列表
const listResult = await classroom.getCoursewareList({ page: 1, pageSize: 20 });
if (listResult.ok) {
  renderCoursewareList(listResult.data.list);
}

// 加载转码课件到白板
await classroom.addBoardTranscodeFile({
  url: courseware.resultUrl,
  title: courseware.name,
  pages: courseware.pages,
  resolution: courseware.resolution,
});
```

## 白板翻页

```typescript
// 翻页
classroom.boardNextStep();      // 下一步/下一页
classroom.boardPrevStep();      // 上一步/上一页
classroom.boardGotoPage(3);     // 跳转到指定页

// 监听当前页码
classroom.state.boardCurrentPage$.subscribe((page) => {
  updatePageIndicator(page);
});
```

## 白板权限

- 白板涂鸦权限通过 `boardPermission$` Signal 反映
- 学生上台后自动获得涂鸦权限，下台后自动失去
- 老师/助教可手动授予/收回学生涂鸦权限

```typescript
// 监听白板权限变化
classroom.state.boardPermission$.subscribe((hasPermission) => {
  if (hasPermission) {
    showBoardTools();
  } else {
    hideBoardTools();
  }
});
```
