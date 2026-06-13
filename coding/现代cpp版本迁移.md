# 现代 C++ 迁移实践：从 C++98 到 C++20

**适用场景：** 嵌入式 Linux C++ 应用层，存量 C++98 代码库  
**目标读者：** 团队开发成员、技术 Leader

## 一、背景与迁移目标

当前使用的 C++ 组件化代码整体仍以 C++98 风格为主。由于历史原因，项目中积累了大量自研基础设施，包括线程封装、锁机制、字符串工具、文件操作、智能指针、日志宏和若干平台适配层。这些封装在早期工具链能力有限时有其合理性，但随着 GCC 工具链已经支持 C++20，继续维护“项目私有的第二套标准库”会逐渐带来更高成本。

主要问题体现在三个方面。第一，新人学习成本高，不仅要学习 C++ 标准库，还要理解项目历史封装的语义、边界和隐藏约定。第二，代码风格割裂，新代码、旧代码、AI 生成代码之间容易混用不同抽象，增加审查难度。第三，维护负担重，很多标准库已经成熟解决的问题，私有基础设施仍需要团队自行修 bug、补文档、处理平台差异。

因此，现代 C++ 迁移的目标不是推倒重写，而是在新功能开发、bug 修复和模块重构过程中，逐步用标准库替换私有封装。迁移应遵循三个原则：优先选择收益明确、风险可控的改动；优先在新代码中建立现代写法；对存量模块采用分阶段、可回滚的替换策略。

## 二、C++11/14：先建立现代 C++ 基础

C++11 是现代 C++ 的起点，C++14 则补齐了 C++11 中若干工程上的缺口。对于 C++98 风格代码库而言，C++11/14 的核心价值是：把资源管理、线程同步、类型约束和回调表达方式从“人工约定”升级为“语言和标准库机制”。

### 1. 用标准线程库替代私有线程封装

C++11 将线程、互斥量、条件变量和原子操作纳入标准库。对于已有 pthread 封装的项目，可以逐步迁移到 `std::thread`、`std::mutex`、`std::condition_variable` 和 `std::atomic`。

```cpp
// C++98 + pthread：锁释放依赖人工保证
pthread_mutex_lock(&mutex_);
// ... 若此处异常或提前返回，mutex 可能无法释放
pthread_mutex_unlock(&mutex_);

// C++11：RAII 锁，离开作用域自动释放
std::mutex mtx_;
std::condition_variable cv_;
std::queue<Data> queue_;

void produce(Data d) {
    {
        std::lock_guard<std::mutex> lock(mtx_);
        queue_.push(std::move(d));
    }
    cv_.notify_one();
}

Data consume() {
    std::unique_lock<std::mutex> lock(mtx_);
    cv_.wait(lock, [this] { return !queue_.empty(); });
    Data d = std::move(queue_.front());
    queue_.pop();
    return d;
}
```

这类替换的收益非常直接：锁释放具备异常安全性，线程同步语义更清晰，新人只需学习标准 API，项目内自研线程库的维护压力也会下降。

### 2. 用智能指针表达资源所有权

C++98 代码中裸 `new`/`delete` 是内存泄漏、重复释放和异常安全问题的常见来源。C++11 的 `std::unique_ptr` 和 `std::shared_ptr` 可以把资源所有权写进类型系统中，C++14 的 `std::make_unique` 进一步让业务代码中的裸 `new` 基本消失。

```cpp
// 旧写法：异常路径容易泄漏
Device* dev = new Device("ttyS0");
dev->open();
delete dev;

// C++14：独占所有权，离开作用域自动释放
auto dev = std::make_unique<Device>("ttyS0");
dev->open();

// 共享所有权：适合配置、上下文等共享资源
auto config = std::make_shared<Config>("app.conf");
auto moduleA = ModuleA(config);
auto moduleB = ModuleB(config);
```

迁移时应优先处理业务代码中的裸指针创建点，再逐步替换自研引用计数对象。经验上，`unique_ptr` 应作为默认选择，只有确实存在共享生命周期时才使用 `shared_ptr`。

