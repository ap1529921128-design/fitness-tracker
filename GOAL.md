# FitTracker Pro — 减脂与饮食热量分析仪表盘

## 目标

构建一个纯前端（HTML + CSS + JS）减脂与饮食热量分析仪表盘，数据与页面分开存储，支持每日持续更新、趋势追踪、分享截图生成。

## 技术架构

- **UI**: 单页 HTML（index.html），内嵌 CSS 和 JavaScript
- **图表**: Chart.js 4.x（CDN: https://cdn.jsdelivr.net/npm/chart.js）
- **截图**: html2canvas（CDN: https://cdn.jsdelivr.net/npm/html2canvas）
- **数据**: 两个 JSON 文件 (data/profile.json, data/meals.json)
- **图标**: Font Awesome 6（CDN: https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css）
- **字体**: Google Fonts（Noto Sans SC + Inter，CDN 加载）
- **无后端依赖**，所有计算在浏览器端完成

## 项目结构

```
fitness-tracker/
├── index.html              # 主页面（所有 UI + JS + CSS 内嵌）
├── GOAL.md                 # 本 Spec 文档
├── README.md               # 项目说明
├── .gitignore
├── data/
│   ├── profile.json        # 用户基础信息
│   └── meals.json          # 每日饮食记录数组
├── screenshots/            # 生成的分享截图（用户手动保存）
└── assets/                 # 预留资源目录
```

## 数据模型

### data/profile.json

```json
{
  "age": 29,
  "gender": "male",
  "height_cm": 172,
  "current_weight_kg": 65,
  "target_weight_kg": 55,
  "activity_level": "sedentary",
  "daily_exercise": "15min HIIT",
  "bmr": null,
  "tdee": null,
  "target_calories": null,
  "last_updated": "2026-06-15"
}
```

说明：bmr、tdee、target_calories 从 HTML 页面计算后回写到该文件。  
活动等级固定为 sedentary（久坐），不提供其他选项。

### data/meals.json

```json
[
  {
    "date": "2026-06-15",
    "weight_kg": 65.0,
    "meals": [
      {
        "type": "breakfast",
        "time": "08:30",
        "description": "用户输入的饮食描述",
        "photo_path": "data/photos/2026-06-15-breakfast.jpg",
        "foods": [
          {
            "name": "白米饭",
            "estimated_weight_g": 150,
            "calories_per_100g": 116,
            "calories_low": 120,
            "calories_mid": 174,
            "calories_high": 210,
            "protein_g": 2.8,
            "carbs_g": 25.6,
            "fat_g": 0.3,
            "role": "主食",
            "confidence": "high",
            "reasoning": "标准碗白米饭约150g"
          }
        ],
        "oils_sauces": [
          {
            "name": "花生油",
            "estimated_volume_ml": 10,
            "calories": 90,
            "protein_g": 0,
            "carbs_g": 0,
            "fat_g": 10,
            "confidence": "medium",
            "reasoning": "家常炒菜用油量估算"
          }
        ]
      }
    ],
    "total_calories": 0,
    "total_protein": 0,
    "total_carbs": 0,
    "total_fat": 0
  }
]
```

**meal.type 取值范围**: breakfast, lunch, dinner, snack

**foods[].role 取值范围**: 主食, 蛋白质, 蔬菜, 水果, 零食, 饮品, 其他

**foods[].confidence 取值范围**: high（有明确包装标签）, medium（估算但可靠）, low（模糊估计）

**注意**: 
- 避免重复计算烹饪油（统一放在 oils_sauces 数组中，不重复出现在 foods 中）
- 酱料同样放在 oils_sauces 中
- 每餐的 total_calories 由 foods 和 oils_sauces 的 calories_mid 之和计算
- 整日的 total_calories 由各餐合计加总

## 核心计算公式

使用 Mifflin-St Jeor 公式：

**BMR（男性）** = 10 × 体重(kg) + 6.25 × 身高(cm) − 5 × 年龄 + 5

当前值：10 × 65 + 6.25 × 172 − 5 × 29 + 5 = 650 + 1075 − 145 + 5 = **1585 kcal**

**TDEE** = BMR × 1.2（sedentary，久坐办公）

**减脂目标热量** = TDEE − 500 = **1902 − 500 = 1402 kcal**

**每日建议缺口**: 300-500 kcal，对应约 0.3-0.5kg/周减重速度

**宏量营养素建议比例**:
- 蛋白质: 30%（目标 105g/天，基于 1.6g/kg 体重）
- 碳水: 40%（目标 140g/天）
- 脂肪: 30%（目标 47g/天）

## UI 布局要求

### 整体风格
- 浅色主题，清爽现代
- 主色调：#4ECDC4（青绿色）+ #FF6B6B（珊瑚红，用于热量警戒）
- 辅助色：#2C3E50（深灰蓝文字），#F7F8FA（浅灰背景）
- 圆角卡片设计，柔和阴影
- 移动端优先，响应式

