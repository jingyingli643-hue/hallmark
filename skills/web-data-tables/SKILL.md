---
name: web-data-tables
description: 为 Vue 或普通网页选择和嵌入业务数据表格。适用于可排序、筛选、冻结列、虚拟滚动、单元格编辑或 Excel 式复制粘贴的网页表格。
---

# 网页数据表格

## 选择组件

| 场景 | 选择 | 官方资源 |
| --- | --- | --- |
| 项目已用 Element Plus，目标是业务明细展示、排序和筛选 | 先用现有 `el-table`。长列表经测量后可评估 Table V2，注意合并行列和自定义渲染的差异。 | [仓库](https://github.com/element-plus/element-plus) · [Table](https://element-plus.org/en-US/component/table.html) · [Table V2](https://element-plus.org/en-US/component/table-v2) |
| Vue 3 页面需要单元格编辑、批量粘贴或虚拟滚动 | 优先评估 Vxe Table 4.x。核对选用版本和扩展的许可及依赖。核心仓库采用 MIT 许可。 | [仓库与安装说明](https://github.com/x-extends/vxe-table) |
| 需要跨框架组件、列定义和可控的加载模块 | 使用 AG Grid Community 的 `ag-grid-community` 与 `ag-grid-vue3`，两者均采用 MIT 许可。自带 XLSX 导出属于 Enterprise，可复用项目已有导出接口。 | [仓库](https://github.com/ag-grid/ag-grid) · [Vue 安装](https://www.ag-grid.com/vue-data-grid/installation/) · [许可](https://github.com/ag-grid/ag-grid/blob/latest/LICENSE.txt) · [XLSX 导出](https://www.ag-grid.com/vue-data-grid/excel-export/) |
| 普通 HTML 或 JavaScript 页面需要嵌入交互表格 | 可用 MIT 许可的 Tabulator。Vue 集成时在组件挂载时初始化，通过组件 API 更新数据，卸载时销毁实例。直接导出 XLSX 需要 SheetJS。 | [仓库](https://github.com/tabulator-tables/tabulator) · [官方文档](https://www.tabulator.info/docs/6.x/) · [导出依赖](https://www.tabulator.info/docs/6.x/download/) |

如果项目已经选择 AG Grid，可参考 [AG Grid 官方 Skill](https://github.com/ag-grid/skills)。其安装方式见[官方说明](https://www.ag-grid.com/vue-data-grid/skills/)。

## 接到业务页面

1. 先确认表格用于查看、编辑还是批量录入。现有组件已满足需求时，延用项目现有依赖和样式。
2. 先在一个页面接入。用稳定的业务行键维护筛选、分页与编辑状态。编码、日期和金额分别保留原始类型与显示格式。
3. 如果页面已有服务端筛选或汇总，沿用同一套条件。导出覆盖筛选后的所有行，分页仅控制屏幕展示。批量粘贴需要走同样的校验和保存流程。
4. 用少量测试数据验证排序、空值、编辑失败和导出。对宽表检查固定列与横向滚动，对大表按真实数据量分别测量接口与渲染耗时。
