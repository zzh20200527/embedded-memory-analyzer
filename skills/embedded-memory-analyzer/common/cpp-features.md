# C++ 特性审计 (条件执行)

> 仅在 P1 检测到 `.cpp` 文件时执行。完全平台无关。
> 注意：C++ 全局对象构造函数分析已移至 P9 (启动审计)。本阶段仅关注异常/RTTI/vtable 开销。

## 1. C++ 项目确认

```bash
find . -name "*.cpp" -o -name "*.cc" -o -name "*.cxx" | head -5
find . -name "CMakeLists.txt" -exec grep -l "CXX" {} \; | head -3
```

无 `.cpp` 文件 → 跳过整个阶段。

## 2. 异常检测

### 源码扫描

```bash
grep -rn "\btry\b\|\bcatch\b\|\bthrow\b" --include="*.cpp" --include="*.hpp" --include="*.cc" 2>/dev/null
```

### 编译选项

```bash
grep -rn "fno-exceptions\|fexceptions" CMakeLists.txt Makefile *.cmake 2>/dev/null
```

| 编译选项 | 代码无 try/catch | 代码有 try/catch |
|---------|-----------------|-----------------|
| `-fno-exceptions` | 🟢 正确 | 🔴 编译失败 |
| 默认（异常启用） | 🔴 浪费 20-50KB | 🟡 确认必要 |

异常展开表 `.eh_frame` 是主要开销。嵌入式强烈建议 `-fno-exceptions`。

## 3. RTTI 检测

### 源码扫描

```bash
grep -rn "\bdynamic_cast\b\|\btypeid\b" --include="*.cpp" --include="*.hpp" 2>/dev/null
```

### 编译选项

```bash
grep -rn "fno-rtti\|frtti" CMakeLists.txt Makefile *.cmake 2>/dev/null
```

| 编译选项 | 代码无 dynamic_cast | 代码有 dynamic_cast |
|---------|-------------------|-------------------|
| `-fno-rtti` | 🟢 正确 | 🔴 编译失败 |
| 默认（RTTI 启用） | 🟡 浪费 5-15KB | 🟡 确认必要 |

## 4. vtable 统计

```bash
<toolchain>-nm <elf_file> | grep -E 'vtable|_ZTV'
```

- 每个 vtable ~8-24B + 每个虚方法 ~4B 指针
- 大量 vtable → 🟡 考虑是否所有虚函数都必要
- 嵌入式中多态通常是设计过度

## 5. 推荐 CMake 配置

```cmake
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} \
  -fno-exceptions \
  -fno-rtti \
  -fno-use-cxa-atexit")   # 避免全局析构函数注册表
```

## 6. C++ 特性嵌入式适用性

| 特性 | 适用 | 备注 |
|------|------|------|
| constexpr | ✅ 推荐 | 编译期计算，零运行时开销 |
| 模板 | ✅ 推荐 | 编译期展开 |
| RAII (局部对象) | ✅ 推荐 | 栈分配，自动释放 |
| 全局对象 | ⚠️ 谨慎 | 构造函数在 main 前执行（见 P9） |
| new/delete | ❌ 不推荐 | 嵌入式通常禁堆 |
| STL 容器 | ❌ 不推荐 | 依赖堆，内存不可预测 |
| 虚函数/多态 | ⚠️ 谨慎 | 仅当真正的运行时多态需要时 |

已有 `-fno-exceptions` 和 `-fno-rtti` → 🟢 嵌入式最佳实践。
