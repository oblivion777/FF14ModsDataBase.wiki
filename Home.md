# FF14ModsDataBase Wiki

```
        *                           *         *
                       *                .

*
          |\___/|
          )     (             .              '
         =\     /=
           )===(       *
          /     \
          |     |
         /       \
         \       /
  _/\_/\_/\__  _/_/\_/\_/\_/\_/\_/\_/\_/\_/\_
  |  |  |  |( (  |  |  |  |  |  |  |  |  |  |
  |  |  |  | ) ) |  |  |  |  |  |  |  |  |  |
  |  |  |  |(_(  |  |  |  |  |  |  |  |  |  |     asciiart.cc
  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
```

# 磨坊Mod数据库项目预览
[拉磨项目预览](https://commlist.remin.cc/)

[FileMD5Thread 模块文档](https://github.com/oblivion777/FF14ModsDataBase/wiki#filemd5thread-%E6%A8%A1%E5%9D%97%E6%96%87%E6%A1%A3)

## 模块概述

`FileMD5Thread` 是一个多线程处理模块，用于读取文件路径列表，计算每个文件的 MD5 值，并根据文件类型分类写入到 MySQL 数据库中的不同表中。它支持 MOD 文件、图片文件及其他文件类型。

---

## 构造函数

```cpp
FileMD5Thread(char* listFile, char* outMD5File);
```

* `listFile`：包含待处理文件路径的文本文件
* `outMD5File`：用于输出日志的文本文件路径

---

## 公共成员函数

### `int run(sql::mysql::MySQL_Driver* driver);`

执行多线程处理流程：

* 读取文件路径列表
* 多线程计算 MD5 并写入数据库
* 输出处理日志与错误数

### `int fileMD5SumToMySQL(sql::mysql::MySQL_Driver* driver);`

线程执行函数，执行实际的读取、计算、分类、写入 MySQL 的流程。

---

## 私有辅助函数

### `void openIoFile();`

打开输入和输出文件，抛出异常表示失败。

### `void closeIoFile();`

关闭输入输出文件流。

### `void endResetZero(char* str, int strSize);`

将指定的 `char*` 字符串清零。

### `void endResetZero(wchar_t* str, int strSize);`

将指定的 `wchar_t*` 字符串清零。

### `std::string timeTag(tm* ltm);`

生成一个时间戳字符串用于数据库记录主键，包含时间与微小计数器。

### `void initializeFileTypeMap();`

初始化文件扩展名与 `FileType` 的映射表。

### `bool releaseFileTypeMap();`

释放文件类型映射表（设为 `nullptr`）。

### `FileType bpFileType(char* fileName);`

根据文件名后缀判断文件类型，返回 `MOD`、`PICTURE` 或 `OTHER`。

---

## 枚举类型

```cpp
enum class FileType {
    MOD,
    PICTURE,
    OTHER
};
```

表示文件类型，用于决定写入哪个表。

---

## 数据库表说明

* 表名 `mods`：MOD 文件
* 表名 `preview_pics`：图片文件
* 表名 `other`：其他未分类文件

写入字段：

* `id`：使用时间戳生成，唯一
* `filename`：文件名
* `path`：文件所在路径
* `md5` / `pic_md5`：文件内容 MD5
* `path_md5`：路径与文件名的二次 MD5（MOD 文件）

---

## 成员变量（静态）

```cpp
static int errors;                    // 错误计数
static unsigned int timeCount;       // 时间戳计数器
static time_t now;                   // 当前时间缓存
static std::mutex logLock;           // 日志锁
static std::mutex timeTagLock;       // 时间戳生成锁
static std::unique_ptr<std::map<std::string, FileType>> pFileTypeMap; // 文件类型映射表
```

---

## 依赖组件

* MySQL C++ Connector（`sql::mysql::MySQL_Driver`）
* 外部模块：

  * `AlterMySQL::connect(driver)`：建立数据库连接
  * `StrConvertor::utf8ToUnicode()`：UTF-8 转宽字符
  * `StrConvertor::cutStr()`：路径拆分
  * `getFileMD5W()`：计算文件 MD5（宽字符路径）
  * `md5::digestString()`：计算 MD5 字符串摘要

---

## 注意事项

* 多线程通过 `std::mutex` 保护 SQL 与日志操作
* 异常处理机制用于防止中断处理流程
* 文件类型分类通过文件后缀判断

---

## 返回值

* `run()` 和 `fileMD5SumToMySQL()` 最终返回处理中的错误数量
* 返回 `-404` 表示线程创建失败

---

## 示例使用

```cpp
FileMD5Thread task("file_list.txt", "log.txt");
task.run(sql::mysql::get_mysql_driver_instance());
```

---

## 作者建议

* 为提高可维护性，可考虑将 SQL 拼接替换为参数绑定语句（如 `PreparedStatement`）
* 使用智能指针管理资源，如 `std::unique_ptr<thread[]>` 替代裸指针


# 项目所用语言标准与平台说明
本项目采用现代化开发工具与语言标准，以提升代码的可维护性、性能表现与跨平台适配能力。


## 1. 开发与构建环境
集成开发环境：Microsoft Visual Studio 2022

构建系统：MSBuild

Visual Studio 2022 提供对 C++17、C17 以及 .NET 6.0 的完整支持，具备强大的 IntelliSense、诊断工具与多平台编译能力，是现代 C++ 和 .NET 开发的首选环境。

## 2. 编程语言标准

### C++
ISO C++17（编译选项：/std:c++17）

项目 C++ 模块采用 ISO C++17 标准，充分利用如下语言与标准库特性：

结构化绑定（auto [a, b] = ...;）

if constexpr 编译期条件判断

std::optional、std::variant 等现代类型支持

std::string_view 提高字符串处理效率

并发支持增强（如 std::shared_mutex）

### C
ISO C17（2018）（编译选项：/std:c17）

C 模块遵循 ISO C17 标准：

提升跨平台一致性

修复 C11 中若干语言与实现差异问题

更好地与现代 C++ 模块协同工作

### C#

C# 10 利用简洁的语法和增强的模式匹配功能，提高托管代码开发效率。

## 3. 数据库

MySQL 8.0

用于数据持久化与查询，支持 JSON 类型、窗口函数和更高效的索引方案。

## 4. 运行时平台
.NET：.NET 6.0（长期支持版 / LTS）
.NET 6.0 用于构建 Web 服务、工具链组件或托管库模块，具备以下优势：

跨平台支持（Windows / Linux / macOS）

支持最新 C# 10 语法与特性

性能显著提升（包括 GC、JIT、Startup 优化）

长期支持（LTS）保障项目生命周期

![_(:з」∠)_](https://blog.voids.cc/[BBC2C8AC]/%E5%8F%8C%E7%8C%AB%E7%8C%AB.jpg)

# FileMD5Thread 模块文档

## 模块概述

`FileMD5Thread` 是一个多线程处理模块，用于读取文件路径列表，计算每个文件的 MD5 值，并根据文件类型分类写入到 MySQL 数据库中的不同表中。它支持 MOD 文件、图片文件及其他文件类型。

---

## 构造函数

```cpp
FileMD5Thread(char* listFile, char* outMD5File);
```

* `listFile`：包含待处理文件路径的文本文件
* `outMD5File`：用于输出日志的文本文件路径

---

## 公共成员函数

### `int run(sql::mysql::MySQL_Driver* driver);`

执行多线程处理流程：

* 读取文件路径列表
* 多线程计算 MD5 并写入数据库
* 输出处理日志与错误数

### `int fileMD5SumToMySQL(sql::mysql::MySQL_Driver* driver);`

线程执行函数，执行实际的读取、计算、分类、写入 MySQL 的流程。

---

## 私有辅助函数

### `void openIoFile();`

打开输入和输出文件，抛出异常表示失败。

### `void closeIoFile();`

关闭输入输出文件流。

### `void endResetZero(char* str, int strSize);`

将指定的 `char*` 字符串清零。

### `void endResetZero(wchar_t* str, int strSize);`

将指定的 `wchar_t*` 字符串清零。

### `std::string timeTag(tm* ltm);`

生成一个时间戳字符串用于数据库记录主键，包含时间与微小计数器。

### `void initializeFileTypeMap();`

初始化文件扩展名与 `FileType` 的映射表。

### `bool releaseFileTypeMap();`

释放文件类型映射表（设为 `nullptr`）。

### `FileType bpFileType(char* fileName);`

根据文件名后缀判断文件类型，返回 `MOD`、`PICTURE` 或 `OTHER`。

---

## 枚举类型

```cpp
enum class FileType {
    MOD,
    PICTURE,
    OTHER
};
```

表示文件类型，用于决定写入哪个表。

---

## 数据库表说明

* 表名 `mods`：MOD 文件
* 表名 `preview_pics`：图片文件
* 表名 `other`：其他未分类文件

写入字段：

* `id`：使用时间戳生成，唯一
* `filename`：文件名
* `path`：文件所在路径
* `md5` / `pic_md5`：文件内容 MD5
* `path_md5`：路径与文件名的二次 MD5（MOD 文件）

---

## 成员变量（静态）

```cpp
static int errors;                    // 错误计数
static unsigned int timeCount;       // 时间戳计数器
static time_t now;                   // 当前时间缓存
static std::mutex logLock;           // 日志锁
static std::mutex timeTagLock;       // 时间戳生成锁
static std::unique_ptr<std::map<std::string, FileType>> pFileTypeMap; // 文件类型映射表
```

---

## 依赖组件

* MySQL C++ Connector（`sql::mysql::MySQL_Driver`）
* 外部模块：

  * `AlterMySQL::connect(driver)`：建立数据库连接
  * `StrConvertor::utf8ToUnicode()`：UTF-8 转宽字符
  * `StrConvertor::cutStr()`：路径拆分
  * `getFileMD5W()`：计算文件 MD5（宽字符路径）
  * `md5::digestString()`：计算 MD5 字符串摘要

---

## 注意事项

* 多线程通过 `std::mutex` 保护 SQL 与日志操作
* 异常处理机制用于防止中断处理流程
* 文件类型分类通过文件后缀判断

---

## 返回值

* `run()` 和 `fileMD5SumToMySQL()` 最终返回处理中的错误数量
* 返回 `-404` 表示线程创建失败

---

## 示例使用

```cpp
FileMD5Thread task("file_list.txt", "log.txt");
task.run(sql::mysql::get_mysql_driver_instance());
```

---
