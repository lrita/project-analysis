# 语言适配:C++

## 1. 识别标志

- **源文件扩展名**:`.cc` `.cpp` `.cxx` `.h` `.hpp` `.hh` `.hxx`
- **构建/清单文件**:`CMakeLists.txt`、`WORKSPACE`/`BUILD`(Bazel)、`Makefile`、`conanfile.txt`/`vcpkg.json`
- **共存信号**:头文件与实现分离;`#include`;命名空间。常见于性能核心层,上层可能用别的语言。

## 2. 典型模块布局

- 常见 `src/` + `include/`,或按功能分子目录;大项目用 Bazel 多 target。
- 模块边界:目录 + 构建 target(CMake target / Bazel `cc_library`)。注意头文件对外暴露的接口才是模块的公共 API。

## 3. API 入口形式

- 对外服务:gRPC(`.proto` + 生成的 service)、brpc/Thrift、HTTP 框架(如 Pistache、cpp-httplib)。
- 扫描:找 `.proto` 服务定义、`RegisterService`/路由注册、`main()` 里的服务启动。
- 库形态项目:对外 API = 公共头文件里的类/函数声明。

## 4. 对象生命周期的语言化体现

- **常驻对象**:单例(`static` 局部 / Meyers Singleton)、全局对象、进程启动时 `new` 并长期持有的对象(连接池、线程池、模型池、配置管理器)。注意谁 own(`unique_ptr`/`shared_ptr`/裸指针)。
- **请求上下文对象**:每请求栈上或堆上创建的 Request/Context 对象,常通过参数或 `shared_ptr` 传递;注意跨线程传递时的生命周期。
- **异步更新数据**:后台线程定时刷新的配置/词典/模型。读写隔离常用:双缓冲 + 原子指针替换、RCU、`shared_mutex` 读写锁、`std::atomic<shared_ptr>`。

## 5. 并发/执行模型

- 模型:多线程 + 线程池;可能有 asio/协程(C++20 coroutine)。
- 术语:数据竞争(data race)、内存序(memory order)、happens-before。
- 同步原语:`std::mutex`/`shared_mutex`/`atomic`/`condition_variable`;无锁结构。
- 陷阱:悬垂指针/引用、`shared_ptr` 循环引用、未同步的共享可变状态、静态初始化顺序。

## 6. 构建·依赖·测试工具

- 构建:CMake(`cmake && make`)、Bazel(`bazel build //...`);产物为可执行文件/静态库/动态库。
- 依赖:Conan/vcpkg,或 WORKSPACE 里的外部依赖、系统库。
- 测试:GoogleTest/Catch2;`ctest` 或 `bazel test`。
- 统计:排除 `build/`、生成的 `.pb.cc`/`.pb.h`(protobuf 生成代码可单列)。
