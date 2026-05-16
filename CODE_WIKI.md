# Agent Skills 项目 Code Wiki

## 项目概述

Agent Skills 是一个由 Anthropic 提供的技能系统仓库，用于扩展 Claude 在各类专业任务中的能力。每个技能（Skill）都是一个自包含的文件夹，包含 `SKILL.md` 指令文件和相关的脚本、资源。

### 项目类型
- **角色**: Claude AI 技能扩展系统
- **许可证**: 混合（Apache 2.0 开源 + 部分专有）
- **技术栈**: Python, JavaScript/TypeScript, Shell

---

## 整体架构

```
/workspace/
├── README.md                      # 项目主文档
├── THIRD_PARTY_NOTICES.md         # 第三方声明
├── .gitignore                     # Git 忽略配置
├── .claude-plugin/                # Claude Code 插件配置
│   └── marketplace.json
├── template/                      # 技能模板
│   └── SKILL.md
├── spec/                          # 规范文档
│   └── agent-skills-spec.md
└── skills/                        # 技能目录（核心内容）
    ├── docx/                      # Word 文档处理
    ├── pdf/                        # PDF 处理
    ├── pptx/                      # PowerPoint 处理
    ├── xlsx/                      # Excel 处理
    ├── mcp-builder/               # MCP 服务器构建
    ├── canvas-design/             # 画布设计艺术
    ├── webapp-testing/            # Web 应用测试
    ├── slack-gif-creator/         # Slack GIF 创建
    ├── algorithmic-art/           # 算法艺术
    ├── theme-factory/            # 主题工厂
    ├── frontend-design/           # 前端设计
    ├── internal-comms/           # 内部通信
    ├── doc-coauthoring/          # 文档协作
    ├── brand-guidelines/         # 品牌指南
    └── skill-creator/            # 技能创建器
```

---

## 主要模块职责

### 1. 文档处理技能 (Document Skills)

#### docx/ - Word 文档处理
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/docx/SKILL.md` | 主编写指南，包含完整工作流 |
| `docx-js.md` | `skills/docx/docx-js.md` | docx-js 库使用文档 |
| `ooxml.md` | `skills/docx/ooxml.md` | OOXML 格式操作文档 |
| `scripts/document.py` | `skills/docx/scripts/document.py` | Document 库核心实现 |
| `scripts/utilities.py` | `skills/docx/scripts/utilities.py` | 工具函数 |
| `ooxml/scripts/pack.py` | `skills/docx/ooxml/scripts/pack.py` | 打包 Office 文件 |
| `ooxml/scripts/unpack.py` | `skills/docx/ooxml/scripts/unpack.py` | 解包 Office 文件 |
| `ooxml/scripts/validate.py` | `skills/docx/ooxml/scripts/validate.py` | OOXML 验证 |

**核心功能**:
- 创建新 Word 文档（使用 docx-js）
- 编辑现有文档（使用 Document 库）
- 文档修订追踪（Redlining workflow）
- 文本提取和格式分析
- 评论和修订操作

#### pdf/ - PDF 处理
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/pdf/SKILL.md` | PDF 处理指南 |
| `forms.md` | `skills/pdf/forms.md` | PDF 表单处理 |
| `reference.md` | `skills/pdf/reference.md` | 高级参考 |
| `scripts/` | `skills/pdf/scripts/` | 各种 PDF 操作脚本 |

**核心功能**:
- 文本和表格提取（pdfplumber）
- PDF 创建（reportlab）
- 表单填充
- PDF 合并/分割
- 元数据处理
- OCR 扫描文档

