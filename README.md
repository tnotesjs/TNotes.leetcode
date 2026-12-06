## 1. kb 简介

[TNotes.leetcode][6] 是一个主要用于记录刷 LeetCode 题的一个 kb，记录一些题解啥的。

[TNotes.algorithms][4] 这个 kb 中记录和算法、数据结构相关的笔记，是跟当前 kb 高度相关的一个 kb。

## 2. 知识库目录大纲

leetcode 刷题知识库目录大纲见：[TOC][1]。

## 3. 暴力刷题策略

从 0001 开始往后刷，暂时跳过「会员题 🔒」、「sql 题」、「bash 题」。

- 先刷简单题 ✅
- 再刷中等题 💪
- 最后刷困难题 ⏰

## 4. 算法图解说明

### 4.1. 工具

在刷题过程中，会陆续将所有涉及到含有图解说明的内容统一采用 [Excalidraw][2] 来绘制。

### 4.2. 图解资源

统一放在 kb 的 assets 目录下。

![](./assets/README-26-10-07-00-24-17.webp) {w=299px}

其中 `*.excalidraw` 是 Excalidraw 格式的绘图文件，`*.svg` 是通过导出结果，用于在笔记内引用。

### 4.3. 二次编辑

首推的方案是直接在 [TNotes Desk][5] 中进行编辑，对 `*.excalidraw` 画布内容的编辑修改会自动生成对应的 `*.svg` 资源文件，你只需要在新开的画布编辑 tab 中修改图解即可，引入的图片 `*.svg` 会自动更新。

如果是在 VSCode/Cursor 这样的 IDE 中编辑的话，通过 [VSCode 中的 Excalidraw 插件（作者 pomdtr）][3] 可以直接打开 `assets/*.excalidraw` 文件进行二次编辑，然后重新导出新的 svg，替换旧图。

