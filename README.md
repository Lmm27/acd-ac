# 人生 K 线 (Life Destiny K-Line)

> 基于 AI 大模型和传统八字命理，将人生运势以 K 线图形式可视化展现。

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/5lin/lifekline)

![人生流年大运K线图](assets/1.png)

## 功能特点

- **可视化运势** - 用股票 K 线图展示 1-100 岁的人生运势起伏，直观呈现人生"牛市"与"熊市"
- **AI 深度批断** - 生成性格、事业、财富、婚姻、健康、六亲及发展风水等多维度报告
- **发展风水** - 提供方位建议、地理环境选择及开运布局
- **Web3 特供** - "币圈交易运势"板块，包含暴富流年预测与交易风格建议
- **免 API 设计** - 无需配置 API Key，复制提示词到任意 AI（ChatGPT、Claude、Gemini 等）即可使用
- **数据导入导出** - 支持 JSON 格式的数据导入导出，便于保存和分享结果

## 使用方法

### 方式一：手动提示词模式（推荐）

1. **填写八字信息** - 输入四柱干支（年月日时柱）和大运信息
2. **复制提示词** - 点击按钮复制完整提示词
3. **发送给 AI** - 粘贴到 ChatGPT、Claude、Gemini 等任意 AI
4. **导入结果** - 将 AI 返回的 JSON 数据粘贴回来
5. **查看 K 线** - 生成完整的人生 K 线图和分析报告

### 方式二：API 直连模式

配置 API 密钥后，应用将直接调用 AI 接口自动生成结果：

1. 填写八字信息
2. 配置 API（模型名称、API Base URL、API Key）
3. 点击生成，等待 AI 返回结果

### 方式三：演示模式

输入 API Key 为 `demo` 可加载示例数据，无需真实 API 即可体验完整功能。

## 快速开始

### 本地运行

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览构建结果
npm run preview
```

开发服务器默认运行在 http://localhost:5173

### Vercel 部署

点击下方按钮一键部署到 Vercel：

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/5lin/lifekline)

### 环境变量（可选）

可通过环境变量预配置 API：

```env
VITE_API_KEY=your_api_key
VITE_API_BASE_URL=https://api.example.com
VITE_MODEL_NAME=model-name
```

## 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 19.0.0 | 核心 UI 框架 |
| Vite | 5.2.0 | 快速构建工具 |
| TypeScript | 5.2.2 | 类型安全开发 |
| TailwindCSS | 3.4.3 | 样式框架 |
| Recharts | 2.12.7 | K 线图表库 |
| Lucide React | 0.561.0 | 图标库 |

## 项目结构

```
lifekline/
├── index.html              # HTML 入口
├── index.tsx               # React 应用入口
├── App.tsx                 # 主应用组件
├── types.ts                # TypeScript 类型定义
├── constants.ts            # 常量配置（提示词等）
│
├── components/
│   ├── BaziForm.tsx        # 八字输入表单
│   ├── LifeKLineChart.tsx  # K 线图表组件
│   ├── AnalysisResult.tsx  # 分析结果展示
│   └── ImportDataMode.tsx  # 数据导入模式
│
├── services/
│   └── geminiService.ts    # AI 分析服务
│
├── assets/                 # 项目资源
│   ├── 1.png               # 预览图：K 线走势
│   └── 2.png               # 预览图：分析报告
│
├── mock-data.json          # 演示数据
├── vite.config.ts          # Vite 配置
├── tailwind.config.js      # TailwindCSS 配置
└── vercel.json             # Vercel 部署配置
```

## 数据结构

### K 线数据点

```typescript
interface KLinePoint {
  age: number;        // 年龄（虚岁）
  year: number;       // 公历年份
  ganZhi: string;     // 流年干支
  daYun?: string;     // 大运干支
  open: number;       // 开盘价 (0-100)
  close: number;      // 收盘价 (0-100)
  high: number;       // 最高价 (0-100)
  low: number;        // 最低价 (0-100)
  score: number;      // 综合评分
  reason: string;     // 流年详批
}
```

### 分析维度

- **总体评价** - 命盘格局与整体运势
- **性格分析** - 性格特点与行为倾向
- **事业分析** - 适合行业与发展方向
- **财富分析** - 财运状况与理财建议
- **婚姻分析** - 感情运势与婚配建议
- **健康分析** - 健康注意事项
- **六亲分析** - 与家人的关系
- **发展风水** - 方位与环境建议
- **币圈运势** - 交易风格与暴富流年预测

## 项目预览

![详细分析报告](assets/2.png)
*命理分析、币圈运势与风水建议*

## 许可证

MIT License

---

**免责声明**: 本项目仅供娱乐与文化研究，命运掌握在自己手中。切勿迷信，请理性看待分析结果。