### 3. 用类型系统减少隐式约定

C++11 的 `enum class` 可以消除传统 `enum` 的命名污染和隐式整数转换问题，特别适合状态机、错误码、设备状态等场景。

```cpp
// 旧写法：枚举值污染命名空间，且可隐式转 int
enum State  { IDLE, RUNNING, ERROR };
enum Result { OK, TIMEOUT };

// 新写法：有作用域，强类型
enum class State  { Idle, Running, Error };
enum class Result { Ok, Timeout };

State s = State::Running;
// if (s == Result::Ok) {}  // 编译错误，避免误比较
```

类似地，`constexpr` 可以替换大量 `#define` 常量，使常量具备类型和作用域；移动语义可以减少缓冲区、字符串、容器返回时的不必要深拷贝；`auto` 和范围 `for` 则能降低模板类型冗长带来的阅读噪音。

### 4. 用 Lambda 和 `std::function` 改善回调表达

C++98 中回调经常依赖函数指针和 `void*` 上下文，类型不安全且逻辑分散。C++11 的 lambda 可以自然捕获上下文，`std::function` 则可以统一存储函数指针、lambda 和成员函数包装后的可调用对象。

```cpp
// 旧写法：上下文靠 void* 传递
static void onDataReceived(void* ctx, const uint8_t* buf, size_t len) {
    auto* self = static_cast<MyHandler*>(ctx);
    self->process(buf, len);
}
serial.setCallback(onDataReceived, this);

// 新写法：上下文通过捕获表达
serial.setCallback([this](const uint8_t* buf, size_t len) {
    process(buf, len);
});
```

这类改动非常适合从新增回调点开始引入，不必一开始就重构全部旧接口。

## 三、C++17：补齐工程常用能力

在完成 C++11/14 的基础现代化后，C++17 可以进一步减少 POSIX 封装、哨兵值约定、`void*` 接口和字符串拷贝等工程问题。它的价值不只是语法更现代，而是让大量项目基础设施可以回归标准库。

### 1. `std::filesystem` 替换文件操作封装

C++98 代码通常依赖 `opendir`、`stat`、`mkdir`、`snprintf` 等 POSIX API 处理路径和文件。`std::filesystem` 提供跨平台路径类型、目录遍历、文件复制、创建目录和存在性检查。

```cpp
#include <filesystem>
namespace fs = std::filesystem;

for (const auto& entry : fs::directory_iterator("/etc/myapp")) {
    if (entry.is_regular_file() && entry.path().extension() == ".conf") {
        LOG("Found config: {}, size: {} bytes",
            entry.path().filename().string(),
            entry.file_size());
    }
}

fs::path logDir = "/var/log/myapp";
fs::create_directories(logDir);
fs::copy_file("app.conf", logDir / "app.conf.bak");
```

迁移后，路径拼接不再依赖手写缓冲区，文件操作接口也更容易被新人和 AI Coding 工具理解。

### 2. `std::optional` 显式表达“可能没有值”

老代码常用 `-1`、`nullptr`、输出参数或错误码表达失败。这些方式依赖调用方记住约定，容易遗漏检查。`std::optional` 可以把“可能没有值”变成接口签名的一部分。

```cpp
std::optional<uint32_t> readRegister(uint32_t addr);

if (auto val = readRegister(0x1000)) {
    use(*val);
} else {
    LOG_ERROR("Register read failed");
}
```

它适合传感器读取、配置查询、设备查找、解析结果等场景。相比隐式哨兵值，`optional` 的接口语义更清楚，也更利于代码审查。

### 3. `std::variant` 和 `std::any` 替代弱类型数据容器

当类型集合固定时，应优先使用 `std::variant` 替代 `union` + 枚举标记。它可以安全持有非 POD 类型，并通过 `std::visit` 进行类型分发。

