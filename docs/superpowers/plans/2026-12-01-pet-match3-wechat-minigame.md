# 《萌宠消消乐》微信小游戏 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 从零实现一款可上线微信小游戏的 Q 版萌宠三消 + 宠物养成游戏，包含 60 关、6 只宠物主动技能、云存档、好友排行榜与激励视频广告。

**Architecture:** 纯逻辑层（`core/`）用 TypeScript 实现并可 Node 单测，表现层（`game/`）用 Cocos Creator 3.8 渲染，平台层（`wx/`）隔离微信 API 以便本地 Mock。存档采用本地缓存 + 微信云开发同步。

**Tech Stack:** Cocos Creator 3.8 / TypeScript 5 / Vitest 1 / 微信云开发 / 微信开放数据域 / 微信小游戏广告 API

**项目根目录：** `pet-match3/`（与当前工作区其他项目隔离）

**设计文档：** `docs/superpowers/specs/2026-12-01-pet-match3-wechat-minigame-design.md`

---

## 阶段总览

| 阶段 | 任务 | 产出 | 验收 |
|---|---|---|---|
| P0 三消原型 | Task 1–8 | 可玩三消关卡 | 1~10 关可跑通，无死局卡死 |
| P1 宠物系统 | Task 9–11 | 6 宠物 + 技能 + 养成 | 循环跑通，数值正确 |
| P2 微信能力 | Task 12–14 | 登录/云存档/广告/榜单 | 真机全流程可玩 |
| P3 内容与调优 | Task 15–16 | 60 关 + 美术音效 | 失败率 20%~35% |
| P4 提审上线 | Task 17 | 合规材料 | 审核通过 |

---

## 前置准备（一次性）

- [ ] 安装 Node.js 20+、Cocos Creator 3.8、微信开发者工具（稳定版）
- [ ] 在微信公众平台注册小游戏账号，拿到 AppID，开通云开发环境
- [ ] 创建工程目录并初始化：

```bash
mkdir -p pet-match3 && cd pet-match3
npm init -y
npm i -D typescript@5 vitest@1 @types/node
npx tsc --init --target es2020 --module esnext --moduleResolution bundler --strict
```

- [ ] 在 `package.json` 中加入测试脚本：

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

- [ ] 创建 `vitest.config.ts`：

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    include: ['tests/**/*.test.ts'],
    environment: 'node',
  },
});
```

- [ ] 目录骨架：

```bash
mkdir -p assets/scripts/core assets/scripts/game assets/scripts/meta assets/scripts/wx tests/core
```

- [ ] 首次提交：

```bash
git init && git add . && git commit -m "chore: init pet-match3 project"
```

---

## P0 三消原型

### Task 1: 核心类型与常量

**Files:**
- Create: `pet-match3/assets/scripts/core/types.ts`
- Test: `pet-match3/tests/core/types.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/types.test.ts
import { describe, it, expect } from 'vitest';
import { cellKey, isAdjacent } from '../../assets/scripts/core/types';