![](https://cdn.jsdelivr.net/gh/tnotesjs/imgs-2026@main/2026-08-05-22-01-33.png) {w=424px}

## 5. 题解书写格式统一规范

适用于常规算法题（非 SQL、Shell、数据结构设计题、数学题、交互式题、并发题、位运算模拟题等）。完整范例见 `0001. 两数之和【简单】` 的各 `s.*` 小节。

每一种解法写成笔记里的一节，结构固定为：

````md
## {N}. s.{i} - {解法名}

图解（可选）

::: code-group

```{lang} [{lang}]
...
```

:::

- 时间复杂度：$O(...)$，简述依据
- 空间复杂度：$O(...)$，简述依据

算法思路：

- ...
````

约定：

- `{N}` 为笔记章节号（题目描述为 1，解法从 2 起）；`{i}` 为解法序号
- `code-group` 必填；按题目需要选取语言，不限于某几种；多个语言块按标签字母序排列（如 `c` → `js` → `py`）
- 时间 / 空间复杂度、算法思路必填；复杂度用 `$O(...)$`，并各跟一句简述（为何是该量级）
- 复杂度与算法思路只写语言无关的通用说明，不要出现针对某一语言的描述
- 图解、补充说明可选

## 6. 语言环境说明

可以在 LeetCode 官方刷题的时候通过语言选项后边儿的叹号 `!` 查看当前语言运行环境的一些说明。

![查看语言环境说明](./assets/26-12-06-13-23-31-34a31aaa.png) {w=470px}

在这个 LeetCode kb 中，当前（2026）记录的算法题解实现主要用到了 C、JavaScript、Python，以下是这 3 门语言环境的官方说明截图与文字摘录。

**写题解时请先读本节**：下列库 / 容器已由平台提供，能直接用就不要手搓同等数据结构（例如 C 侧哈希表优先用 `uthash` 或 STC `hmap`，不要自己实现链式哈希）。能直接用官方提供的就不要手搓，无论是内置 API 还是内置数据结构。

::: swiper

![C](./assets/26-12-06-13-22-26-6ccbd80c.png) {w=588px}

![JavaScript](./assets/26-12-06-13-22-05-d29118b3.png) {w=588px}

![Python](./assets/26-12-06-13-22-51-04ebd149.png) {w=588px}

:::

### 6.1. C

| 项目 | 内容 |
| --- | --- |
| 编译器 | GCC 14 |
| 标准 | GNU11（≈ C11 + GNU 扩展） |
| 编译选项 | `-O2`、`-g1`，并开启 AddressSanitizer（检测越界、use-after-free） |
| 标准库 | 大部分标准库头文件已自动导入 |

可用第三方 / 预设容器：

- **GLib 2.0**：如 `GQueue`、`GTree` 等
- **uthash**：`"uthash.h"` **已默认导入**，可直接做哈希表运算（`HASH_ADD` / `HASH_FIND` / `HASH_ITER` / `HASH_DEL` 等）
- **STC v5.0**：类型安全容器，含 `vec`、`deque`、`list`、`hmap`、`hset`、`smap`（有序表）、`sset`、`pqueue`（堆）、`cstr`（字符串）等
  - **未默认导入**：先 `#define i_type 类型名, 元素类型...`，再 `#include` 对应头文件；同一头文件可用不同类型多次导入
  - 用法以 STC v5.0 文档为准

示例（最小堆 / 哈希计数，官方环境说明原文）：

```c
#define i_type MinHeap, int
#define i_cmp -c_default_cmp   /* 默认是最大堆，取反后为最小堆 */
#include <stc/pqueue.h>

MinHeap heap = {0};
MinHeap_push(&heap, 3);
int top = *MinHeap_top(&heap);
MinHeap_pop(&heap);
MinHeap_drop(&heap);
```

```c
#define i_type Counter, int, int   /* 类型名, 键类型, 值类型 */
#include <stc/hmap.h>

Counter cnt = {0};
Counter_insert(&cnt, x, 0).ref->second++;
const Counter_value *v = Counter_get(&cnt, x);   /* 不存在时为 NULL */
c_foreach (it, Counter, cnt) {
    printf("%d: %d\n", it.ref->first, it.ref->second);
}
Counter_drop(&cnt);
```

### 6.2. JavaScript

| 项目 | 内容 |
| --- | --- |
| 运行时 | Node.js 26.12.1 |
| 默认库 | `lodash.js@4.17.21` 已默认包含 |

可用 `@datastructures-js/*` 提供的数据结构：

| 包 | 版本 | 备注 |
| --- | --- | --- |
| `@datastructures-js/deque` | 1.0.8 | 可直接用 |
| `@datastructures-js/heap` | 4.3.7 | 可直接用 |
| `@datastructures-js/priority-queue` | 6.3.5 | 可直接用 |
| `@datastructures-js/linked-list` | 6.1.4 | 可直接用 |
| `@datastructures-js/queue` | 4.3.0 | 可直接用 |
| `@datastructures-js/set` | 4.2.2 | 可直接用 |
| `@datastructures-js/stack` | 3.1.6 | 可直接用 |
| `@datastructures-js/binary-search-tree` | 5.4.0 | **需手动导入**（变量名可能与题目冲突） |
| `@datastructures-js/trie` | 4.2.3 | **需手动导入** |
| `@datastructures-js/graph` | 5.3.1 | **需手动导入** |

### 6.3. Python

| 项目 | 内容 |
| --- | --- |
| 版本 | Python 3.14 |
| 自动导入 | 大部分常用库已自动导入，如 `array`、`bisect`、`collections` |
| 其他库 | 需要时自行 `import` |
| 有序 Map / TreeMap | 可用 `sortedcontainers`（亦适用于有序集合等场景） |

## 7. 引用

- [TOC][1]
- [Excalidraw][2]
- [vscode-extension--excalidraw-editor][3]
- [TNotes.algorithms][4]
- [TNotes.leetcode][6]
- [TNotes Desk][5]

[1]: https://github.com/tnotesjs/TNotes.leetcode/blob/main/TOC.md
[2]: https://excalidraw.com/
[3]: https://open-vsx.org/extension/pomdtr/excalidraw-editor
[4]: https://tnotesjs.github.io/TNotes.algorithms/
[5]: https://github.com/tnotesjs/tnotes/releases
[6]: https://tnotesjs.github.io/TNotes.leetcode/