# ap-code

SeedBed — AI-driven autonomous software delivery platform (初版).

## Structure

```
seedbed/
├── registry.py              # 注册中心
├── demo_runner.py           # 主控脚本
├── specs/
│   └── todo_project.json    # AI产出的项目规格
├── agents/
│   └── builder_agent.py     # 模块构建者Agent
├── agent_templates/
│   └── flask_service.py.j2  # Jinja2代码模板
├── generated/               # 动态生成的模块代码
├── tests/
│   └── integration_test.py  # 集成测试
└── requirements.txt
```

## Requirements

- Python 3.10+
- `pip install -r requirements.txt`
