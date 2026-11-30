<div align="center">
  <img src="assets/banner.svg" alt="艾力 · AI 工程师" width="100%">
</div>

### 关于我

大模型应用工程师。喜欢把原型做成能上线的系统，从一个请求从哪进来，一路想到主链怎么走、走不通去哪、模型和知识从哪来。

做过金融智能体编排、家电售后客服、商品短文本分类和实时会议问答。写代码之前先把失败路径想清楚。

### 作品

| 项目 | 它解决什么 | 技术栈 |
| --- | --- | --- |
| [AgentGo](https://github.com/e2815352-rgb/agentgo) | 面向金融业务的智能体编排平台。四类意图先分流，MCP 统一接入外部系统，写操作强制人工确认，检查点支持中断续跑 | LangGraph · MCP · Milvus · FastAPI |
| [FixSmart 修智通](https://github.com/e2815352-rgb/fix-smart-ai) | 家电售后智能客服。用户端、坐席工作台、师傅端三端联动，检索答案带来源引用，解决不了转人工并一键派单 | FastAPI · BGE-M3 · Milvus · MySQL |
| [Sophon LLMOps](https://github.com/e2815352-rgb/sophon-llmops) | 二手奢品商品短文本分类。三个模型版本按业务线的精度与延迟取舍，统一评测、灰度发布与按版本回滚 | fastText · BERT · Flask · Docker |
| [映答 EchoAnswer](https://github.com/e2815352-rgb/meeting-qa) | 实时会议问答助手。听对方提问，从自己的材料里检索依据，把能直接说出口的回答推到屏幕角落 | PySide6 · 实时语音识别 · DeepSeek |

### 技术栈

- **模型与检索**：fastText、BERT 微调、BGE-M3、Milvus 向量检索、BM25 混合召回
- **编排与接入**：LangGraph、LangChain、MCP、DeepSeek
- **服务与交付**：Python、FastAPI、Flask、PostgreSQL、Redis、Docker、Nginx、Prometheus
- **工程质量**：三版本模型统一评测、上线门槛与灰度回滚、分层测试与覆盖率

### 正在做

准备 AI 大模型方向的求职，同时继续打磨上面几个项目的工程细节。

<div align="center">
  <img src="assets/divider.svg" alt="" width="100%">
</div>
