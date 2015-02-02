## 文件列表

|     头文件           |作用|
|---------------------|---------------------------------------------------------------------------------|
|browse.h             |`RunBrowsePython`，调用`browse.py`，该脚本功能：简单的Web服务，用于浏览依赖关系图|
|build.h              ||
|build_log.h          |保存编译过程中每条命令的记录|
|clean.h              |封装了删除编译过程中生成的文件的操作|
|debug_flags.h        |控制调试模式的几个变量|
|depfile_parser.h     |解析`gcc's -M`得到的依赖信息|
|deps_log.h           |在编译命令运行的过程中会动态地输出额外的依赖信息，比如头文件依赖。类`DepsLog`会在编译过程中收集这些信息并用在接下来的编译中使用|
|disk_interface.h     |操作磁盘文件的接口及实现|
|edit_distance.h      |用于计算两个字符串之间的编辑距离|
|eval_env.h           |键值对？环境变量？（目前不确定作用）|
|exit_status.h        |退出状态|
|getopt.h             |解析命令行参数，注：这里的函数在libc中是有的，但Windows平台没有|
|graph.h              |图的一些数据结构，（重点）|
|graphviz.h           |生成`GraphViz .dot`文件|
|hash_map.h           |哈希表|
|includes_normalize.h |用于统一Windows平台上源代码中的include路径|
|lexer.h              |*.ninja文件的词法分析|
|line_printer.h       |打印输出信息，支持覆盖当前行输出，截断输出等|
|manifest_parser.h    |*.ninja文档的语法解析|
|metrics.h            |Debug统计信息|
|msvc_helper.h        |类`CLParser`（CL参数解析）和`CLWrapper`（同步调用CL），封装了与`Visual Studio's cl.exe`相关的操作|
|state.h              |状态（目前不清楚）|
|string_piece.h       |用于减少使用std::string的字符串类，char*指针的封装|
|subprocess.h         |子进程，`异步`|
|test.h               |测试使用|
|timestamp.h          |`typedef int TimeStamp`时间戳|
|util.h               |工具集|
|version.h            |版本，1.从字符串中解析版本信息，2.检查版本之间是否兼容|
|win32port.h          |win32上`int16_t, uint16_t, int64_t, uint64_t`的数据类型|

## 编译

```bash
$ ./configure.py --bootstrap
```
运行上面的命令，在生成`build.ninja（ninja用的编译文件）`的过程中，同时会编译出一个版本的`ninja`，然后使用该可执行程序重新根据生成的`build.ninja`编译出可以使用的`ninja`。目前感觉后面这一步有点多余。

## 链接
* http://martine.github.io/ninja/manual.html
* http://guiquanz.me/2014/07/28/a_intro_to_Ninja/