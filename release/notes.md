[简体中文](#简体中文) | [English](#english)

## 简体中文

PDF2CAD v1.1.0 提升了尺寸标注还原准确性与通用兼容性，并新增 AutoCAD 2000+ LWPOLYLINE 输出与多项性能优化。

### 核心亮点

- 保留图纸原始尺寸标注文字，不再强制覆盖
- 新增 AutoCAD 2000+ (AC1015) `LWPOLYLINE` 轻量多段线输出，精简 DXF 体积
- 引入 SpatialGrid2D 空间索引、O(N log N) 共线合并与自适应贝塞尔细分，提升解析性能
- 修复多流 PDF `/Contents` 解析并复用 `pdfplumber` 文档句柄，减少重复 I/O
- 默认界面语言为简体中文，可在 `Language` 菜单即时切换 English

### 新增

- DXF 写入器支持 AutoCAD 2000+ (`AC1015`) `LWPOLYLINE` 轻量多段线格式，2 点折线自动降阶为 `LINE`；CLI 新增 `--lwpolyline` 选项，GUI 新增对应复选框。
- 新增 `SpatialGrid2D` 空间网格索引、基于区间的 O(N log N) 共线合并，以及自适应 De Casteljau 贝塞尔细分。
- `EngineConfig` 新增 `use_lwpolyline` 配置项，并在 GUI 与 CLI 中完成传递。

### 变更

- 默认 GUI 语言改为简体中文，可通过 `Language` 菜单即时切换为 English（选择保存于 `~/.pdf2cad/gui.json`）。
- 光栅扫描件管线优先使用原生 C++ 骨架细化（`cv2.ximgproc.thinning`）。
- 优化图纸尺寸重构与解析性能、共线合并及图块匹配。

### 修复

- 修复尺寸数值被强制覆盖的问题，保留图纸原始真实标注。
- 修复多流 PDF `/Contents` 解析异常，并复用 `pdfplumber` 句柄消除重复 I/O。
- 修复转换快照中 `use_lwpolyline` 配置缺失传递的问题。
- 消除轮廓往返产生的共线双重线。

### 移除

- 移除客户特定硬编码文本补丁与偶发性的字符拓扑推断。

### 发布产物与校验

| 文件 | 平台 / 目标环境 | 说明 |
|---|---|---|
| `PDF2CAD-1.1.0-win64.7z` | Windows 10/11 x64 | 便携版 Windows 构建：用 7-Zip 解压后运行 `PDF2CAD.exe`，无需 Python。 |
| `PDF2CAD-1.1.0-source.7z` | 源代码 | 完整源代码。 |

```text
0c907f37ef735831f0b8513d89033bba2102587796a463e8a0a593e53057131f  PDF2CAD-1.1.0-win64.7z
3c999e1a90f65a1a7c4f1c193064a84c081ed0db792bd69b386b364f1870acb3  PDF2CAD-1.1.0-source.7z
```

**完整变更记录**：https://github.com/zly258/PDF2CAD/compare/v1.0.0...v1.1.0

---

## English

PDF2CAD v1.1.0 improves dimension annotation fidelity and general compatibility, and adds AutoCAD 2000+ LWPOLYLINE output plus several performance optimizations.

### Highlights

- Preserves original engineering dimension text without forced overrides
- Adds AutoCAD 2000+ (AC1015) `LWPOLYLINE` lightweight polyline output to reduce DXF size
- Introduces SpatialGrid2D spatial indexing, O(N log N) collinear merging, and adaptive Bezier subdivision for parsing performance
- Fixes multi-stream PDF `/Contents` parsing and reuses `pdfplumber` document handles to eliminate redundant I/O
- Defaults the GUI to Simplified Chinese, with instant switching to English from the `Language` menu

### Added

- The DXF writer now supports AutoCAD 2000+ (`AC1015`) `LWPOLYLINE` lightweight polylines with automatic 2-point polyline-to-`LINE` degradation; the CLI adds `--lwpolyline` and the GUI adds a matching checkbox.
- Adds `SpatialGrid2D` spatial hashing, interval-based O(N log N) collinear line merging, and adaptive De Casteljau Bezier subdivision.
- Adds the `use_lwpolyline` option to `EngineConfig` and passes it through the GUI and CLI.

### Changed

- Default GUI language is now Simplified Chinese, with instant switching to English from the `Language` menu (the choice is stored in `~/.pdf2cad/gui.json`).
- The raster scan pipeline now prefers native C++ skeleton thinning (`cv2.ximgproc.thinning`).
- Optimizes dimension reconstruction and parsing performance, collinear merging, and block matching.

### Fixed

- Fixes forced overrides of dimension values so the original drawing annotations are preserved.
- Fixes multi-stream PDF `/Contents` parsing and reuses `pdfplumber` handles to eliminate redundant I/O.
- Fixes missing `use_lwpolyline` config propagation in the conversion snapshot.
- Eliminates back-and-forth duplicate collinear contour lines.

### Removed

- Removes customer-specific hardcoded text patches and brittle stroke-count CJK topology heuristics.

### Assets & Verification

| File | Platform / Target | Notes |
|---|---|---|
| `PDF2CAD-1.1.0-win64.7z` | Windows 10/11 x64 | Portable Windows build: unpack with 7-Zip and run `PDF2CAD.exe`; no Python required. |
| `PDF2CAD-1.1.0-source.7z` | Source code | Complete source tree. |

```text
0c907f37ef735831f0b8513d89033bba2102587796a463e8a0a593e53057131f  PDF2CAD-1.1.0-win64.7z
3c999e1a90f65a1a7c4f1c193064a84c081ed0db792bd69b386b364f1870acb3  PDF2CAD-1.1.0-source.7z
```

**Full Changelog**: https://github.com/zly258/PDF2CAD/compare/v1.0.0...v1.1.0