```cpp
struct TempEvent { float value; };
struct ButtonEvent { int id; bool pressed; };
struct ErrorEvent { std::string message; };

using DeviceEvent = std::variant<TempEvent, ButtonEvent, ErrorEvent>;

void dispatch(const DeviceEvent& event) {
    std::visit([](const auto& e) {
        using T = std::decay_t<decltype(e)>;
        if constexpr (std::is_same_v<T, TempEvent>) {
            handleTemp(e.value);
        } else if constexpr (std::is_same_v<T, ButtonEvent>) {
            handleButton(e.id, e.pressed);
        } else if constexpr (std::is_same_v<T, ErrorEvent>) {
            handleError(e.message);
        }
    }, event);
}
```

当类型集合确实需要运行时开放，例如属性表、插件参数、动态配置项，可以使用 `std::any` 替代 `void*`。简单原则是：类型集合已知用 `variant`，类型集合开放才用 `any`。

### 4. `std::string_view` 与 `std::format` 改善字符串路径

嵌入式 Linux 应用中，协议解析、日志输出、路径拼接会频繁处理字符串。`std::string_view` 可以统一接受 `std::string`、字符数组和字符串字面量，避免不必要的堆分配。

```cpp
void parseFrame(std::string_view data) {
    if (data.starts_with("HEADER")) {
        auto payload = data.substr(6);
        processPayload(payload);
    }
}
```

`std::format` 则提供类型安全的格式化能力，替代 `printf`/`snprintf` 中格式符与参数类型靠人工保证的问题。需要注意的是，GCC 13+ 对 `std::format` 支持更完整；工具链版本较低时，可以先采用 `{fmt}`，后续再平滑迁移。

## 四、C++20：面向架构和底层接口的升级

C++20 的价值更偏向架构和底层能力。它不一定适合在所有模块中立即全面铺开，但在异步 I/O、线程生命周期、日志接口、缓冲区传递和共享内存等场景中非常有针对性。

### 1. 协程改善异步 I/O 结构

嵌入式 Linux 应用常需要同时处理 UART、CAN、网络套接字和定时器。传统方案要么每路 I/O 一个线程，带来线程数量和同步开销；要么使用 `select`/`epoll` 状态机，使业务流程拆散到多个回调和状态变量中。

C++20 协程提供了第三种表达方式：用接近同步代码的结构写异步逻辑。协程挂起时不阻塞线程，I/O 完成后再从挂起点恢复。

```cpp
Task<void> handleConnection(AsyncStream& stream) {
    while (true) {
        auto header = co_await stream.read(sizeof(FrameHeader));
        if (!header) co_return;

        auto frameHeader = parseHeader(*header);
        auto body = co_await stream.read(frameHeader.length);
        if (!body) co_return;

        auto response = processFrame(frameHeader, *body);
        co_await stream.write(response);
    }
}
```

工程上需要注意，C++20 只提供协程语言原语，实际使用通常需要配合 asio、cppcoro 或团队自有调度器。适合优先在 I/O 等待比例高、线程数量多、状态机复杂的模块中试点。

### 2. `std::jthread` 完善线程生命周期管理

C++11 的 `std::thread` 析构时如果没有 `join` 或 `detach` 会触发 `std::terminate`。C++20 的 `std::jthread` 在析构时自动请求停止并 join，同时提供 `stop_token`，可以替代手写 `atomic<bool>` 停止标志。

```cpp
class Worker {
    std::jthread thread_;
public:
    Worker() {
        thread_ = std::jthread([](std::stop_token st) {
            while (!st.stop_requested()) {
                doWork();
            }
        });
    }
};
```

它适合后台服务线程、周期任务、设备监控线程等需要明确生命周期的场景。

### 3. `std::source_location` 升级日志接口

传统日志系统依赖 `__FILE__`、`__LINE__`、`__func__` 宏，导致日志接口必须设计成宏。`std::source_location` 可以作为默认参数自动捕获调用点位置，使日志接口升级为普通函数。

```cpp
void logError(std::string_view msg,
              std::source_location loc = std::source_location::current()) {
    std::cerr << std::format("[ERROR] {}:{} {}: {}\n",
        loc.file_name(), loc.line(), loc.function_name(), msg);
}

logError("sensor read failed");
```