### 页面结构（从上到下）

#### 1. 顶部标题栏
- 主标题「FitTracker Pro」字号 24px（适当缩小）
- 副标题「减脂与饮食热量分析」
- 右上角「分享模式」按钮（隐藏趋势区域，保留基础目标 + 每日记录 + 饮食分析）

#### 2. 基础目标卡片
- 用户基本信息行：29岁 / 172cm / 65kg → 55kg / 久坐 / 15min HIIT
- BMR：1585 kcal
- TDEE：1902 kcal
- 每日减脂目标：1402 kcal

#### 3. 每日记录区域（核心交互区域）
- 日期选择器（默认今天）
- 当前体重输入（kg，浮点数）
- 添加餐次按钮（早餐/午餐/晚餐/加餐）

##### 每餐卡片
- 餐次类型标签 + 时间输入
- 饮食描述文本框（用户描述吃了什么）
- 照片上传（可选，用 file input，显示缩略图）
- **食物列表**：
  - 食物名称
  - 估算重量（g）
  - 每100g热量
  - 热量区间（低-中-高，自动根据重量计算）
  - 蛋白质/碳水/脂肪（g）
  - 食材作用（选择：主食/蛋白质/蔬菜/水果/零食/饮品/其他）
  - 可信度（高/中/低）
  - 估算依据文本
- **烹饪油/酱料列表**（同样结构，但用量为 ml，且标记来源）
- **添加食物** 和 **添加油/酱** 按钮
- **食物热量占比饼图**（各食物在餐中的热量占比）
- **三大营养素供能比例**（蛋白质/碳水/脂肪 占比条）

#### 4. 每日汇总区域
- 总摄入热量 / 目标热量 / 剩余额度（进度条显示）
- 三大营养素总量（g）及目标对比
- 蛋白质/碳水/脂肪供能百分比

#### 5. 趋势区域（共享模式下隐藏）
- **体重趋势图**（折线图，X轴日期，Y轴体重kg，标注目标线55kg）
- **每日摄入热量趋势图**（柱状图，X轴日期，Y轴热量，叠加目标热量线）
- **累计热量缺口趋势图**（柱状图，绿色=盈余，红色=缺口，显示累计值）

#### 6. 分享模式功能
- 点击「分享模式」按钮 → 隐藏趋势区域
- 显示「生成截图」按钮
- 生成可发布的长截图
- 页面顶部出现提示文字「📱 分享模式 — 趋势已隐藏」

## 功能交互要求

### 数据持久化
- 页面加载时从 data/meals.json 和 data/profile.json 读取数据
- 用户添加/修改饮食记录后，提供「保存到文件」按钮（下载 JSON 文件）
- 同时支持 localStorage 缓存，避免刷新丢失

### 数据加载方式
由于是纯 HTML 页面，使用 fetch() 加载同目录下的 JSON 文件。
如果 fetch 失败（文件不存在），使用默认值初始化。

### 计算实时响应
- 用户输入食物重量/热量后，所有计算（热量区间、餐占比、日汇总、进度条）立即更新
- 图表在数据变化后自动重绘

### 输入便利性
- 支持通过键盘 Enter 快速添加食物
- 食物数量自动聚焦到下一个输入框
- 可信度选择使用下拉选择框

### 错误处理
- 重量输入必须为正数
- 热量输入必须为正数
- 日期不能为空
- 所有输入均有合法的初始默认值

## 分享截图功能

html2canvas 实现：
1. 点击「生成截图」按钮
2. 捕获 DOM 中 #share-content 容器
3. 设置为手机比例（1080 × 1920 或 1080 × 自适应）
4. 自动下载 PNG 文件（文件名: fitness-YYYY-MM-DD.png）
5. 提示用户保存到 screenshots/ 目录

## 验收标准

1. 打开 index.html → 页面正常渲染，显示用户信息和计算值
2. BMR/TDEE/目标热量显示正确（1585/1902/1402）
3. 添加一餐 + 两个食物 → 餐内饼图 + 日汇总更新
4. 添加第二天的数据 → 趋势图显示两条数据点
5. 点击「分享模式」→ 趋势区域隐藏
6. 点击「生成截图」→ 下载 PNG 文件
7. 点击「保存到文件」→ 下载更新的 meals.json
8. 刷新页面 → 数据保留（需重新加载 JSON 文件）

## 注意事项

1. **不要使用任何构建工具**，纯 HTML 单文件
2. **不要在数据文件中包含测试数据**，初始 meals.json 为空数组
3. profile.json 的 bmr/tdee/target_calories 首次从页面计算后回填
4. 所有 CDN 资源使用最新稳定版
5. 响应式设计，在手机和桌面都能良好显示
6. 数据文件编码为 UTF-8
  
## 实施步骤（按顺序）

1. 创建 data/profile.json 和 data/meals.json（空数据文件）
2. 创建 index.html（包含完整功能）
3. 在浏览器中打开测试
4. git commit + push

开始实现。