#### pptx/ - PowerPoint 处理
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/pptx/SKILL.md` | 完整工作流指南 |
| `html2pptx.md` | `skills/pptx/html2pptx.md` | HTML 转 PPTX 指南 |
| `scripts/html2pptx.js` | `skills/pptx/scripts/html2pptx.js` | HTML 转 PPTX 核心库 |
| `scripts/rearrange.py` | `skills/pptx/scripts/rearrange.py` | 幻灯片重排 |
| `scripts/replace.py` | `skills/pptx/scripts/replace.py` | 文本替换 |
| `scripts/inventory.py` | `skills/pptx/scripts/inventory.py` | 幻灯片内容提取 |
| `scripts/thumbnail.py` | `skills/pptx/scripts/thumbnail.py` | 缩略图生成 |

**核心功能**:
- 从模板创建演示文稿
- HTML 转 PPTX 转换
- 幻灯片重排和替换
- 缩略图网格生成
- 文本内容提取

#### xlsx/ - Excel 处理
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/xlsx/SKILL.md` | 电子表格指南 |
| `recalc.py` | `skills/xlsx/recalc.py` | 公式重算脚本 |

**核心功能**:
- 创建带公式的电子表格
- 数据分析和 pandas 集成
- openpyxl 格式化
- 公式验证和重算
- 财务模型标准（颜色编码、格式规范）

### 2. 开发技能 (Development Skills)

#### mcp-builder/ - MCP 服务器构建
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/mcp-builder/SKILL.md` | MCP 服务器开发指南 |
| `reference/mcp_best_practices.md` | `skills/mcp-builder/reference/mcp_best_practices.md` | 最佳实践 |
| `reference/node_mcp_server.md` | `skills/mcp-builder/reference/node_mcp_server.md` | TypeScript 实现指南 |
| `reference/python_mcp_server.md` | `skills/mcp-builder/reference/python_mcp_server.md` | Python 实现指南 |
| `reference/evaluation.md` | `skills/mcp-builder/reference/evaluation.md` | 评估指南 |
| `scripts/evaluation.py` | `skills/mcp-builder/scripts/evaluation.py` | 评估脚本 |
| `scripts/connections.py` | `skills/mcp-builder/scripts/connections.py` | 连接管理 |

**核心功能**:
- MCP 协议服务器开发
- TypeScript/Python 双语言支持
- 工具定义和注册
- 评估测试创建
- 最佳实践指导

#### webapp-testing/ - Web 应用测试
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/webapp-testing/SKILL.md` | 测试指南 |
| `scripts/with_server.py` | `skills/webapp-testing/scripts/with_server.py` | 服务器生命周期管理 |
| `examples/` | `skills/webapp-testing/examples/` | 示例脚本 |

**核心功能**:
- Playwright 自动化测试
- 服务器启动/停止管理
- DOM 检查和元素发现
- 控制台日志捕获

### 3. 创意技能 (Creative Skills)

#### canvas-design/ - 画布设计
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/canvas-design/SKILL.md` | 设计指南 |
| `canvas-fonts/` | `skills/canvas-design/canvas-fonts/` | 字体资源库 |

**核心功能**:
- 设计哲学创作
- PNG/PDF 艺术作品生成
- 视觉表达优先
- 专业排版设计

#### algorithmic-art/ - 算法艺术
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/algorithmic-art/SKILL.md` | 算法艺术指南 |
| `templates/viewer.html` | `skills/algorithmic-art/templates/viewer.html` | HTML 查看器模板 |
| `templates/generator_template.js` | `skills/algorithmic-art/templates/generator_template.js` | 生成器模板 |

**核心功能**:
- p5.js 生成艺术
- 种子随机性
- 交互式参数探索
- 自包含 HTML 工件

#### slack-gif-creator/ - Slack GIF 创建
| 组件 | 路径 | 职责 |
|------|------|------|
| `SKILL.md` | `skills/slack-gif-creator/SKILL.md` | GIF 创建指南 |
| `core/gif_builder.py` | `skills/slack-gif-creator/core/gif_builder.py` | GIF 构建器 |
| `core/easing.py` | `skills/slack-gif-creator/core/easing.py` | 缓动函数 |
| `core/frame_composer.py` | `skills/slack-gif-creator/core/frame_composer.py` | 帧合成器 |
| `core/validators.py` | `skills/slack-gif-creator/core/validators.py` | 验证器 |

**核心功能**:
- PIL 动画生成
- Slack 规格优化
- 缓动动画函数
- GIF 验证

---

## 关键类与函数

### docx/scripts/document.py - Document 库

