# 电子电器回收管理系统 - 管理后台

## 项目介绍

这是一个基于HTML5、Tailwind CSS和Font Awesome开发的电子电器回收管理系统的管理后台界面。系统包含多个功能模块，提供了完整的回收业务管理解决方案。

## 功能模块

- **仪表盘**：系统概览，展示关键指标和数据趋势
- **客户管理**：客户信息管理，包括客户列表、搜索和统计
- **订单管理**：订单处理，支持按状态、来源筛选
- **价格管理**：品类价格设置和调整历史
- **业务员管理**：业务员信息和绩效统计
- **门店管理**：门店信息和绩效排名
- **财务管理**：备用金管理和对账记录
- **OA审批**：订单审批流程
- **数据报表**：综合数据可视化和分析

## 技术栈

- HTML5
- Tailwind CSS v3
- Font Awesome 4.7.0
- Chart.js 4.4.8

## 如何部署

1. **克隆仓库**
   ```bash
   git clone <repository-url>
   cd admin-web
   ```

2. **启动本地服务器**
   - 使用VS Code的Live Server扩展
   - 或使用Python内置服务器：
     ```bash
     python -m http.server 8000
     ```
   - 或使用Node.js的http-server：
     ```bash
     npx http-server -p 8000
     ```

3. **访问系统**
   在浏览器中打开 `http://localhost:8000` 即可访问管理后台。

## 项目结构

```
admin-web/
├── index.html          # 客户管理页面
├── dashboard.html      # 仪表盘页面
├── order.html          # 订单管理页面
├── price.html          # 价格管理页面
├── salesman.html       # 业务员管理页面
├── store.html          # 门店管理页面
├── finance.html        # 财务管理页面
├── approval.html       # OA审批页面
├── report.html         # 数据报表页面
└── README.md           # 项目说明文档
```

## 功能特点

- **响应式设计**：适配不同屏幕尺寸
- **模块化布局**：统一的导航和界面风格
- **数据可视化**：使用Chart.js展示数据趋势
- **交互友好**：清晰的操作流程和反馈
- **实时数据**：模拟数据展示系统功能

## 注意事项

- 本项目为前端界面展示，不包含后端功能
- 所有数据均为模拟数据，用于展示界面效果
- 部署到生产环境时需要连接真实的后端API

## 浏览器兼容性

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT
