# MiniMax M4 C02 原始交付复核

复核时间：2026-12-04 23:49，Asia/Shanghai。未给正式分数，原始代码未修改。

## 核心流程故障

每层第一名乘客通常由 `spawn` 生成 `delay=0`（`index.html:415`）。
`createPerson` 把其设为 `status='arriving'`、`walk=null`（`index.html:434`）。
`stepPerson` 只在 `p.delay>0` 且延迟到期时调用 `walkTo`
（`index.html:462`）；零延迟乘客永远不会开始行走，也不会变成 `waiting`。
调度器见队首仍为 `arriving` 时立即停止检查该层队列（`index.html:516`）。
因此，后续已进入 `waiting` 的乘客也不能获得电梯。

## 复核证据

- 页面启动成功，三部电梯、八层、人数生成及速度控件可见。
- 重置模拟场景，在 8 楼生成 6 人并使用 4 倍速度；持续观察后仍为
  候梯 6 人、乘梯 0 人、送达 0 人，电梯未离开 1 楼。
- 截图：`review-desktop.png`；控制台未观察到 error/warn。
- 独立运行原始 `createPerson`、`walkTo`、`stepPerson`、`dispatch` 函数，
  DOM 仅用空对象替代；20 秒模拟后第一人仍为 `arriving`、`walk=null`，
  第二人已为 `waiting`，电梯分配次数为 0。
- 独立检查：`node review-checks.js`；结果：`review-checks.json`。

页面能加载但核心乘客运输流程不能完成。悬停提示及完整多楼层运输验收未通过，
不能因为界面完整而记为全功能通过，也不将此内容缺陷归因于 API 技术失败。