```python
# 核心 Document 类
class Document:
    def __init__(self, xml_path: str) -> None
    def get_node(self, xpath: str) -> Optional[Any]  # XPath 查询
    def save(self) -> None                            # 保存修改
    def find_paragraphs(self, text: str) -> List     # 查找段落
    def insert_text_after(self, node, text: str)     # 插入文本
    def create_tracked_insertion(self, text: str, rsid: str) -> str
    def create_tracked_deletion(self, text: str, rsid: str) -> str
```

### pptx/scripts/rearrange.py - 幻灯片重排

```python
def rearrange(input_pptx: str, output_pptx: str, indices: str) -> None
# 参数: indices = "0,34,50,52" 格式的幻灯片索引列表
```

### pptx/scripts/replace.py - 文本替换

```python
def replace_text(input_pptx: str, replacements: str, output_pptx: str) -> None
# replacements: JSON 文件路径，包含形状和段落替换
```

### pptx/scripts/inventory.py - 内容清单

```python
def extract_inventory(input_pptx: str) -> Dict
# 返回: { "slide-0": { "shape-0": { placeholder_type, left, top, width, height, paragraphs [...] } } }
```

### xlsx/recalc.py - 公式重算

```python
def recalculate_excel(filepath: str, timeout: int = 30) -> Dict
# 返回: { "status": "success"|"errors_found", "total_errors": int, "error_summary": {...} }
```

### slack-gif-creator/core/gif_builder.py - GIF 构建器

```python
class GIFBuilder:
    def __init__(self, width: int, height: int, fps: int) -> None
    def add_frame(self, image: Image.Image) -> None
    def add_frames(self, images: List[Image.Image]) -> None
    def save(self, path: str, num_colors: int = 128, optimize_for_emoji: bool = False, remove_duplicates: bool = False) -> None
```

### slack-gif-creator/core/easing.py - 缓动函数

```python
def interpolate(start: float, end: float, t: float, easing: str = 'linear') -> float
# easing: 'linear', 'ease_in', 'ease_out', 'ease_in_out', 'bounce_out', 'elastic_out', 'back_out'
```

### mcp-builder/scripts/evaluation.py - 评估脚本

```python
def run_evaluation(server_module, questions_xml: str, model: str) -> Dict
def evaluate_response(question: str, expected: str, actual: str) -> bool
```

---

## 依赖关系

### Python 依赖

| 库名 | 用途 | 技能 |
|------|------|------|
| `defusedxml` | 安全 XML 解析 | docx, pptx |
| `openpyxl` | Excel 文件操作 | xlsx |
| `pandas` | 数据分析 | xlsx |
| `pdfplumber` | PDF 文本/表格提取 | pdf |
| `reportlab` | PDF 创建 | pdf |
| `pypdf` | PDF 基本操作 | pdf |
| `Pillow` | 图像处理 | slack-gif-creator |
| `imageio` | GIF 创建 | slack-gif-creator |
| `numpy` | 数值计算 | slack-gif-creator |
| `playwright` | Web 测试 | webapp-testing |

### JavaScript 依赖

| 库名 | 用途 | 技能 |
|------|------|------|
| `docx` | Word 文档创建 | docx |
| `pptxgenjs` | PowerPoint 创建 | pptx |
| `playwright` | HTML 渲染 | pptx |
| `sharp` | SVG 栅格化 | pptx |
| `react-icons` | 图标库 | pptx |

### 系统依赖

| 工具 | 用途 |
|------|------|
| `pandoc` | 文档格式转换 |
| `LibreOffice` | PDF 转换、公式重算 |
| `poppler-utils` | PDF 处理（pdftotext, pdftoppm） |
| `qpdf` | PDF 操作 |

---

## 项目运行方式

### 1. 安装 Claude Code 插件

```bash
# 在 Claude Code 中注册插件市场
/plugin marketplace add anthropic/skills

# 安装特定技能集
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

### 2. 在 Claude.ai 中使用

所有示例技能已对付费计划用户可用。也可上传自定义技能。

### 3. 通过 API 使用

使用 Anthropic API 的预构建技能或上传自定义技能。

### 4. 技能使用示例

#### Word 文档处理
```bash
# 解包文档
python skills/docx/ooxml/scripts/unpack.py document.docx unpacked/