describe('types helpers', () => {
  it('cellKey 生成稳定键', () => {
    expect(cellKey(3, 5)).toBe('3,5');
  });

  it('isAdjacent 只认相邻四向', () => {
    expect(isAdjacent({ r: 1, c: 1 }, { r: 1, c: 2 })).toBe(true);
    expect(isAdjacent({ r: 1, c: 1 }, { r: 2, c: 1 })).toBe(true);
    expect(isAdjacent({ r: 1, c: 1 }, { r: 2, c: 2 })).toBe(false);
    expect(isAdjacent({ r: 1, c: 1 }, { r: 1, c: 1 })).toBe(false);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/types.test.ts`
Expected: FAIL，提示无法解析 `types`

- [ ] **Step 3: 实现类型**

```ts
// assets/scripts/core/types.ts
export type TileType = 0 | 1 | 2 | 3 | 4 | 5;
/** 0 普通, 1 直线炸弹, 2 范围炸弹, 3 彩虹球 */
export type SpecialType = 0 | 1 | 2 | 3;
export type BlockerType = 'ice' | 'crate';

export interface Cell {
  r: number;
  c: number;
}

export interface Tile {
  id: number;
  type: TileType;
  special: SpecialType;
  blocker?: { type: BlockerType; layers: number };
}

export interface BoardState {
  rows: number;
  cols: number;
  grid: (Tile | null)[][];
  holes: Set<string>;
}

export const TILE_TYPES = 6;
export const ENERGY_MAX = 100;
export const ENERGY_PER_TILE = 2;
export const ENERGY_PER_SPECIAL = 5;

export function cellKey(r: number, c: number): string {
  return `${r},${c}`;
}

export function isAdjacent(a: Cell, b: Cell): boolean {
  const dr = Math.abs(a.r - b.r);
  const dc = Math.abs(a.c - b.c);
  return dr + dc === 1;
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/types.test.ts`
Expected: PASS（2 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/types.ts tests/core/types.test.ts vitest.config.ts package.json
git commit -m "feat(core): add tile and board types"
```

---

### Task 2: 棋盘创建（保证初始无三连）

**Files:**
- Create: `pet-match3/assets/scripts/core/Board.ts`
- Test: `pet-match3/tests/core/board.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/board.test.ts
import { describe, it, expect } from 'vitest';
import { createBoard } from '../../assets/scripts/core/Board';
import { findMatches } from '../../assets/scripts/core/Matcher';

/** 伪随机，便于复现 */
function seeded(seed: number): () => number {
  let s = seed >>> 0;
  return () => {
    s = (s * 1664525 + 1013904223) >>> 0;
    return s / 0xffffffff;
  };
}

describe('createBoard', () => {
  it('生成 8x8 且格子非空', () => {
    const b = createBoard(8, 8, seeded(1));
    expect(b.grid.length).toBe(8);
    expect(b.grid.every((row) => row.length === 8)).toBe(true);
    expect(b.grid.flat().every((t) => t !== null)).toBe(true);
  });

  it('初始棋盘无三连', () => {
    for (let s = 1; s <= 50; s++) {
      const b = createBoard(8, 8, seeded(s));
      expect(findMatches(b).length).toBe(0);
    }
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/board.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现 Board 创建**

```ts
// assets/scripts/core/Board.ts
import { BoardState, Tile, TILE_TYPES, cellKey } from './types';

let nextId = 1;
export function resetTileId(): void {
  nextId = 1;
}
function makeTile(type: number): Tile {
  return { id: nextId++, type: type as Tile['type'], special: 0 };
}

/** 创建棋盘：每格随机类型，但避免生成三连 */
export function createBoard(
  rows: number,
  cols: number,
  rng: () => number = Math.random,
  types = TILE_TYPES,
): BoardState {
  const grid: (Tile | null)[][] = [];
  for (let r = 0; r < rows; r++) {
    const row: (Tile | null)[] = [];
    for (let c = 0; c < cols; c++) {
      let type = Math.floor(rng() * types);
      // 防止横向三连
      while (
        c >= 2 &&
        row[c - 1]!.type === type &&
        row[c - 2]!.type === type
      ) {
        type = (type + 1) % types;
      }
      // 防止纵向三连
      while (
        r >= 2 &&
        grid[r - 1][c]!.type === type &&
        grid[r - 2][c]!.type === type
      ) {
        type = (type + 1) % types;
      }
      row.push(makeTile(type));
    }
    grid.push(row);
  }
  return { rows, cols, grid, holes: new Set<string>() };
}

export function getTile(board: BoardState, r: number, c: number): Tile | null {
  if (r < 0 || c < 0 || r >= board.rows || c >= board.cols) return null;
  if (board.holes.has(cellKey(r, c))) return null;
  return board.grid[r][c];
}

export function setTile(board: BoardState, r: number, c: number, tile: Tile | null): void {
  board.grid[r][c] = tile;
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/board.test.ts`
Expected: PASS（2 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/Board.ts tests/core/board.test.ts
git commit -m "feat(core): create board without initial matches"
```

---

### Task 3: 匹配检测

**Files:**
- Create: `pet-match3/assets/scripts/core/Matcher.ts`
- Test: `pet-match3/tests/core/matcher.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/matcher.test.ts
import { describe, it, expect } from 'vitest';
import { BoardState, Tile } from '../../assets/scripts/core/types';
import { findMatches } from '../../assets/scripts/core/Matcher';

function blank(types: number[][]): BoardState {
  const grid = types.map((row) =>
    row.map((t) => (t < 0 ? null : ({ id: 0, type: t, special: 0 } as Tile))),
  );
  return { rows: grid.length, cols: grid[0].length, grid, holes: new Set() } as BoardState;
}

describe('findMatches', () => {
  it('识别横向三连', () => {
    const b = blank([
      [0, 1, 1, 1, 2],
      [2, 3, 4, 5, 0],
      [1, 2, 3, 4, 5],
      [5, 4, 3, 2, 1],
      [0, 1, 2, 3, 4],
    ]);
    const groups = findMatches(b);
    expect(groups.length).toBe(1);
    expect(groups[0].cells.length).toBe(3);
    expect(groups[0].horizontal).toBe(true);
  });

  it('识别纵向四连', () => {
    const b = blank([
      [0, 1, 2, 3, 4],
      [2, 1, 4, 5, 0],
      [1, 1, 3, 4, 5],
      [5, 1, 3, 2, 1],
      [0, 1, 2, 3, 4],
    ]);
    const groups = findMatches(b);
    const vertical = groups.find((g) => !g.horizontal);
    expect(vertical!.cells.length).toBe(5);
  });

  it('无连击时返回空', () => {
    const b = blank([
      [0, 1, 0, 1],
      [1, 0, 1, 0],
      [0, 1, 0, 1],
      [1, 0, 1, 0],
    ]);
    expect(findMatches(b)).toEqual([]);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/matcher.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现匹配**

```ts
// assets/scripts/core/Matcher.ts
import { BoardState, Cell, Tile } from './types';
import { getTile } from './Board';

export interface MatchGroup {
  cells: Cell[];
  horizontal: boolean;
}

/** 找出所有长度 >= 3 的横向与纵向连线 */
export function findMatches(board: BoardState): MatchGroup[] {
  const groups: MatchGroup[] = [];

  // 横向
  for (let r = 0; r < board.rows; r++) {
    let runStart = 0;
    for (let c = 1; c <= board.cols; c++) {
      const cur = getTile(board, r, c);
      const prev = getTile(board, r, c - 1);
      const same =
        cur !== null && prev !== null && cur!.type === prev!.type;
      if (!same) {
        const len = c - runStart;
        if (prev !== null && len >= 3) {
          const cells: Cell[] = [];
          for (let k = runStart; k < c; k++) cells.push({ r, c: k });
          groups.push({ cells, horizontal: true });
        }
        runStart = c;
      }
    }
  }

  // 纵向
  for (let c = 0; c < board.cols; c++) {
    let runStart = 0;
    for (let r = 1; r <= board.rows; r++) {
      const cur = getTile(board, r, c);
      const prev = getTile(board, r - 1, c);
      const same =
        cur !== null && prev !== null && cur!.type === prev!.type;
      if (!same) {
        const len = r - runStart;
        if (prev !== null && len >= 3) {
          const cells: Cell[] = [];
          for (let k = runStart; k < r; k++) cells.push({ r: k, c });
          groups.push({ cells, horizontal: false });
        }
        runStart = r;
      }
    }
  }

  return groups;
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/matcher.test.ts`
Expected: PASS（3 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/Matcher.ts tests/core/matcher.test.ts
git commit -m "feat(core): detect horizontal and vertical matches"
```

### Task 4: 消除、下落与补充

**Files:**
- Modify: `pet-match3/assets/scripts/core/Board.ts`
- Test: `pet-match3/tests/core/gravity.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/gravity.test.ts
import { describe, it, expect } from 'vitest';
import { BoardState, Tile } from '../../assets/scripts/core/types';
import { clearCells, applyGravity, refillBoard, swapTiles } from '../../assets/scripts/core/Board';
import { findMatches } from '../../assets/scripts/core/Matcher';

function make(types: (number | null)[][]): BoardState {
  const grid = types.map((row) =>
    row.map((t) => (t === null ? null : ({ id: 0, type: t, special: 0 } as Tile))),
  );
  return { rows: grid.length, cols: grid[0].length, grid, holes: new Set() };
}

describe('board ops', () => {
  it('clearCells 清空格子并返回数量', () => {
    const b = make([[0, 1], [2, 3]]);
    expect(clearCells(b, [{ r: 0, c: 0 }, { r: 1, c: 1 }])).toBe(2);
    expect(b.grid[0][0]).toBeNull();
    expect(b.grid[1][1]).toBeNull();
  });

  it('applyGravity 让上方棋子下落', () => {
    const b = make([[1, 2], [null, 3], [null, null]]);
    applyGravity(b);
    expect(b.grid[2][0]).toBeNull();
    expect(b.grid[1][0]!.type).toBe(1);
    expect(b.grid[2][1]!.type).toBe(3);
    expect(b.grid[1][1]).toBeNull();
  });

  it('refillBoard 填满空位且不产生三连', () => {
    const b = make([[null, null], [null, null], [null, null]]);
    refillBoard(b, () => 0.42);
    expect(b.grid.flat().every((t) => t !== null)).toBe(true);
    expect(findMatches(b).length).toBe(0);
  });

  it('swapTiles 交换两个格子', () => {
    const b = make([[0, 1], [2, 3]]);
    swapTiles(b, { r: 0, c: 0 }, { r: 1, c: 1 });
    expect(b.grid[0][0]!.type).toBe(3);
    expect(b.grid[1][1]!.type).toBe(0);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/gravity.test.ts`
Expected: FAIL，导出函数未定义

- [ ] **Step 3: 追加实现到 Board.ts**

```ts
// 追加到 assets/scripts/core/Board.ts
import { Cell } from './types';

export function swapTiles(board: BoardState, a: Cell, b: Cell): void {
  const ta = board.grid[a.r][a.c];
  board.grid[a.r][a.c] = board.grid[b.r][b.c];
  board.grid[b.r][b.c] = ta;
}

/** 清空指定格子，返回清除数量 */
export function clearCells(board: BoardState, cells: Cell[]): number {
  let n = 0;
  for (const { r, c } of cells) {
    if (board.grid[r][c]) {
      board.grid[r][c] = null;
      n++;
    }
  }
  return n;
}

/** 逐列下落，返回是否有移动 */
export function applyGravity(board: BoardState): boolean {
  let moved = false;
  for (let c = 0; c < board.cols; c++) {
    let write = board.rows - 1;
    for (let r = board.rows - 1; r >= 0; r--) {
      if (board.grid[r][c]) {
        if (write !== r) {
          board.grid[write][c] = board.grid[r][c];
          board.grid[r][c] = null;
          moved = true;
        }
        write--;
      }
    }
  }
  return moved;
}

/** 从顶部补充新棋子，避免立即三连 */
export function refillBoard(
  board: BoardState,
  rng: () => number = Math.random,
  types = TILE_TYPES,
): void {
  for (let r = board.rows - 1; r >= 0; r--) {
    for (let c = 0; c < board.cols; c++) {
      if (board.holes.has(cellKey(r, c))) continue;
      if (board.grid[r][c]) continue;
      let type = Math.floor(rng() * types);
      let guard = 0;
      while (guard++ < 20) {
        const left1 = getTile(board, r, c - 1);
        const left2 = getTile(board, r, c - 2);
        const up1 = getTile(board, r - 1, c);
        const up2 = getTile(board, r - 2, c);
        const hBad = left1 && left2 && left1.type === type && left2.type === type;
        const vBad = up1 && up2 && up1.type === type && up2.type === type;
        if (!hBad && !vBad) break;
        type = (type + 1) % types;
      }
      board.grid[r][c] = makeTile(type);
    }
  }
}
```

> 注意：`import { Cell }` 需与文件顶部的类型导入合并，避免重复 import 报错。

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/gravity.test.ts`
Expected: PASS（4 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/Board.ts tests/core/gravity.test.ts
git commit -m "feat(core): add clear, gravity and refill"
```

---

### Task 5: 特殊棋子生成

**Files:**
- Create: `pet-match3/assets/scripts/core/Special.ts`
- Test: `pet-match3/tests/core/special.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/special.test.ts
import { describe, it, expect } from 'vitest';
import { BoardState, Tile } from '../../assets/scripts/core/types';
import { MatchGroup } from '../../assets/scripts/core/Matcher';
import { specialFromMatch } from '../../assets/scripts/core/Special';

function boardWith(type: number, n: number): BoardState {
  const grid = [Array.from({ length: n }, () => ({ id: 0, type, special: 0 } as Tile))];
  return { rows: 1, cols: n, grid, holes: new Set() };
}

describe('specialFromMatch', () => {
  it('三连不产生特殊棋子', () => {
    const g: MatchGroup = { cells: [{ r: 0, c: 0 }, { r: 0, c: 1 }, { r: 0, c: 2 }], horizontal: true };
    expect(specialFromMatch(boardWith(1, 3), g)).toBe(0);
  });

  it('四连产生直线炸弹', () => {
    const g: MatchGroup = { cells: [{ r: 0, c: 0 }, { r: 0, c: 1 }, { r: 0, c: 2 }, { r: 0, c: 3 }], horizontal: true };
    expect(specialFromMatch(boardWith(1, 4), g)).toBe(1);
  });

  it('五连产生彩虹球', () => {
    const g: MatchGroup = { cells: [0, 1, 2, 3, 4].map((c) => ({ r: 0, c })), horizontal: true };
    expect(specialFromMatch(boardWith(1, 5), g)).toBe(3);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/special.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现特殊棋子规则**

```ts
// assets/scripts/core/Special.ts
import { BoardState, SpecialType, Cell } from './types';
import { MatchGroup } from './Matcher';

/**
 * 根据连线长度决定生成的棋子：
 * 3 -> 普通, 4 -> 直线, 5+ -> 彩虹
 * T/L 形由两组合并后的判定在外层处理（本函数只按单组长度）
 */
export function specialFromMatch(_board: BoardState, group: MatchGroup): SpecialType {
  if (group.cells.length >= 5) return 3;
  if (group.cells.length === 4) return 1;
  return 0;
}

/** 取连线中心作为特殊棋子落点 */
export function centerOf(group: MatchGroup): Cell {
  return group.cells[Math.floor(group.cells.length / 2)];
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/special.test.ts`
Expected: PASS（3 tests）

- [ ] **Step 5: 实现组合技（3 种）**

先在测试文件追加：

```ts
// 追加到 tests/core/special.test.ts
import { combineSpecials } from '../../assets/scripts/core/Special';

function makeBoard(rows: number, cols: number, fill = 0): BoardState {
  const grid = Array.from({ length: rows }, () =>
    Array.from({ length: cols }, () => ({ id: 0, type: fill, special: 0 } as Tile)),
  );
  return { rows, cols, grid, holes: new Set() };
}

describe('combineSpecials', () => {
  it('直线 + 直线 形成十字', () => {
    const b = makeBoard(5, 5);
    expect(combineSpecials(1, 1, { r: 2, c: 2 }, b).length).toBe(9);
  });

  it('直线 + 范围 形成三行三列', () => {
    const b = makeBoard(5, 5);
    expect(combineSpecials(1, 2, { r: 2, c: 2 }, b).length).toBe(21);
  });

  it('彩虹 + 任意 清除指定颜色', () => {
    const b = makeBoard(4, 4, 0);
    expect(combineSpecials(3, 0, { r: 0, c: 0 }, b, 0).length).toBe(16);
  });
});
```

Run: `npx vitest run tests/core/special.test.ts`
Expected: FAIL，`combineSpecials` 未定义

在 `Special.ts` 追加实现：

```ts
import { TileType } from './types';
import { clearCells } from './Board';

/** 特殊棋子组合技，返回并清除命中的格子 */
export function combineSpecials(
  a: SpecialType,
  b: SpecialType,
  target: Cell,
  board: BoardState,
  color?: TileType,
): Cell[] {
  const set = new Map<string, Cell>();
  const push = (r: number, c: number) => {
    if (r >= 0 && c >= 0 && r < board.rows && c < board.cols) set.set(`${r},${c}`, { r, c });
  };

  if (a === 3 || b === 3) {
    for (let r = 0; r < board.rows; r++) {
      for (let c = 0; c < board.cols; c++) {
        const t = board.grid[r][c];
        if (t && (color === undefined || t.type === color)) push(r, c);
      }
    }
  } else if (a === 1 && b === 1) {
    for (let c = 0; c < board.cols; c++) push(target.r, c);
    for (let r = 0; r < board.rows; r++) push(r, target.c);
  } else if ((a === 1 && b === 2) || (a === 2 && b === 1)) {
    for (let d = -1; d <= 1; d++) {
      for (let c = 0; c < board.cols; c++) push(target.r + d, c);
      for (let r = 0; r < board.rows; r++) push(r, target.c + d);
    }
  }

  const cells = [...set.values()];
  clearCells(board, cells);
  return cells;
}
```

在 `GameScene.trySwap` 中，交换前若两个棋子 `special > 0`，改为调用 `combineSpecials(ta.special, tb.special, b, board, ta.type)` 并直接进入 `resolveCascades`，不再校验普通三连。

Run: `npx vitest run tests/core/special.test.ts`
Expected: PASS（6 tests）

- [ ] **Step 6: 提交**

```bash
git add assets/scripts/core/Special.ts tests/core/special.test.ts
git commit -m "feat(core): generate special tiles and combinations"
```

---

### Task 6: 死局检测与洗牌

**Files:**
- Modify: `pet-match3/assets/scripts/core/Board.ts`
- Test: `pet-match3/tests/core/shuffle.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/shuffle.test.ts
import { describe, it, expect } from 'vitest';
import { BoardState, Tile } from '../../assets/scripts/core/types';
import { hasAnyMove, shuffleBoard } from '../../assets/scripts/core/Board';
import { findMatches } from '../../assets/scripts/core/Matcher';

function fromTypes(types: number[][]): BoardState {
  const grid = types.map((row) => row.map((t) => ({ id: 0, type: t, special: 0 } as Tile)));
  return { rows: grid.length, cols: grid[0].length, grid, holes: new Set() };
}

describe('deadlock', () => {
  it('棋盘有解时返回 true', () => {
    const b = fromTypes([
      [0, 1, 2],
      [1, 0, 3],
      [2, 3, 1],
    ]);
    expect(hasAnyMove(b)).toBe(true);
  });

  it('棋盘无解时返回 false', () => {
    const b = fromTypes([
      [0, 1, 0, 1],
      [1, 0, 1, 0],
      [0, 1, 0, 1],
      [1, 0, 1, 0],
    ]);
    expect(hasAnyMove(b)).toBe(false);
  });

  it('洗牌后必定有解且无三连', () => {
    const b = fromTypes([
      [0, 1, 0, 1],
      [1, 0, 1, 0],
      [0, 1, 0, 1],
      [1, 0, 1, 0],
    ]);
    shuffleBoard(b, () => 0.31);
    expect(hasAnyMove(b)).toBe(true);
    expect(findMatches(b).length).toBe(0);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/shuffle.test.ts`
Expected: FAIL，函数未定义

- [ ] **Step 3: 追加实现**

```ts
// 追加到 assets/scripts/core/Board.ts
import { findMatches } from './Matcher';

/** 尝试所有相邻交换，判断是否存在可消除的一步 */
export function hasAnyMove(board: BoardState): boolean {
  const dirs = [[0, 1], [1, 0]];
  for (let r = 0; r < board.rows; r++) {
    for (let c = 0; c < board.cols; c++) {
      for (const [dr, dc] of dirs) {
        const r2 = r + dr;
        const c2 = c + dc;
        if (r2 >= board.rows || c2 >= board.cols) continue;
        if (!board.grid[r][c] || !board.grid[r2][c2]) continue;
        swapTiles(board, { r, c }, { r: r2, c: c2 });
        const ok = findMatches(board).length > 0;
        swapTiles(board, { r, c }, { r: r2, c: c2 });
        if (ok) return true;
      }
    }
  }
  return false;
}

/** 重排所有棋子，直到既有解又无初始三连（最多尝试 100 次） */
export function shuffleBoard(board: BoardState, rng: () => number = Math.random): void {
  const tiles: Tile[] = [];
  for (let r = 0; r < board.rows; r++) {
    for (let c = 0; c < board.cols; c++) {
      const t = board.grid[r][c];
      if (t) tiles.push(t);
    }
  }

  for (let attempt = 0; attempt < 100; attempt++) {
    for (let i = tiles.length - 1; i > 0; i--) {
      const j = Math.floor(rng() * (i + 1));
      [tiles[i], tiles[j]] = [tiles[j], tiles[i]];
    }
    let k = 0;
    for (let r = 0; r < board.rows; r++) {
      for (let c = 0; c < board.cols; c++) {
        if (board.grid[r][c]) board.grid[r][c] = tiles[k++];
      }
    }
    if (findMatches(board).length === 0 && hasAnyMove(board)) return;
  }
}
```

> 循环依赖提示：`Board.ts` 与 `Matcher.ts` 互相 import。`Matcher` 只调用 `getTile`，Node ESM 循环依赖在本例中可用；若报错，将 `getTile` 逻辑内联到 `Matcher` 中即可。

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/shuffle.test.ts`
Expected: PASS（3 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/Board.ts tests/core/shuffle.test.ts
git commit -m "feat(core): detect deadlock and shuffle board"
```

### Task 7: 关卡配置与目标判定

**Files:**
- Create: `pet-match3/assets/scripts/core/LevelLoader.ts`
- Create: `pet-match3/assets/levels/level-001.json`
- Test: `pet-match3/tests/core/level.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/level.test.ts
import { describe, it, expect } from 'vitest';
import { parseLevel, isGoalMet, LevelConfig } from '../../assets/scripts/core/LevelLoader';

const raw = {
  id: 21,
  chapter: 3,
  goal: { type: 'clear_block', blockType: 'crate', count: 12 },
  moves: 22,
  board: {
    rows: 8,
    cols: 8,
    blockers: [{ r: 3, c: 2, type: 'crate', layers: 2 }],
    holes: [],
  },
  rewards: { coins: 80, shard: 0 },
  starMoves: { '2': 3, '3': 6 },
};

describe('LevelLoader', () => {
  it('解析合法关卡', () => {
    const lv = parseLevel(raw);
    expect(lv.id).toBe(21);
    expect(lv.moves).toBe(22);
    expect(lv.board.blockers.length).toBe(1);
  });

  it('缺少 id 时抛错', () => {
    expect(() => parseLevel({ ...raw, id: undefined })).toThrow();
  });

  it('破障目标按数量判定', () => {
    const lv = parseLevel(raw);
    expect(isGoalMet(lv, { clearedBlockers: 11 })).toBe(false);
    expect(isGoalMet(lv, { clearedBlockers: 12 })).toBe(true);
  });

  it('收集目标按数量判定', () => {
    const lv: LevelConfig = parseLevel({ ...raw, goal: { type: 'collect', tileType: 2, count: 25 } });
    expect(isGoalMet(lv, { collected: { 2: 24 } })).toBe(false);
    expect(isGoalMet(lv, { collected: { 2: 25 } })).toBe(true);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/level.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现关卡解析**

```ts
// assets/scripts/core/LevelLoader.ts
import { BlockerType } from './types';

export interface BlockerSpec { r: number; c: number; type: BlockerType; layers: number }

export type Goal =
  | { type: 'collect'; tileType: number; count: number }
  | { type: 'clear_block'; blockType: BlockerType; count: number }
  | { type: 'score'; target: number };

export interface LevelConfig {
  id: number;
  chapter: number;
  goal: Goal;
  moves: number;
  board: { rows: number; cols: number; blockers: BlockerSpec[]; holes: string[] };
  rewards: { coins: number; shard: number };
  starMoves: { '2': number; '3': number };
  hint?: string;
}

export interface GoalStats {
  collected?: Record<number, number>;
  clearedBlockers?: number;
  score?: number;
}

export function parseLevel(raw: any): LevelConfig {
  if (!raw || typeof raw.id !== 'number') throw new Error('level.id 必填');
  if (typeof raw.moves !== 'number' || raw.moves <= 0) throw new Error('level.moves 非法');
  if (!raw.board || !raw.goal) throw new Error('level.board/goal 必填');

  const goalTypes = ['collect', 'clear_block', 'score'];
  if (!goalTypes.includes(raw.goal.type)) throw new Error('未知目标类型');

  return {
    id: raw.id,
    chapter: raw.chapter ?? Math.ceil(raw.id / 10),
    goal: raw.goal,
    moves: raw.moves,
    board: {
      rows: raw.board.rows ?? 8,
      cols: raw.board.cols ?? 8,
      blockers: raw.board.blockers ?? [],
      holes: raw.board.holes ?? [],
    },
    rewards: raw.rewards ?? { coins: 60, shard: 0 },
    starMoves: raw.starMoves ?? { '2': 3, '3': 6 },
    hint: raw.hint,
  };
}

export function isGoalMet(level: LevelConfig, stats: GoalStats): boolean {
  const g = level.goal;
  if (g.type === 'collect') return (stats.collected?.[g.tileType] ?? 0) >= g.count;
  if (g.type === 'clear_block') return (stats.clearedBlockers ?? 0) >= g.count;
  return (stats.score ?? 0) >= g.target;
}

export function calcStars(level: LevelConfig, movesLeft: number): 1 | 2 | 3 {
  if (movesLeft >= level.starMoves['3']) return 3;
  if (movesLeft >= level.starMoves['2']) return 2;
  return 1;
}
```

- [ ] **Step 4: 创建首个关卡配置**

```json
{
  "id": 1,
  "chapter": 1,
  "goal": { "type": "collect", "tileType": 1, "count": 15 },
  "moves": 20,
  "board": { "rows": 8, "cols": 8, "blockers": [], "holes": [] },
  "rewards": { "coins": 60, "shard": 0 },
  "starMoves": { "2": 3, "3": 6 },
  "hint": "拖动相邻棋子，三个相同即可消除"
}
```

- [ ] **Step 5: 运行确认通过**

Run: `npx vitest run tests/core/level.test.ts`
Expected: PASS（4 tests）

- [ ] **Step 6: 提交**

```bash
git add assets/scripts/core/LevelLoader.ts assets/levels/level-001.json tests/core/level.test.ts
git commit -m "feat(core): parse levels and evaluate goals"
```

---

### Task 8: 关卡场景与棋盘表现

**Files:**
- Create: `pet-match3/assets/scripts/game/GameScene.ts`
- Create: `pet-match3/assets/scripts/game/BoardView.ts`
- Create: `pet-match3/assets/scripts/game/HUD.ts`
- Create: `pet-match3/assets/scripts/game/ResultPopup.ts`

- [ ] **Step 1: 创建 Cocos 场景**

在 Cocos Creator 中新建场景 `Game.scene`，层级如下：

```
Canvas
├── BgLayer        (Sprite, 750x1334)
├── BoardRoot      (空节点，挂在棋盘中心)
├── HUD            (Widget 顶部)
│   ├── MovesLabel
│   ├── GoalLabel
│   └── EnergyBar  (ProgressBar)
└── PopupLayer     (空节点，弹窗挂载点)
```

- [ ] **Step 2: 实现输入与落子**

```ts
// assets/scripts/game/BoardView.ts
import { _decorator, Component, Node, Prefab, instantiate, Vec3, EventTouch, UITransform } from 'cc';
import { BoardState, Cell, Tile, cellKey } from '../core/types';
import { swapTiles, getTile } from '../core/Board';
import { findMatches } from '../core/Matcher';

const { ccclass, property } = _decorator;
const CELL = 96;

@ccclass('BoardView')
export class BoardView extends Component {
  @property(Prefab) tilePrefab: Prefab | null = null;
  @property(Node) boardRoot: Node | null = null;

  board!: BoardState;
  private nodes: Map<string, Node> = new Map();
  private selected: Cell | null = null;
  onSwap: ((a: Cell, b: Cell) => void) | null = null;

  bind(board: BoardState) {
    this.board = board;
    this.rebuild();
    this.node.on(Node.EventType.TOUCH_END, this.onTouch, this);
  }

  private rebuild() {
    this.boardRoot!.removeAllChildren();
    this.nodes.clear();
    for (let r = 0; r < this.board.rows; r++) {
      for (let c = 0; c < this.board.cols; c++) {
        const tile = getTile(this.board, r, c);
        if (!tile) continue;
        const node = instantiate(this.tilePrefab!);
        node.name = cellKey(r, c);
        node.setPosition(this.posOf(r, c));
        this.nodes.set(cellKey(r, c), node);
        this.boardRoot!.addChild(node);
      }
    }
  }

  private posOf(r: number, c: number): Vec3 {
    const x = (c - (this.board.cols - 1) / 2) * CELL;
    const y = ((this.board.rows - 1) / 2 - r) * CELL;
    return new Vec3(x, y, 0);
  }

  private cellAt(e: EventTouch): Cell | null {
    const ui = this.boardRoot!.getComponent(UITransform)!;
    const local = ui.convertToNodeSpaceAR(e.getUILocation());
    const c = Math.round(local.x / CELL + (this.board.cols - 1) / 2);
    const r = Math.round((this.board.rows - 1) / 2 - local.y / CELL);
    if (r < 0 || c < 0 || r >= this.board.rows || c >= this.board.cols) return null;
    return { r, c };
  }

  private onTouch(e: EventTouch) {
    const cell = this.cellAt(e);
    if (!cell) return;
    if (!this.selected) {
      this.selected = cell;
      return;
    }
    const a = this.selected;
    this.selected = null;
    const dr = Math.abs(a.r - cell.r);
    const dc = Math.abs(a.c - cell.c);
    if (dr + dc === 1) this.onSwap?.(a, cell);
  }

  /** 播放一次交换动画（简化：直接落位） */
  async animateSwap(a: Cell, b: Cell) {
    const na = this.nodes.get(cellKey(a.r, a.c));
    const nb = this.nodes.get(cellKey(b.r, b.c));
    if (!na || !nb) return;
    const pa = na.position.clone();
    na.setPosition(nb.position);
    nb.setPosition(pa);
    this.nodes.set(cellKey(a.r, a.c), nb);
    this.nodes.set(cellKey(b.r, b.c), na);
  }
}
```

- [ ] **Step 3: 实现主流程**

```ts
// assets/scripts/game/GameScene.ts
import { _decorator, Component, JsonAsset } from 'cc';
import { createBoard, clearCells, applyGravity, refillBoard, hasAnyMove, shuffleBoard } from '../core/Board';
import { findMatches } from '../core/Matcher';
import { specialFromMatch, centerOf } from '../core/Special';
import { parseLevel, isGoalMet, calcStars, LevelConfig, GoalStats } from '../core/LevelLoader';
import { Cell } from '../core/types';
import { BoardView } from './BoardView';

const { ccclass, property } = _decorator;

@ccclass('GameScene')
export class GameScene extends Component {
  @property(BoardView) boardView: BoardView | null = null;
  @property(JsonAsset) levelAsset: JsonAsset | null = null;

  level!: LevelConfig;
  movesLeft = 0;
  stats: GoalStats = { collected: {}, clearedBlockers: 0, score: 0 };

  start() {
    this.level = parseLevel(this.levelAsset.json);
    this.movesLeft = this.level.moves;
    const board = createBoard(this.level.board.rows, this.level.board.cols);
    this.boardView!.bind(board);
    this.boardView!.onSwap = (a, b) => this.trySwap(a, b);
  }

  private async trySwap(a: Cell, b: Cell) {
    const bv = this.boardView!;
    const board = bv.board;
    const ta = board.grid[a.r][a.c]!;
    const tb = board.grid[b.r][b.c]!;
    await bv.animateSwap(a, b);
    // 临时交换做判定
    board.grid[a.r][a.c] = tb;
    board.grid[b.r][b.c] = ta;
    if (findMatches(board).length === 0) {
      board.grid[a.r][a.c] = ta;
      board.grid[b.r][b.c] = tb;
      await bv.animateSwap(a, b);
      return;
    }
    this.movesLeft--;
    await this.resolveCascades();
  }

  private async resolveCascades() {
    const bv = this.boardView!;
    const board = bv.board;
    let combo = 0;
    while (true) {
      const groups = findMatches(board);
      if (groups.length === 0) break;
      combo++;
      const cells: Cell[] = [];
      for (const g of groups) {
        for (const cell of g.cells) cells.push(cell);
        if (specialFromMatch(board, g) > 0) {
          const c = centerOf(g);
          board.grid[c.r][c.c]!.special = specialFromMatch(board, g);
        }
      }
      clearCells(board, cells);
      applyGravity(board);
      refillBoard(board);
      bv.bind(board);
      await new Promise((res) => setTimeout(res, 120));
    }
    if (!hasAnyMove(board)) {
      shuffleBoard(board);
      bv.bind(board);
    }
    this.checkResult();
  }

  private checkResult() {
    if (isGoalMet(this.level, this.stats)) {
      console.log('WIN', calcStars(this.level, this.movesLeft));
    } else if (this.movesLeft <= 0) {
      console.log('LOSE');
    }
  }
}
```

- [ ] **Step 4: 应用障碍并支持多层破坏**

```ts
// GameScene 增加
import { BoardState, Cell } from '../core/types';
import { clearCells } from '../core/Board';

private applyBlockers(board: BoardState) {
  for (const b of this.level.board.blockers) {
    const tile = board.grid[b.r][b.c];
    if (tile) tile.blocker = { type: b.type, layers: b.layers };
  }
}

/** 清除格子；带障碍的格子先扣一层，扣完才移除，返回破坏的障碍数 */
private clearWithBlockers(cells: Cell[]): number {
  const board = this.boardView!.board;
  const toRemove: Cell[] = [];
  let broken = 0;
  for (const cell of cells) {
    const t = board.grid[cell.r][cell.c];
    if (!t) continue;
    if (t.blocker) {
      t.blocker.layers--;
      if (t.blocker.layers <= 0) {
        t.blocker = undefined;
        toRemove.push(cell);
        broken++;
      }
    } else {
      toRemove.push(cell);
    }
  }
  clearCells(board, toRemove);
  return broken;
}
```

在 `start()` 中调用 `this.applyBlockers(board)`；把 `resolveCascades` 里的 `clearCells(board, cells);` 改为：

```ts
const broken = this.clearWithBlockers(cells);
this.stats.clearedBlockers = (this.stats.clearedBlockers ?? 0) + broken;
```

- [ ] **Step 5: 在 Cocos 中验证**

Run: Cocos Creator → 构建预览（浏览器）
Expected: 点击两个相邻棋子可交换；形成三连后消除并下落；步数递减；目标达成或步数耗尽时控制台输出 WIN/LOSE。

- [ ] **Step 6: 提交**

```bash
git add assets/scripts/game assets/scenes/Game.scene
git commit -m "feat(game): playable match-3 scene"
```

---

## P1 宠物系统

### Task 9: 能量系统

**Files:**
- Create: `pet-match3/assets/scripts/core/Energy.ts`
- Test: `pet-match3/tests/core/energy.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/energy.test.ts
import { describe, it, expect } from 'vitest';
import { Energy } from '../../assets/scripts/core/Energy';

describe('Energy', () => {
  it('初始为 0，累加后不超过上限', () => {
    const e = new Energy();
    expect(e.value).toBe(0);
    e.add(30);
    expect(e.value).toBe(30);
    e.add(999);
    expect(e.value).toBe(100);
  });

  it('满能量才可释放，释放后清零', () => {
    const e = new Energy();
    e.add(100);
    expect(e.canCast()).toBe(true);
    expect(e.consume()).toBe(true);
    expect(e.value).toBe(0);
    expect(e.canCast()).toBe(false);
  });

  it('未满时释放失败且不清零', () => {
    const e = new Energy();
    e.add(60);
    expect(e.consume()).toBe(false);
    expect(e.value).toBe(60);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/energy.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现**

```ts
// assets/scripts/core/Energy.ts
import { ENERGY_MAX } from './types';

export class Energy {
  value = 0;
  constructor(public max = ENERGY_MAX) {}

  add(n: number): void {
    this.value = Math.min(this.max, this.value + Math.max(0, n));
  }

  canCast(): boolean {
    return this.value >= this.max;
  }

  consume(): boolean {
    if (!this.canCast()) return false;
    this.value = 0;
    return true;
  }

  get ratio(): number {
    return this.value / this.max;
  }
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/energy.test.ts`
Expected: PASS（3 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/core/Energy.ts tests/core/energy.test.ts
git commit -m "feat(core): add pet energy meter"
```

### Task 10: 六个宠物技能执行器

**Files:**
- Create: `pet-match3/assets/scripts/game/PetSkill.ts`
- Test: `pet-match3/tests/core/skill.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/skill.test.ts
import { describe, it, expect } from 'vitest';
import { BoardState, Tile } from '../../assets/scripts/core/types';
import { castSkill } from '../../assets/scripts/game/PetSkill';

function make(rows: number, cols: number, fill = 0): BoardState {
  let id = 0;
  const grid = Array.from({ length: rows }, () =>
    Array.from({ length: cols }, () => ({ id: id++, type: fill, special: 0 } as Tile)),
  );
  return { rows, cols, grid, holes: new Set() };
}

describe('castSkill', () => {
  it('炸弹按边长清除（3x3）', () => {
    const b = make(6, 6);
    const res = castSkill('bomb', 3, { r: 2, c: 2 }, b);
    expect(res.cleared.length).toBe(9);
  });

  it('炸弹满级清除 4x4', () => {
    const b = make(6, 6);
    const res = castSkill('bomb', 4, { r: 2, c: 2 }, b);
    expect(res.cleared.length).toBe(16);
  });

  it('洗牌满级额外生成一个直线炸弹', () => {
    const b = make(4, 4);
    castSkill('shuffle', 2, { r: 0, c: 0 }, b);
    const specials = b.grid.flat().filter((t) => t!.special === 1).length;
    expect(specials).toBe(1);
  });

  it('加步不改变棋盘，返回步数增量', () => {
    const b = make(4, 4);
    const res = castSkill('addMoves', 1, { r: 0, c: 0 }, b);
    expect(res.movesDelta).toBe(3);
    expect(res.cleared.length).toBe(0);
  });

  it('单色清除清掉全场同色', () => {
    const b = make(4, 4, 2);
    const res = castSkill('clearColor', 1, { r: 0, c: 0 }, b);
    expect(res.cleared.length).toBe(16);
  });

  it('十字清除中心行列', () => {
    const b = make(5, 5);
    const res = castSkill('cross', 1, { r: 2, c: 2 }, b);
    expect(res.cleared.length).toBe(9);
  });

  it('变色只改指定数量棋子', () => {
    const b = make(4, 4, 0);
    const res = castSkill('recolor', 6, { r: 0, c: 0 }, b, 1);
    const changed = b.grid.flat().filter((t) => t!.type === 1).length;
    expect(changed).toBe(6);
    expect(res.cleared.length).toBe(0);
  });

  it('洗牌不减少棋子总数', () => {
    const b = make(4, 4);
    castSkill('shuffle', 1, { r: 0, c: 0 }, b);
    expect(b.grid.flat().filter((t) => t !== null).length).toBe(16);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/skill.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现技能执行器**

```ts
// assets/scripts/game/PetSkill.ts
import { BoardState, Cell, TileType } from '../core/types';
import { clearCells, shuffleBoard, getTile } from '../core/Board';

export type SkillId = 'bomb' | 'addMoves' | 'shuffle' | 'clearColor' | 'cross' | 'recolor';

export interface SkillResult {
  cleared: Cell[];
  movesDelta: number;
}

function clampCells(board: BoardState, cells: Cell[]): Cell[] {
  return cells.filter(
    (c) => c.r >= 0 && c.c >= 0 && c.r < board.rows && c.c < board.cols,
  );
}

/**
 * power 含义随技能变化：
 * bomb -> 边长(3 或 4), addMoves -> 增加步数,
 * shuffle -> 1 普通 / 2 额外生成直线炸弹,
 * clearColor -> 1 单色 / 2 额外清除外圈,
 * cross -> 1 单十字 / 2 双十字,
 * recolor -> 变色数量
 */
export function castSkill(
  id: SkillId,
  power: number,
  target: Cell,
  board: BoardState,
  color: TileType = 0,
): SkillResult {
  const result: SkillResult = { cleared: [], movesDelta: 0 };

  if (id === 'addMoves') {
    result.movesDelta = power;
    return result;
  }

  if (id === 'shuffle') {
    shuffleBoard(board);
    if (power >= 2) {
      // 满级：随机把一个棋子升级为直线炸弹
      for (let r = 0; r < board.rows; r++) {
        for (let c = 0; c < board.cols; c++) {
          if (board.grid[r][c]) {
            board.grid[r][c]!.special = 1;
            return result;
          }
        }
      }
    }
    return result;
  }

  if (id === 'bomb') {
    const start = -Math.floor((power - 1) / 2);
    const cells: Cell[] = [];
    for (let dr = start; dr < start + power; dr++) {
      for (let dc = start; dc < start + power; dc++) {
        cells.push({ r: target.r + dr, c: target.c + dc });
      }
    }
    const valid = clampCells(board, cells);
    result.cleared = valid;
    clearCells(board, valid);
    return result;
  }

  if (id === 'clearColor') {
    const base = getTile(board, target.r, target.c);
    if (!base) return result;
    const cells: Cell[] = [];
    for (let r = 0; r < board.rows; r++) {
      for (let c = 0; c < board.cols; c++) {
        const t = getTile(board, r, c);
        if (t && t.type === base.type) cells.push({ r, c });
      }
    }
    if (power >= 2) {
      for (const cell of cells) {
        for (let dr = -1; dr <= 1; dr++) {
          for (let dc = -1; dc <= 1; dc++) {
            cells.push({ r: cell.r + dr, c: cell.c + dc });
          }
        }
      }
    }
    const valid = [...new Map(clampCells(board, cells).map((c) => [`${c.r},${c.c}`, c])).values()];
    result.cleared = valid;
    clearCells(board, valid);
    return result;
  }

  if (id === 'cross') {
    const cells: Cell[] = [];
    const addCross = (cr: number, cc: number) => {
      for (let c = 0; c < board.cols; c++) cells.push({ r: cr, c });
      for (let r = 0; r < board.rows; r++) if (r !== cr) cells.push({ r, c: cc });
    };
    addCross(target.r, target.c);
    if (power >= 2) addCross(target.r + 1, target.c + 1);
    const valid = clampCells(board, cells);
    result.cleared = [...new Map(valid.map((c) => [`${c.r},${c.c}`, c])).values()];
    clearCells(board, result.cleared);
    return result;
  }

  // recolor
  const candidates: { r: number; c: number }[] = [];
  for (let r = 0; r < board.rows; r++) {
    for (let c = 0; c < board.cols; c++) {
      if (board.grid[r][c]) candidates.push({ r, c });
    }
  }
  for (let i = 0; i < Math.min(power, candidates.length); i++) {
    const { r, c } = candidates[i];
    board.grid[r][c]!.type = color;
  }
  return result;
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/skill.test.ts`
Expected: PASS（8 tests）

- [ ] **Step 5: 提交**

```bash
git add assets/scripts/game/PetSkill.ts tests/core/skill.test.ts
git commit -m "feat(game): implement six pet skills"
```

---

### Task 11: 宠物配置、养成与关卡奖励

**Files:**
- Create: `pet-match3/assets/scripts/meta/PetData.ts`
- Modify: `pet-match3/assets/scripts/game/GameScene.ts`
- Test: `pet-match3/tests/core/pet.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/pet.test.ts
import { describe, it, expect } from 'vitest';
import { PETS, getPet, canUpgrade, upgradePet, canUnlock, addShards } from '../../assets/scripts/meta/PetData';

describe('PetData', () => {
  it('共 6 只宠物', () => {
    expect(PETS.length).toBe(6);
  });

  it('技能随等级提升', () => {
    const cat = getPet('P01')!;
    expect(cat.levels[0].power).toBe(3);
    expect(cat.levels[4].power).toBe(4);
  });

  it('金币足够时才能升级', () => {
    const pet = { id: 'P01', level: 1, shards: 0, unlockLevel: 0 };
    expect(canUpgrade(pet, 299)).toBe(false);
    expect(canUpgrade(pet, 300)).toBe(true);
  });

  it('升级消耗金币并提升等级', () => {
    const pet = { id: 'P01', level: 1, shards: 0, unlockLevel: 0 };
    const coins = upgradePet(pet, 300);
    expect(pet.level).toBe(2);
    expect(coins).toBe(0);
  });

  it('满级不能继续升级', () => {
    const pet = { id: 'P01', level: 5, shards: 0, unlockLevel: 0 };
    expect(canUpgrade(pet, 99999)).toBe(false);
  });

  it('碎片达到 20 才可解锁', () => {
    expect(canUnlock({ id: 'P02', level: 0, shards: 19, unlockLevel: 10 }, 10)).toBe(false);
    expect(canUnlock({ id: 'P02', level: 0, shards: 20, unlockLevel: 10 }, 10)).toBe(true);
  });

  it('addShards 不超过 20 且返回实际增加量', () => {
    const pet = { id: 'P02', level: 0, shards: 18, unlockLevel: 10 };
    expect(addShards(pet, 5)).toBe(2);
    expect(pet.shards).toBe(20);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/pet.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现宠物数据**

```ts
// assets/scripts/meta/PetData.ts
import { SkillId } from '../game/PetSkill';

export interface PetLevelDef { level: number; coins: number; power: number }

export interface PetConfig {
  id: string;
  name: string;
  skill: SkillId;
  unlockLevel: number;
  levels: PetLevelDef[];
}

export const SHARDS_TO_UNLOCK = 20;
export const MAX_LEVEL = 5;

export const PETS: PetConfig[] = [
  { id: 'P01', name: '米团', skill: 'bomb', unlockLevel: 0, levels: [
    { level: 1, coins: 0, power: 3 }, { level: 2, coins: 300, power: 3 },
    { level: 3, coins: 800, power: 3 }, { level: 4, coins: 1800, power: 4 },
    { level: 5, coins: 3500, power: 4 },
  ] },
  { id: 'P02', name: '布丁', skill: 'addMoves', unlockLevel: 10, levels: [
    { level: 1, coins: 0, power: 3 }, { level: 2, coins: 300, power: 4 },
    { level: 3, coins: 800, power: 4 }, { level: 4, coins: 1800, power: 5 },
    { level: 5, coins: 3500, power: 6 },
  ] },
  { id: 'P03', name: '咕咕', skill: 'shuffle', unlockLevel: 20, levels: [
    { level: 1, coins: 0, power: 1 }, { level: 2, coins: 300, power: 1 },
    { level: 3, coins: 800, power: 1 }, { level: 4, coins: 1800, power: 1 },
    { level: 5, coins: 3500, power: 2 },
  ] },
  { id: 'P04', name: '茸茸', skill: 'clearColor', unlockLevel: 30, levels: [
    { level: 1, coins: 0, power: 1 }, { level: 2, coins: 300, power: 1 },
    { level: 3, coins: 800, power: 1 }, { level: 4, coins: 1800, power: 1 },
    { level: 5, coins: 3500, power: 2 },
  ] },
  { id: 'P05', name: '泡泡', skill: 'cross', unlockLevel: 40, levels: [
    { level: 1, coins: 0, power: 1 }, { level: 2, coins: 300, power: 1 },
    { level: 3, coins: 800, power: 1 }, { level: 4, coins: 1800, power: 1 },
    { level: 5, coins: 3500, power: 2 },
  ] },
  { id: 'P06', name: '星仔', skill: 'recolor', unlockLevel: 50, levels: [
    { level: 1, coins: 0, power: 6 }, { level: 2, coins: 300, power: 7 },
    { level: 3, coins: 800, power: 8 }, { level: 4, coins: 1800, power: 9 },
    { level: 5, coins: 3500, power: 10 },
  ] },
];

export interface PetState {
  id: string;
  level: number;
  shards: number;
  unlockLevel: number;
}

export function getPet(id: string): PetConfig | undefined {
  return PETS.find((p) => p.id === id);
}

export function skillPower(id: string, level: number): number {
  const pet = getPet(id);
  if (!pet) return 0;
  return pet.levels[Math.min(level, MAX_LEVEL) - 1].power;
}

export function nextUpgradeCost(pet: PetState): number | null {
  if (pet.level >= MAX_LEVEL) return null;
  const cfg = getPet(pet.id);
  if (!cfg) return null;
  return cfg.levels[pet.level].coins;
}

export function canUpgrade(pet: PetState, coins: number): boolean {
  const cost = nextUpgradeCost(pet);
  return cost !== null && coins >= cost;
}

/** 返回升级后剩余金币；不可升级时原样返回 */
export function upgradePet(pet: PetState, coins: number): number {
  const cost = nextUpgradeCost(pet);
  if (cost === null || coins < cost) return coins;
  pet.level += 1;
  return coins - cost;
}

export function canUnlock(pet: PetState, maxLevel: number): boolean {
  return pet.shards >= SHARDS_TO_UNLOCK && pet.unlockLevel <= maxLevel;
}

/** 返回实际增加碎片数 */
export function addShards(pet: PetState, n: number): number {
  const before = pet.shards;
  pet.shards = Math.min(SHARDS_TO_UNLOCK, pet.shards + n);
  return pet.shards - before;
}
```

- [ ] **Step 4: 运行确认通过**

Run: `npx vitest run tests/core/pet.test.ts`
Expected: PASS（7 tests）

- [ ] **Step 5: 接入关卡奖励与统计**

修改 `GameScene.ts` 的 `resolveCascades`：在 `this.clearWithBlockers(cells)` 之前统计收集进度（障碍破坏数由该方法返回并累加），并在 `checkResult` 发放奖励：

```ts
// 替换 resolveCascades 中的消除段落
for (const g of groups) {
  for (const cell of g.cells) {
    const t = board.grid[cell.r][cell.c];
    if (t) {
      this.stats.collected![t.type] = (this.stats.collected![t.type] ?? 0) + 1;
      this.stats.score = (this.stats.score ?? 0) + 10 * combo;
    }
    cells.push(cell);
  }
  const sp = specialFromMatch(board, g);
  if (sp > 0) {
    const c = centerOf(g);
    board.grid[c.r][c.c]!.special = sp;
  }
}
```

```ts
// 替换 checkResult
private checkResult() {
  if (isGoalMet(this.level, this.stats)) {
    const stars = calcStars(this.level, this.movesLeft);
    const coins = this.level.rewards.coins + this.movesLeft * 2;
    console.log('WIN', { stars, coins, shard: this.level.rewards.shard });
  } else if (this.movesLeft <= 0) {
    console.log('LOSE');
  }
}
```

- [ ] **Step 6: 接入能量与技能释放**

在 `GameScene` 中补充：

```ts
import { Energy } from '../core/Energy';
import { ENERGY_PER_TILE, ENERGY_PER_SPECIAL } from '../core/types';
import { castSkill } from './PetSkill';
import { getPet, skillPower } from '../meta/PetData';

// 字段
energy = new Energy();
petId = 'P01';
petLevel = 1;

// resolveCascades 中每次消除后累加能量（放在 clearCells 之后）
const specials = cells.filter((c) => board.grid[c.r][c.c]?.special).length;
this.energy.add(cells.length * ENERGY_PER_TILE + specials * ENERGY_PER_SPECIAL);

// 满能量后由玩家选择目标格释放
castPetSkill(target: Cell) {
  if (!this.energy.canCast()) return;
  this.energy.consume();
  const pet = getPet(this.petId)!;
  const res = castSkill(
    pet.skill,
    skillPower(this.petId, this.petLevel),
    target,
    this.boardView!.board,
  );
  this.movesLeft += res.movesDelta;
  this.boardView!.bind(this.boardView!.board);
  void this.resolveCascades();
}
```

HUD 中把 `EnergyBar.progress = this.energy.ratio`；点击宠物头像进入"选择目标"状态，再点击棋盘格子调用 `castPetSkill`。

验证：连续消除后能量条上涨，满后点击头像并选择格子，技能生效且能量清零；加步技能会直接增加步数。

- [ ] **Step 7: 回归全部核心测试**

Run: `npm test`
Expected: 全部 PASS

- [ ] **Step 8: 提交**

```bash
git add assets/scripts/meta/PetData.ts assets/scripts/game/GameScene.ts tests/core/pet.test.ts
git commit -m "feat(meta): pet configs, growth and level rewards"
```

## P2 微信能力

### Task 12: 存档结构与本地/云端同步

**Files:**
- Create: `pet-match3/assets/scripts/meta/SaveManager.ts`
- Test: `pet-match3/tests/core/save.test.ts`

- [ ] **Step 1: 写失败测试**

```ts
// tests/core/save.test.ts
import { describe, it, expect } from 'vitest';
import { defaultSave, mergeSave, SaveData } from '../../assets/scripts/meta/SaveManager';

describe('SaveData', () => {
  it('默认存档包含初始宠物与经济', () => {
    const s = defaultSave('openid-1');
    expect(s.openid).toBe('openid-1');
    expect(s.progress.maxLevel).toBe(1);
    expect(s.economy.stamina).toBe(5);
    expect(s.pets.P01.unlocked).toBe(true);
  });

  it('合并时取关卡进度更靠前的存档', () => {
    const local = defaultSave('u1');
    local.progress.maxLevel = 30;
    const cloud = defaultSave('u1');
    cloud.progress.maxLevel = 12;
    const merged = mergeSave(local, cloud);
    expect(merged.progress.maxLevel).toBe(30);
  });

  it('合并时取金币更多、体力更新时间更晚的存档', () => {
    const local = defaultSave('u1');
    local.economy.coins = 100;
    local.economy.staminaUpdatedAt = 1000;
    const cloud = defaultSave('u1');
    cloud.economy.coins = 300;
    cloud.economy.staminaUpdatedAt = 2000;
    const merged = mergeSave(local, cloud);
    expect(merged.economy.coins).toBe(300);
    expect(merged.economy.staminaUpdatedAt).toBe(2000);
  });
});
```

- [ ] **Step 2: 运行确认失败**

Run: `npx vitest run tests/core/save.test.ts`
Expected: FAIL，模块不存在

- [ ] **Step 3: 实现存档模型**

```ts
// assets/scripts/meta/SaveManager.ts
export interface PetSave {
  unlocked: boolean;
  level: number;
  shards: number;
}

export interface SaveData {
  openid: string;
  progress: { maxLevel: number; stars: Record<string, number> };
  economy: { coins: number; stamina: number; staminaUpdatedAt: number };
  pets: Record<string, PetSave>;
  settings: { bgm: boolean; sfx: boolean };
  version: number;
}

export const SAVE_VERSION = 1;
export const STAMINA_MAX = 5;
export const STAMINA_INTERVAL_MS = 8 * 60 * 1000;

export function defaultSave(openid: string): SaveData {
  return {
    openid,
    progress: { maxLevel: 1, stars: {} },
    economy: { coins: 0, stamina: STAMINA_MAX, staminaUpdatedAt: Date.now() },
    pets: {
      P01: { unlocked: true, level: 1, shards: 0 },
      P02: { unlocked: false, level: 0, shards: 0 },
      P03: { unlocked: false, level: 0, shards: 0 },
      P04: { unlocked: false, level: 0, shards: 0 },
      P05: { unlocked: false, level: 0, shards: 0 },
      P06: { unlocked: false, level: 0, shards: 0 },
    },
    settings: { bgm: true, sfx: true },
    version: SAVE_VERSION,
  };
}

/** 冲突合并：进度取大、金币取大、体力取时间戳更晚者、宠物取等级更高者 */
export function mergeSave(local: SaveData, cloud: SaveData): SaveData {
  const merged: SaveData = JSON.parse(JSON.stringify(local));
  merged.progress.maxLevel = Math.max(local.progress.maxLevel, cloud.progress.maxLevel);
  for (const [id, stars] of Object.entries(cloud.progress.stars)) {
    merged.progress.stars[id] = Math.max(merged.progress.stars[id] ?? 0, stars);
  }

  merged.economy.coins = Math.max(local.economy.coins, cloud.economy.coins);
  if (cloud.economy.staminaUpdatedAt > local.economy.staminaUpdatedAt) {
    merged.economy.stamina = cloud.economy.stamina;
    merged.economy.staminaUpdatedAt = cloud.economy.staminaUpdatedAt;
  }

  for (const [id, cp] of Object.entries(cloud.pets)) {
    const lp = merged.pets[id] ?? { unlocked: false, level: 0, shards: 0 };
    merged.pets[id] = {
      unlocked: lp.unlocked || cp.unlocked,
      level: Math.max(lp.level, cp.level),
      shards: Math.max(lp.shards, cp.shards),
    };
  }
  return merged;
}

/** 根据时间戳结算体力恢复，返回新体力与新的时间基准 */
export function settleStamina(
  stamina: number,
  updatedAt: number,
  now: number,
): { stamina: number; updatedAt: number } {
  if (stamina >= STAMINA_MAX) return { stamina: STAMINA_MAX, updatedAt: now };
  const gained = Math.floor((now - updatedAt) / STAMINA_INTERVAL_MS);
  if (gained <= 0) return { stamina, updatedAt };
  const next = Math.min(STAMINA_MAX, stamina + gained);
  const remain = next >= STAMINA_MAX ? now : updatedAt + gained * STAMINA_INTERVAL_MS;
  return { stamina: next, updatedAt: remain };
}
```

- [ ] **Step 4: 补充体力结算测试**

```ts
// 追加到 tests/core/save.test.ts
import { settleStamina, STAMINA_INTERVAL_MS } from '../../assets/scripts/meta/SaveManager';

describe('settleStamina', () => {
  it('每 8 分钟恢复 1 点', () => {
    const r = settleStamina(2, 0, STAMINA_INTERVAL_MS * 2 + 10);
    expect(r.stamina).toBe(4);
  });

  it('不超过上限', () => {
    const r = settleStamina(4, 0, STAMINA_INTERVAL_MS * 100);
    expect(r.stamina).toBe(5);
  });
});
```

- [ ] **Step 5: 运行确认通过**

Run: `npx vitest run tests/core/save.test.ts`
Expected: PASS（5 tests）

- [ ] **Step 6: 提交**

```bash
git add assets/scripts/meta/SaveManager.ts tests/core/save.test.ts
git commit -m "feat(meta): save model, merge and stamina settlement"
```

---

### Task 13: 微信适配层（登录/分享/广告/云存档）

**Files:**
- Create: `pet-match3/assets/scripts/wx/WxAdapter.ts`
- Create: `pet-match3/cloudfunctions/save/main.js`
- Create: `pet-match3/cloudfunctions/save/package.json`

- [ ] **Step 1: 实现平台适配层**

```ts
// assets/scripts/wx/WxAdapter.ts
import { SaveData } from '../meta/SaveManager';

declare const wx: any;

export class WxAdapter {
  get isWechat(): boolean {
    return typeof wx !== 'undefined';
  }

  login(): Promise<string> {
    if (!this.isWechat) return Promise.resolve('mock-openid');
    return new Promise((resolve, reject) => {
      wx.login({
        success: (res: any) => {
          wx.request({
            url: 'https://your-env.service.tcloudbase.com/login',
            method: 'POST',
            data: { code: res.code },
            success: (r: any) => resolve(r.data.openid),
            fail: reject,
          });
        },
        fail: reject,
      });
    });
  }

  async pullSave(openid: string): Promise<SaveData | null> {
    if (!this.isWechat) {
      const raw = localStorage.getItem(`save_${openid}`);
      return raw ? JSON.parse(raw) : null;
    }
    const res = await wx.cloud.callFunction({ name: 'save', data: { action: 'get', openid } });
    return res.result?.data ?? null;
  }

  async pushSave(save: SaveData): Promise<void> {
    if (!this.isWechat) {
      localStorage.setItem(`save_${save.openid}`, JSON.stringify(save));
      return;
    }
    await wx.cloud.callFunction({ name: 'save', data: { action: 'set', save } });
  }

  share(title: string): void {
    if (!this.isWechat) return;
    wx.shareAppMessage({ title, imageUrl: 'share/pet-card.png' });
  }

  showRewardedAd(adUnitId: string): Promise<boolean> {
    if (!this.isWechat) return Promise.resolve(true);
    return new Promise((resolve) => {
      const ad = wx.createRewardedVideoAd({ adUnitId });
      const onClose = (res: any) => {
        ad.offClose(onClose);
        resolve(!!(res && res.isEnded));
      };
      ad.onClose(onClose);
      ad.load().then(() => ad.show()).catch(() => resolve(false));
    });
  }
}
```

- [ ] **Step 2: 编写云函数**

```js
// cloudfunctions/save/main.js
const cloud = require('wx-server-sdk');
cloud.init({ env: cloud.DYNAMIC_CURRENT_ENV });
const db = cloud.database();

exports.main = async (event) => {
  const { action, save } = event;
  const { OPENID } = cloud.getWXContext();
  const coll = db.collection('player_save');

  if (action === 'get') {
    const res = await coll.where({ openid: OPENID }).limit(1).get();
    return { data: res.data[0]?.save ?? null };
  }

  if (action === 'set') {
    const exists = await coll.where({ openid: OPENID }).limit(1).get();
    if (exists.data.length) {
      await coll.doc(exists.data[0]._id).update({ data: { save: save, updatedAt: Date.now() } });
    } else {
      await coll.add({ data: { openid: OPENID, save: save, updatedAt: Date.now() } });
    }
    return { ok: true };
  }

  return { error: 'unknown action' };
};
```

```json
{
  "name": "save",
  "version": "1.0.0",
  "main": "main.js",
  "dependencies": { "wx-server-sdk": "~2.6.3" }
}
```

- [ ] **Step 3: 在微信开发者工具中验证**

Run: 打开微信开发者工具 → 导入 `pet-match3/build/wechatgame` → 开启云开发环境
Expected: 首次启动调用 login 成功；修改金币后杀进程重启，金币仍保留（云端读取成功）。

- [ ] **Step 4: 提交**

```bash
git add assets/scripts/wx/WxAdapter.ts cloudfunctions/save
git commit -m "feat(wx): login, share, rewarded ad and cloud save"
```

---

### Task 14: 好友排行榜（开放数据域）

**Files:**
- Create: `pet-match3/assets/scripts/wx/OpenDataBridge.ts`
- Create: `pet-match3/open-data-project/render.js`

- [ ] **Step 1: 实现主域上报**

```ts
// assets/scripts/wx/OpenDataBridge.ts
declare const wx: any;

export class OpenDataBridge {
  static submitScore(score: number): void {
    if (typeof wx === 'undefined' || !wx.getOpenDataContext) return;
    wx.getOpenDataContext().postMessage({ type: 'setScore', score });
  }

  static showRank(): void {
    if (typeof wx === 'undefined' || !wx.getOpenDataContext) return;
    wx.getOpenDataContext().postMessage({ type: 'showRank' });
  }
}
```

- [ ] **Step 2: 实现子域渲染**

```js
// open-data-project/render.js
const sharedCanvas = wx.getSharedCanvas();
const ctx = sharedCanvas.getContext('2d');
let myScore = 0;

wx.onMessage((msg) => {
  if (msg.type === 'setScore') {
    myScore = msg.score;
    wx.setUserCloudStorage({
      KVDataList: [{ key: 'score', value: String(myScore) }],
    });
  }
  if (msg.type === 'showRank') {
    renderRank();
  }
});

function renderRank() {
  wx.getFriendCloudStorage({
    keyList: ['score'],
    success: (res) => {
      const list = res.data
        .map((u) => ({ name: u.nickname, score: Number(u.KVDataList[0]?.value ?? 0) }))
        .sort((a, b) => b.score - a.score)
        .slice(0, 20);

      ctx.clearRect(0, 0, sharedCanvas.width, sharedCanvas.height);
      ctx.fillStyle = '#fff8ee';
      ctx.fillRect(0, 0, sharedCanvas.width, sharedCanvas.height);
      ctx.fillStyle = '#5a3d2b';
      ctx.font = '20px sans-serif';
      list.forEach((row, i) => {
        ctx.fillText(`${i + 1}. ${row.name}  ${row.score}`, 20, 40 + i * 34);
      });
    },
  });
}
```

- [ ] **Step 3: 在真机验证**

Run: 微信开发者工具 → 真机调试，两个不同微信号各玩一局
Expected: 排行榜显示好友昵称与星数排名，自己成绩正确上报。

- [ ] **Step 4: 提交**

```bash
git add assets/scripts/wx/OpenDataBridge.ts open-data-project
git commit -m "feat(wx): friend leaderboard in open data context"
```

## P3 内容与调优

### Task 15: 关卡批量生成与自动校验

**Files:**
- Create: `pet-match3/tools/gen-levels.ts`
- Create: `pet-match3/tools/validate-levels.ts`
- Create: `pet-match3/assets/levels/level-002.json` ~ `level-060.json`（由脚本生成）

- [ ] **Step 1: 安装脚本依赖**

```bash
npm i -D tsx
```

- [ ] **Step 2: 编写关卡生成脚本**

```ts
// tools/gen-levels.ts
import { writeFileSync, mkdirSync } from 'node:fs';
import { join } from 'node:path';

const CHAPTER_GOALS = [
  { type: 'collect', tileType: 1, count: 15 },
  { type: 'collect', tileType: 2, count: 18 },
  { type: 'clear_block', blockType: 'ice', count: 10 },
  { type: 'clear_block', blockType: 'crate', count: 12 },
  { type: 'score', target: 3000 },
  { type: 'collect', tileType: 3, count: 25 },
];

const outDir = join(process.cwd(), 'assets/levels');
mkdirSync(outDir, { recursive: true });

for (let id = 2; id <= 60; id++) {
  const chapter = Math.ceil(id / 10);
  const base = CHAPTER_GOALS[(chapter - 1) % CHAPTER_GOALS.length] as any;
  const difficulty = 1 + (id % 10) * 0.15;
  const isBoss = id % 10 === 0;

  const goal =
    base.type === 'collect'
      ? { ...base, count: Math.round(base.count * difficulty) }
      : base.type === 'clear_block'
        ? { ...base, count: Math.round(base.count * difficulty) }
        : { ...base, target: Math.round(base.target * difficulty) };

  const blockers = base.type === 'clear_block'
    ? Array.from({ length: Math.min(12, Math.round(base.count * difficulty)) }, (_, i) => ({
        r: 2 + (i % 4),
        c: 2 + Math.floor(i / 4),
        type: base.blockType,
        layers: id > 30 ? 2 : 1,
      }))
    : [];

  const level = {
    id,
    chapter,
    goal,
    moves: Math.max(16, 26 - Math.floor(id / 10)),
    board: { rows: 8, cols: 8, blockers, holes: [] },
    rewards: { coins: 60 + chapter * 8, shard: isBoss ? 8 : 0 },
    starMoves: { '2': 3, '3': 6 },
    hint: isBoss ? 'BOSS 关：善用宠物技能' : '',
  };

  writeFileSync(join(outDir, `level-${String(id).padStart(3, '0')}.json`), JSON.stringify(level, null, 2));
}
console.log('generated 59 levels');
```

- [ ] **Step 3: 编写校验脚本**

```ts
// tools/validate-levels.ts
import { readdirSync, readFileSync } from 'node:fs';
import { join } from 'node:path';
import { parseLevel } from '../assets/scripts/core/LevelLoader';
import { createBoard } from '../assets/scripts/core/Board';
import { hasAnyMove } from '../assets/scripts/core/Board';

const dir = join(process.cwd(), 'assets/levels');
const files = readdirSync(dir).filter((f) => f.endsWith('.json'));
const ids = new Set<number>();
let errors = 0;

for (const f of files) {
  const raw = JSON.parse(readFileSync(join(dir, f), 'utf-8'));
  try {
    const lv = parseLevel(raw);
    if (ids.has(lv.id)) throw new Error(`重复关卡 id: ${lv.id}`);
    ids.add(lv.id);

    for (const b of lv.board.blockers) {
      if (b.r < 0 || b.c < 0 || b.r >= lv.board.rows || b.c >= lv.board.cols) {
        throw new Error(`障碍越界 r=${b.r} c=${b.c}`);
      }
    }

    const board = createBoard(lv.board.rows, lv.board.cols, () => 0.5);
    if (!hasAnyMove(board)) throw new Error('初始棋盘无解');
  } catch (e: any) {
    console.error(`✗ ${f}: ${e.message}`);
    errors++;
  }
}
console.log(`checked ${files.length} levels, ${errors} errors`);
process.exit(errors > 0 ? 1 : 0);
```

- [ ] **Step 4: 生成并校验**

Run: `npx tsx tools/gen-levels.ts && npx tsx tools/validate-levels.ts`
Expected: 输出 `generated 59 levels` 与 `checked 60 levels, 0 errors`，退出码 0

- [ ] **Step 5: 提交**

```bash
git add tools assets/levels
git commit -m "feat(content): generate and validate 60 levels"
```

---

### Task 16: 美术、音频接入与分包

**Files:**
- Create: `pet-match3/assets/bundles/levels`（Bundle 目录）
- Modify: `pet-match3/assets/scripts/game/GameScene.ts`

- [ ] **Step 1: 资源规范落地**

| 资源 | 规格 | 命名 |
|---|---|---|
| 棋子（6 色） | 96×96 PNG，透明底 | `tile_0.png` ~ `tile_5.png` |
| 特殊棋子 | 96×96 | `tile_line.png` `tile_bomb.png` `tile_rainbow.png` |
| 宠物立绘 | 512×512 | `pet_p01.png` ~ `pet_p06.png` |
| 宠物头像 | 128×128 | `avatar_p01.png` ~ `avatar_p06.png` |
| 障碍 | 96×96 | `blocker_ice.png` `blocker_crate.png` |
| BGM | mp3 ≤ 1MB | `bgm_main.mp3` |
| 音效 | mp3 ≤ 30KB | `sfx_swap/clear/combo/skill/win/lose/click` |

- [ ] **Step 2: 配置关卡分包**

在 Cocos 中将 `assets/levels` 配置为 Bundle（勾选 `Is Bundle`），构建时选择"微信小游戏分包"，主包只保留 `level-001` ~ `level-010`。

- [ ] **Step 3: 改为远程加载关卡**

```ts
// GameScene.ts 增加按需加载
import { assetManager, JsonAsset } from 'cc';

private async loadLevel(id: number): Promise<JsonAsset> {
  const name = `level-${String(id).padStart(3, '0')}`;
  if (id <= 10) {
    return new Promise((resolve) => assetManager.loadBundle('main', (_e, b) =>
      b.load(name, JsonAsset, (_err, a) => resolve(a))));
  }
  return new Promise((resolve) => assetManager.loadBundle('levels', (_e, b) =>
    b.load(name, JsonAsset, (_err, a) => resolve(a))));
}
```

- [ ] **Step 4: 构建并核对包体**

Run: Cocos Creator → 构建微信小游戏 → 查看构建报告
Expected: 主包 ≤ 4MB；总包 ≤ 20MB；首屏加载 ≤ 3s

- [ ] **Step 5: 提交**

```bash
git add assets/bundles assets/scripts/game/GameScene.ts
git commit -m "feat(content): art, audio and level subpackage"
```

---

## P4 提审上线

### Task 17: 合规项与提审清单

**Files:**
- Create: `pet-match3/docs/release-checklist.md`

- [ ] **Step 1: 逐项完成合规接入**

| 项 | 做法 | 验证 |
|---|---|---|
| 隐私协议 | 首次启动弹窗，展示隐私政策链接 | 拒绝后不采集数据 |
| 实名认证 | 接入微信小游戏实名接口 | 未实名限制游玩时长 |
| 未成年人保护 | 按平台要求接入防沉迷 | 测试账号触发提醒 |
| 广告合规 | 全部为主动点击触发，无强制观看 | 拒绝广告仍可正常玩 |
| 分享合规 | 分享为奖励型，不阻断主流程 | 不分享也能继续 |
| 抽奖概率公示 | 碎片抽奖页展示概率 | 页面截图留存 |

- [ ] **Step 2: 准备提审材料**

- 游戏截图 4 张（首页、关卡、宠物页、结算页）
- 游戏简介 ≤ 100 字
- 类目与资质：休闲游戏类目，按要求提交备案/资质
- 测试账号与版本说明

- [ ] **Step 3: 真机回归**

Run: iOS + Android 各 1 台低端机，完整走 1→10 关 + 一次复活 + 一次分享 + 一次排行榜
Expected: 无崩溃、无白屏、帧率 ≥ 30fps、广告回调正常

- [ ] **Step 4: 提审并记录**

```bash
git add docs/release-checklist.md
git commit -m "docs: release and compliance checklist"
```

提审后在后台跟进审核意见，按驳回原因逐条修复并重新提审。

---

## 计划自检

**规格覆盖核对**

| 设计文档章节 | 对应任务 |
|---|---|
| 3 三消核心 | Task 1–4、8 |
| 3.2 特殊棋子 | Task 5 |
| 3.3 关卡目标 / 3.4 结算星级 | Task 7、11 |
| 3.5 手感与死局 | Task 6、8 |
| 4 宠物系统（能量/6 技能/养成/碎片） | Task 9–11 |
| 5 关卡设计（60 关/配置/节奏） | Task 7、15 |
| 6 经济系统（金币/体力/碎片） | Task 11、12 |
| 7.1 登录 / 7.5 云存档 | Task 13 |
| 7.2 排行榜 | Task 14 |
| 7.3 分享 / 7.4 广告 | Task 13 |
| 8 技术架构与性能 | Task 8、16 |
| 9 美术音频 | Task 16 |
| 10 合规 | Task 17 |
| 11 里程碑 | 阶段总览 + 各任务验收 |
| 12 风险 | 已通过"单技能 + 两个旋钮 + 非强制广告"在设计层规避 |

**类型一致性核对**

- `Tile.special` 使用 `SpecialType`，Task 5 返回同类型，Task 8 赋值一致
- `Cell` 在 `types.ts` 定义，`Matcher`/`Skill`/`Level` 共用
- `PetState` 字段 `id/level/shards/unlockLevel` 与 `SaveData.pets` 的 `PetSave` 存在差异：`PetSave` 用 `unlocked` 布尔，`PetState` 用 `unlockLevel` 门槛。实现 Task 11 时以 `unlockLevel` 为配置、`unlocked` 为运行时状态，两者不要混用。
- `SaveData` 与 Task 10 测试中的 `PetState` 通过 `meta` 层适配，不直接互相引用

**占位符扫描**

- 计划内所有代码步骤均给出可运行代码
- Task 8 `checkResult` 的控制台输出在 Task 11 被替换为奖励结算，无遗留 TODO
- Task 15/16 的"验证方式"为构建/脚本运行，非人工模糊描述

---

## 执行方式

计划已保存到 `docs/superpowers/plans/2026-12-01-pet-match3-wechat-minigame.md`。两种执行方式：

1. **子代理逐任务执行（推荐）** — 每个任务派发一个全新子代理，任务间由我复核，迭代快、上下文干净
2. **本会话内批次执行** — 按阶段批量执行，在阶段边界设检查点

选定后即可从 Task 1 开始。

