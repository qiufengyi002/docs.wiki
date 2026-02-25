<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Android 开发 Agent 方案设计文档</title>
    <style>
        :root {
            --primary-color: #4285f4;
            --secondary-color: #34a853;
            --accent-color: #fbbc04;
            --warning-color: #ea4335;
            --text-primary: #202124;
            --text-secondary: #5f6368;
            --background: #ffffff;
            --surface: #f8f9fa;
            --border: #dadce0;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
            line-height: 1.6;
            color: var(--text-primary);
            background-color: var(--background);
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 40px 20px;
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 4px 20px rgba(66, 133, 244, 0.3);
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            font-weight: 700;
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            font-weight: 300;
        }

        .toc {
            background-color: var(--surface);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 25px;
            margin: 25px 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        .toc h2 {
            color: var(--primary-color);
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        .toc ul {
            list-style: none;
            padding-left: 0;
        }

        .toc li {
            padding: 8px 0;
            border-bottom: 1px solid var(--border);
        }

        .toc li:last-child {
            border-bottom: none;
        }

        .toc a {
            text-decoration: none;
            color: var(--text-primary);
            font-weight: 500;
            transition: color 0.2s;
        }

        .toc a:hover {
            color: var(--primary-color);
        }

        section {
            margin: 30px 0;
            padding: 25px;
            background-color: var(--background);
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            border: 1px solid var(--border);
        }

        h2 {
            color: var(--primary-color);
            margin-bottom: 20px;
            font-size: 1.8rem;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--primary-color);
        }

        h3 {
            color: var(--text-primary);
            margin: 20px 0 15px;
            font-size: 1.4rem;
        }

        h4 {
            color: var(--text-secondary);
            margin: 15px 0 10px;
            font-size: 1.2rem;
        }

        p {
            margin: 10px 0;
            color: var(--text-primary);
        }

        .architecture-diagram {
            background-color: var(--surface);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
            font-family: 'Courier New', monospace;
            white-space: pre;
            overflow-x: auto;
        }

        .code-block {
            background-color: #2d2d2d;
            color: #f8f8f2;
            border-radius: 6px;
            padding: 20px;
            margin: 15px 0;
            font-family: 'Courier New', monospace;
            font-size: 0.9rem;
            overflow-x: auto;
        }

        .highlight {
            background-color: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 15px;
            margin: 15px 0;
            border-radius: 0 6px 6px 0;
        }

        .warning {
            background-color: #f8d7da;
            border-left: 4px solid #dc3545;
            padding: 15px;
            margin: 15px 0;
            border-radius: 0 6px 6px 0;
        }

        .success {
            background-color: #d1ecf1;
            border-left: 4px solid #17a2b8;
            padding: 15px;
            margin: 15px 0;
            border-radius: 0 6px 6px 0;
        }

        .info {
            background-color: #e2e3e5;
            border-left: 4px solid #6c757d;
            padding: 15px;
            margin: 15px 0;
            border-radius: 0 6px 6px 0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            background-color: var(--background);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        th, td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid var(--border);
        }

        th {
            background-color: var(--primary-color);
            color: white;
            font-weight: 600;
        }

        tr:hover {
            background-color: var(--surface);
        }

        .emoji {
            font-size: 1.2em;
            margin-right: 8px;
        }

        .module-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .module-card {
            background-color: var(--surface);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 20px;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .module-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
        }

        .module-card h4 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        .footer {
            text-align: center;
            padding: 30px;
            margin-top: 40px;
            border-top: 1px solid var(--border);
            color: var(--text-secondary);
        }

        @media (max-width: 768px) {
            body {
                padding: 10px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .module-list {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1> Android 开发 Agent 方案设计文档</h1>
        <div class="subtitle">基于 FangApp 项目的 AI 自动化开发方案 | 2026-02-24</div>
    </header>

    <nav class="toc">
        <h2>📑目录</h2>
        <ul>
            <li><a href="#core-idea">一、核心思路</a></li>
            <li><a href="#architecture">二、Agent整体架构</a></li>
            <li><a href="#modules">三、关键模块详解</a></li>
            <li><a href="#technology">四、技术选型建议</a></li>
            <li><a href="#roadmap">五、分阶段实施路线图</a></li>
            <li><a href="#fangapp-specific">六、针对 FangApp 项目的特殊考虑</a></li>
            <li><a href="#mvp">七、最小可行方案（MVP）</a></li>
        </ul>
    </nav>

    <section id="core-idea">
        <h2>一、核心思路</h2>
        <p>整个 Agent 的本质是：将一个大型 LLM 与 FangApp 项目知识库深度绑定，形成一个"懂你项目"的自动化编码助手。</p>
        
        <div class="highlight">
            <span class="emoji">⚡</span> 通过多模态 AI 的能力，Agent能够同时理解文字需求描述和UI 设计图，并基于对项目代码库的深度理解，自动生成符合项目规范的 Android 代码，最终通过编译验证确保代码质量。
        </div>
        
        <p>Agent将基于 FangApp 项目的架构特点：</p>
        <ul>
            <li><strong>模块化架构</strong>：组件化设计（component-xinfang, component-esf, component-zufang等）</li>
            <li><strong>命名规范</strong>：com.soufun.app包名前缀，SoufunConstants常量定义</li>
            <li><strong>技术栈</strong>：Kotlin + Java开发，ARouter路，AndroidX组件</li>
            <li><strong>架构模式</strong>：MVC/MVP，BaseActivity基继承体系</li>
        </ul>
    </section>

    <section id="architecture">
        <h2>二、Agent整体架构</h2>
        
        <div class="architecture-diagram">
┌──────────────────────────────────────────────────┐
│                  用户输入层                         │
│   需求描述 (文字) + 设计图 (截图/Figma)              │
└──────────────┬───────────────────────────────────┘
              ▼
┌──────────────────────────────────────────────────┐
│             需求理解 & 任务拆解模块                  │
│   - 多模态 LLM设计图                           │
│   -将需求拆解为具体的开发子任务                       │
│   - 生成任务清单 (Task List)                        │
└──────────────┬───────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────┐
│              项目知识库 (RAG)                       │
│   - 代码结构索引 (模块关系、类继承链、ARouter路由)      │
│   - 编码规范 &模式库 (包名规范、Base类使用)           │
│   - API/组件文档 (网络层、自定义View、工具类)          │
│   -历实现样例 (已完成的类似功能作为 few-shot)        │
└──────────────┬───────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────┐
│              代码生成 &执行模块                      │
│   - 基于上下文生成 Activity/Fragment/View 文件        │
│   - 修改已有文件 (添加属性、方法、注册路由等)            │
│   - 自动处理文件间依赖 (import, ARouter注解等)         │
└──────────────┬───────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────┐
│             验证 &反馈模块                         │
│   - Gradle编译检查                                 │
│   -分析 (Lint, Kotlin Compiler)                │
│   -截对比 (生成的UI vs 设计图)                     │
│   - 人工 Review                                │
└──────────────────────────────────────────────────┘
        </div>
    </section>

    <section id="modules">
        <h2>三、关键模块详解</h2>

        <h3>3.1需求理解 & 任务拆解</h3>
        <p>这是 Agent 的"大脑"，负责把模糊的需求变成具体的开发任务。</p>
        
        <h4>输入：</h4>
        <ul>
            <li>产品需求文字描述（例如："在新房模块增加一个楼盘对比功能，支持3个楼盘同时对比"）</li>
            <li>设计图截图（UI、颜色、字号等视觉信息）</li>
        </ul>
        
        <h4>处理过程：</h4>
        <ul>
            <li>使用多模态 LLM（如 GPT-4o、Gemini）解析设计图，识别 UI元（RecyclerView、CardView、自定义View等）</li>
            <li>结合文字需求，拆解为开发子任务</li>
        </ul>
        
        <h4>任务拆解示例（针对 FangApp）：</h4>
        <div class="code-block">
任务清单示例：
1. [Model]      创建 XFCompareItemModel，字段：projectName, price, location, tags
2. [Network]    在 XinfangApi 中新增 requestCompareProjects 方法
3. [View]       创建 XFCompareItemView (自定义View)，布局参考设计图
4. [Activity]   创建 XFCompareActivity，继承 BaseActivity
5. [Router]     注册 ARouter路 @Route(path = "/xinfang/compare")
6. [Integration] 在新房列表页添加对比入口按钮
        </div>

        <h3>3.2 项目知识库（RAG）— 最核心、最关键</h3>
        <div >
            这是区分"通用代码生成"和"懂你项目的 Agent"的关键！你需要为 Agent建一套项目专有的知识库，包含：
        </div>

        <table>
            <thead>
                <tr>
                    <th>知识类型</th>
                    <th>内容</th>
                    <th>作用</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>模块架构图谱</td>
                    <td>component-* 模块依赖关系、ARouter路映射</td>
                    <td>让 Agent知代码该放在哪个模块</td>
                </tr>
                <tr>
                    <td>编码规范</td>
                    <td>com.soufun.app包名规范、BaseActivity继、ARouter 使用</td>
                    <td>生成的代码风格一致</td>
                </tr>
                <tr>
                    <td>架构模式模板</td>
                    <td>MVC模式下 Model/View/Activity 的标准写法</td>
                    <td>生成的代码架构一致</td>
                </tr>
                <tr>
                    <td>组件库文档</td>
                    <td>自定义 View（FangImageView、ProgressView）、网络请求封装、工具类</td>
                    <td>复用已有组件，不重复造轮子</td>
                </tr>
                <tr>
                    <td>Few-shot样</td>
                    <td>已完成的类似功能的完整代码（如新房详情页、二手房列表页）</td>
                    <td>作为 LLM 的参考范例</td>
                </tr>
            </tbody>
        </table>

        <h4>知识库构建流程（针对 FangApp）：</h4>
        <div class="code-block">
1.扫项目目录     → 生成模块依赖图谱 (settings.gradle)
2. 解析 Java/Kotlin 文件 → 提取类名、方法签名、ARouter注解
3. 分析 import 关系  →构建依赖图谱
4. 提取关键代码模式   → 生成 few-shot模板
5. 人工补充         →编码规范文档、业务术语表
6.向存储       → 使用 Embedding存向量数据库
        </div>

        <h3>3.3 代码生成模块</h3>
        <p>基于任务清单 +知库检索结果，逐个生成代码文件。</p>
        
        <h4>生成流程（以创建一个新页面为例）：</h4>
        <div class="code-block">
Step 1: 从知识库检索类似的 Activity 实现 (Few-shot)
        -: component-xinfang/xinfang/src/main/java/com/soufun/app/activity/xf/
        -找到相似功能: XFDetailActivity 作为参考

Step 2: 从知识库获取项目编码规范
        -包名: com.soufun.app.activity.xf
        -基:继承 BaseActivity
        - ARouter: @Route(path = "/xinfang/{功能名}")

Step 3:构造 Prompt:
"参考以下已有实现 [附上 XFDetailActivity完整代码]，
遵循以下命名规范 [com.soufun.app 包名结构，BaseActivity继]，
创建一个新的 Activity，功能是 [需求描述]，
UI布参照 [设计图解析结果]"

Step 4: LLM 生成 Activity 文件
Step 5: 自动添加 import、注册 ARouter路、配置依赖等胶水代码
        </div>

        <h3>3.4 验证 & 反馈模块</h3>
        <p>生成的代码必须经过验证，确保可编译、逻辑正确：</p>
        
        <ul>
            <li><strong>编译检查</strong>：调用 ./gradlew assembleDebug尝编试编译，捕获错误 → 自动修复循环</li>
            <li><strong>静态分析</strong>：用 Android Lint、Kotlin Compiler检查代码质量问题</li>
            <li><strong>UI 对比（高级）</strong>：运行模拟器截图，与设计图做像素级对比</li>
            <li><strong>人工 Review 关卡</strong>：关键节点暂停，等待开发者确认后再继续</li>
        </ul>
    </section>

    <section id="technology">
        <h2>四、技术选型建议</h2>
        
        <table>
            <thead>
                <tr>
                    <th>组件</th>
                    <th>推荐方案</th>
                    <th>理由</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>LLM</td>
                    <td>GPT-4o / Claude 3.5 / Gemini 2.0</td>
                    <td>多模态能力 + 强代码生成</td>
                </tr>
                <tr>
                    <td>Agent</td>
                    <td>LangChain / LangGraph / AutoGen</td>
                    <td>成熟的 Agent编排框架</td>
                </tr>
                <tr>
                    <td>向量数据库</td>
                    <td>ChromaDB / Pinecone / FAISS</td>
                    <td>存储项目知识库的 Embedding</td>
                </tr>
                <tr>
                    <td>代码解析</td>
                    <td>Tree-sitter (Java/Kotlin) / Android Lint</td>
                    <td>精准解析 Android 代码语法树</td>
                </tr>
                <tr>
                    <td>编译验证</td>
                    <td>Gradle CLI / Android Studio API</td>
                    <td>原生 Android编译能力</td>
                </tr>
                <tr>
                    <td>UI</td>
                    <td>GPT-4o Vision / Gemini Vision</td>
                    <td>设计图解析</td>
                </tr>
                <tr>
                    <td>编排语言</td>
                    <td>Python / Kotlin</td>
                    <td>丰富的 AI 生态 / 与项目语言一致</td>
                </tr>
            </tbody>
        </table>
    </section>

    <section id="roadmap">
        <h2>五、分阶段实施路线图</h2>

        <div class="module-list">
            <div class="module-card">
                <h4> Phase 1：基础版（1-2周）</h4>
                <ul>
                    <li>手动整理项目知识库（编码规范、架构模式、few-shot样例）</li>
                    <li>构建简单的 Prompt 模板，能根据需求描述生成单个文件</li>
                    <li>手动验证生成的代码</li>
                </ul>
            </div>

            <div class="module-card">
                <h4> Phase 2：半自动版（2-4周）</h4>
                <ul>
                    <li>自动扫描项目、构建代码索引</li>
                    <li>实现 RAG：根据需求自动检索相关的已有代码作参考</li>
                    <li>接入 Gradle 自动编译检查</li>
                    <li>支持多文件生成（Model + View + Activity 一次性生成）</li>
                </ul>
            </div>

            <div class="module-card">
                <h4> Phase 3：全自动版（1-2月）</h4>
                <ul>
                    <li>接入多模态能力，直接理解设计图</li>
                    <li>实现 Agent Loop：生成 →编译 → 修复错误 →再编译</li>
                    <li>支持修改已有代码（而不只是新建）</li>
                    <li>UI截自动对比验证</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="fangapp-specific">
        <h2>六、针对 FangApp 项目的特殊考虑</h2>
        
        <div class="info">
            <span class="emoji">💡</span>基于对 FangApp 项目的深度分析，有以下特殊点需要重点关注：
        </div>

        <h3>6.1架特点</h3>
        <ul>
            <li><strong>组件化架构</strong>：各业务模块独立（component-xinfang, component-esf, component-zufang），Agent需要理解模块间依赖关系</li>
            <li><strong>路由机制</strong>：ARouter 作为核心路由框架，所有页面跳转都通过注解实现</li>
            <li><strong>基类体系</strong>：BaseActivity、BaseFragment等基类封装了大量通用逻辑</li>
            <li><strong>混合开发</strong>：Java + Kotlin，需要同时支持两种语言的代码生成</li>
        </ul>

        <h3>6.2命名规范</h3>
        <ul>
            <li><strong>包名规范</strong>：严格遵循 com.soufun.app.{module}.{subpackage} 结构</li>
            <li><strong>类名规范</strong>：Activity 以 Activity 结尾，Fragment 以 Fragment 结尾</li>
            <li><strong>常量定义</strong>：统一使用 SoufunConstants全局常量</li>
        </ul>

        <h3>6.3技术栈适配</h3>
        <ul>
            <li><strong>网络层</strong>：基于 OkHttp + 自封装的网络框架，需要理解现有网络请求模式</li>
            <li><strong>图片加载</strong>：FangImageView 自定义图片加载组件</li>
            <li><strong>UI组件</strong>：大量自定义 View（ProgressView、MoreScreenPopup等）</li>
            <li><strong>工具类库</strong>：BaseStringUtils、BaseUtils等基础工具类</li>
        </ul>

        <h3>6.4 业务逻辑特点</h3>
        <ul>
            <li><strong>房地产领域</strong>：楼盘、房源、价格、区域等专业术语</li>
            <li><strong>复杂业务流程</strong>：搜索、筛选、详情、下单等多步骤流程</li>
            <li><strong>数据结构复杂</strong>：大量实体类和数据模型</li>
        </ul>

    </section>

    <section id="mvp">
        <h2>七、最小可行方案（MVP）</h2>
        
        <div >
            <span class="emoji">⚠️</span> 如果想快速验证思路，建议从这个最小方案开始：
        </div>

        <h3>核心功能验证</h3>
        <p>选择一个相对简单的功能模块进行验证，例如"在新房列表页添加一个简单的筛选功能"</p>

        <h3>技术实现要点</h3>
        <div class="code-block">
# Python 伪代码示意

def android_dev_agent(requirement: str, design_image: str = None):
    # 1. 加载 FangApp 项目知识库
    knowledge = load_project_knowledge("/path/to/FangApp")
    
    # 2. 分析项目结构
    project_structure = analyze_fangapp_structure(knowledge)
    
    # 3.检索相关代码样例
    similar_code = rag_search(knowledge, requirement, 
                              module="component-xinfang")
    
    # 4.构造 prompt
    prompt = f"""
你是一个 Android 开发专家，负责在 FangApp 项目中实现新功能。

## 项目信息
-包名规范: com.soufun.app
-基: BaseActivity, BaseFragment
-路框架: ARouter
- 模块结构: {project_structure}

##参实现
{similar_code}

## 需求
{requirement}

请按照项目规范，生成所需的 Java/Kotlin 文件。
确保:
1.正确的包名和类名
2.继承正确的基类
3. 添加必要的 ARouter 注解
4. 使用项目现有的工具类和组件
"""

    # 5. LLM 生成代码
    generated_code = llm.generate(prompt)
    
    # 6.验证和修复
    compiled_code = auto_fix_and_compile(generated_code)
    
    return compiled_code
        </div>

        <h3>验证指标</h3>
        <ul>
            <li>生成的代码能够成功编译通过</li>
            <li>代码符合项目编码规范</li>
            <li>功能逻辑正确实现</li>
            <li>与设计图基本一致</li>
        </ul>

        <h3>成功标准</h3>
        <div class="highlight">
            <span class="emoji">🎯</span> MVP 成功标准：
            <ul>
                <li>能够生成一个简单的筛选功能模块</li>
                <li>代码编译通过，无严重错误</li>
                <li>基本功能可运行</li>
                <li>代码质量符合项目规范</li>
            </ul>
        </div>
    </section>

    <div class="footer">
        <p><strong>文档版本</strong>: v1.0 | <strong>最后更新</strong>: 2026年2月24日 | <strong>作者</strong>: Android开发Agent设计团队</p>
        <p>基于 FangApp 项目架构特点定制的 Android 开发自动化解决方案</p>
    </div>
</body>
</html>