# 编辑后打包
python skills/docx/ooxml/scripts/pack.py unpacked/ output.docx
```

#### PDF 处理
```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("document.pdf")
writer = PdfWriter()
for page in reader.pages:
    writer.add_page(page)
with open("output.pdf", "wb") as f:
    writer.write(f)
```

#### PowerPoint 重排
```bash
python skills/pptx/scripts/rearrange.py template.pptx output.pptx 0,34,50,52
```

#### Excel 公式重算
```bash
python skills/xlsx/recalc.py output.xlsx 30
```

---

## OOXML 结构参考

### DOCX 文件结构
```
docx.zip/
├── [Content_Types].xml
├── _rels/
│   └── .rels
└── word/
    ├── document.xml        # 主文档内容
    ├── comments.xml        # 批注
    ├── people.xml          # 批注作者
    └── media/              # 嵌入媒体
```

### PPTX 文件结构
```
pptx.zip/
├── [Content_Types].xml
├── _rels/
├── ppt/
│   ├── presentation.xml    # 主演示文稿
│   ├── slides/              # 幻灯片
│   │   ├── slide1.xml
│   │   └── slide2.xml
│   ├── notesSlides/         # 演讲者备注
│   ├── comments/           # 评论
│   ├── slideLayouts/        # 幻灯片布局
│   ├── slideMasters/        # 幻灯片母版
│   ├── theme/               # 主题
│   └── media/               # 媒体文件
```

### OOXML 关键标签
- `<w:ins>` - 插入修订
- `<w:del>` - 删除修订
- `<w:r>` - 文本运行
- `<w:p>` - 段落
- `<a:t>` - 艺术字文本

---

## 财务模型标准 (XLSX)

### 颜色编码
| 颜色 | RGB | 含义 |
|------|-----|------|
| 蓝色文本 | (0, 0, 255) | 硬编码输入 |
| 黑色文本 | (0, 0, 0) | 公式和计算 |
| 绿色文本 | (0, 128, 0) | 同工作表内链接 |
| 红色文本 | (255, 0, 0) | 外部文件链接 |
| 黄色背景 | (255, 255, 0) | 待更新关键假设 |

### 格式标准
- 年份: 文本格式（如 "2024"）
- 货币: `$#,##0` 格式
- 零值: 显示为 "-"
- 负数: 使用括号（如 `(123)`）

---

## Slack GIF 规格

| 参数 | 值 |
|------|-----|
| Emoji GIF | 128×128 像素 |
| 消息 GIF | 480×480 像素 |
| FPS | 10-30 |
| 颜色数 | 48-128 |
| 最大时长 | 3 秒（Emoji） |

---

## MCP 服务器开发流程

1. **研究规划** - 理解 API、规划工具
2. **项目初始化** - TypeScript/Python 项目设置
3. **基础设施** - API 客户端、错误处理、分页
4. **工具实现** - 每个工具的输入/输出模式
5. **测试评估** - MCP Inspector 测试
6. **评估创建** - 10 个独立问答对

---

## 最佳实践

### 代码风格
- 编写简洁代码
- 避免冗长变量名
- 避免不必要的打印语句
- 遵循项目既定的模式

### 文档必读
使用技能前必须完整阅读的文档：
- `docx-js.md` - 创建 Word 文档前
- `ooxml.md` - 编辑 Office 文档前
- `html2pptx.md` - 创建 PPTX 前
- 模板文件 - 创建算法艺术前

### 安全考虑
- 使用 `defusedxml` 进行安全的 XML 解析
- 避免在代码中暴露密钥
- 遵循最小权限原则

---

## 参考链接

- [Agent Skills 官网](https://agentskills.io)
- [Anthropic 官方文档](https://docs.anthropic.com/)
- [Claude 支持](https://support.claude.com/)
- [MCP 协议](https://modelcontextprotocol.io/)