这样日志函数可以重载、组合、传递，也更容易测试。

### 4. `std::span`、`atomic_ref` 和 `to_address` 规范底层接口

嵌入式代码中大量存在 `uint8_t* data, size_t len` 这种指针和长度分离的接口。`std::span` 将二者绑定成一个视图类型，既不拥有数据，也不产生拷贝。

```cpp
void processFrame(std::span<const uint8_t> data) {
    auto header = data.first(4);
    auto payload = data.subspan(4);
    parse(header, payload);
}
```

`std::atomic_ref` 可以在不改变结构体布局的前提下，对共享内存字段或 ABI 固定的普通变量施加原子操作；`std::to_address` 则在模板代码中统一获取智能指针或裸指针的底层地址。它们适合共享内存、DMA、系统调用和底层驱动适配等场景。

## 五、推荐迁移路线图

### 阶段一：新代码先现代化

新功能和 bug 修复优先采用低风险现代写法：`auto`、范围 `for`、`enum class`、lambda、`std::unique_ptr`、`std::make_unique`、`constexpr`。同时用 `[[deprecated]]` 标记不希望继续扩散的私有封装，让编译器帮助团队观察旧接口调用数量。

```cpp
[[deprecated("请使用 std::thread 替代 MyThread")]]
class MyThread { /* ... */ };
```

### 阶段二：模块级替换

选择维护频繁、新人接触多或 bug 高发的模块进行系统替换。典型方向包括：线程封装迁移到标准线程库；裸指针和自研引用计数替换为智能指针；文件操作工具替换为 `std::filesystem`；字符串接口改为 `std::string_view`；返回哨兵值的函数改为 `std::optional`；缓冲区接口逐步改为 `std::span`。

### 阶段三：架构级试点

对异步 I/O 状态机复杂、线程数量多、等待比例高的模块评估协程；对后台服务线程使用 `std::jthread`；对日志系统引入 `std::format` 和 `std::source_location`；对共享内存和固定 ABI 结构体谨慎评估 `std::atomic_ref`。

### 工具链建议

```cmake
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

target_compile_options(myapp PRIVATE
    -Wall
    -Wextra
    -Wdeprecated-declarations
    -Wswitch
)
```

```bash
clang-tidy src/ --checks="modernize-use-nullptr,modernize-use-auto,\
modernize-use-unique-ptr,modernize-use-override" -- -std=c++20
```

## 六、总结

| 阶段 | 核心能力 | 主要收益 |
|------|----------|----------|
| C++11/14 | 标准线程库、智能指针、`enum class`、lambda、`constexpr`、移动语义、`make_unique` | 建立现代 C++ 基础，减少资源泄漏、弱类型枚举、手写回调和宏常量 |
| C++17 | `filesystem`、`optional`、结构化绑定、`variant`、`any`、`string_view`、`format` | 补齐工程常用能力，替换 POSIX 封装、哨兵值、`void*` 和字符串拷贝 |
| C++20 | 协程、`jthread`、`source_location`、`span`、`atomic_ref`、`to_address` | 面向异步架构、线程生命周期、日志系统和底层接口进行升级 |

现代 C++ 迁移的关键不是追逐语法，而是把项目中依赖人工经验维护的隐式规则，逐步转化为标准库、类型系统和工具链能够检查的显式结构。这样做的直接收益是代码更安全、更一致、更容易维护；长期收益是团队和 AI Coding 工具都能围绕标准 C++ 生态形成更稳定的开发闭环。

## 参考资料

- Bjarne Stroustrup, *The C++ Programming Language* (4th Edition)
- Scott Meyers, *Effective Modern C++*
- cppreference.com
- CppCoreGuidelines: https://isocpp.github.io/CppCoreGuidelines/
- GCC C++ 标准支持状态: https://gcc.gnu.org/projects/cxx-status.html
- fmtlib: https://github.com/fmtlib/fmt
- Lewis Baker, cppcoro: https://github.com/lewissbaker/cppcoro