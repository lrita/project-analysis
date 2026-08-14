# 语言适配:Python

## 1. 识别标志

- **源文件扩展名**:`.py` `.pyi`(类型存根)
- **构建/清单文件**:`pyproject.toml`、`setup.py`/`setup.cfg`、`requirements.txt`、`Pipfile`、`poetry.lock`
- **共存信号**:`import`/`from ... import`、`__init__.py`、缩进代码块。

## 2. 典型模块布局

- 包 = 含 `__init__.py` 的目录(或 PEP 420 命名空间包);常见 `src/<pkg>/` 或根下直接放包。
- 模块边界:Python package/module;Web 项目常按 app 划分(Django app、FastAPI router 模块)。

## 3. API 入口形式

- FastAPI:`@app.get`/`@router.post` 装饰器 + Pydantic 模型。Flask:`@app.route`/蓝图。
- Django:`urls.py` 的 urlpatterns + views;DRF 的 `ViewSet`/`APIView`。gRPC:`.proto` + `grpc` 生成代码。
- 扫描:grep 装饰器 `@app.`/`@router.`;看 `urls.py`、`main.py`/`asgi.py`/`wsgi.py` 入口。

## 4. 对象生命周期的语言化体现

- **常驻对象**:模块级全局变量(import 时初始化,进程内唯一)、单例模式、FastAPI 的 `lifespan`/启动事件里创建的连接池/客户端、Django 的 app config。
- **请求上下文对象**:每请求的 Request 对象、依赖注入(FastAPI `Depends`)产出的 per-request 对象、`contextvars`(异步安全的请求上下文,替代 threadlocal)。
- **异步更新数据**:后台任务(`asyncio` task、Celery、APScheduler)定时刷新的缓存/配置;模块级可变全局的热更新。读写隔离:GIL 提供部分原子性,但复合操作仍需 `Lock`;异步下用不可变替换。

## 5. 并发/执行模型

- 模型:**GIL** 限制多线程无法真正并行 CPU 计算;I/O 密集用多线程/asyncio,CPU 密集用多进程(`multiprocessing`)或原生扩展。
- 术语:GIL、event loop、coroutine(`async`/`await`)、`contextvars`。
- 同步:`threading.Lock`/`RLock`、`asyncio.Lock`、`queue.Queue`、`multiprocessing` 的进程间通信。
- 陷阱:误以为多线程能并行加速 CPU 任务;async 函数里混入阻塞调用卡住事件循环;模块级可变全局的并发写。

## 6. 构建·依赖·测试工具

- 构建/环境:pip + venv、Poetry、uv、conda;通常无编译产物(解释型)。
- 依赖:`requirements.txt`/`pyproject.toml [project.dependencies]`/`poetry.lock`。
- 测试:pytest、unittest;`pytest`/`python -m unittest`。
- 统计:排除 `venv/`/`.venv/`/`__pycache__/`/迁移文件(Django migrations 可单列);注意 vendored 依赖。
