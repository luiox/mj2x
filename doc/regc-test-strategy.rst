.. _regc-test-strategy:

RegC 测试分层与执行命令
=======================

状态：定稿

RegC 单测按耗时分成三层。改动后按影响面选组，收尾/CI 跑全量。所有命令在仓库根目录执行（xmake 的 ``-P <repo>``\ 参数在本机 xmake 版本上有解析问题，直接以仓库为工作目录运行即可；配置被 ``-P <子项目>``\ 破坏后，先 ``xmake f -c -p windows -m release --with_tests=y``\ 重置再 ``xmake build <target>``\ ）。

.. _regc-test-strategy-layers:

三层分组
--------

.. list-table::
   :header-rows: 1
   :widths: auto

   * - 层
     - 测试套件（gtest filter）
     - 耗时
     - 何时必跑
   * - 快组（毫秒级）
     - ``RegCTest.*``\ 、``RegCIntrinsicTest.*``\ 、 ``RegCIntrinsicRegistryTest.*``\ 、``RegCCompareIntrinsicTest.*``\ 、 ``RegCLdcClassTest.*``
     - 秒级
     - 每次 RegC 改动必跑
   * - 中速组（IR/emitter，不编译生成代码）
     - ``RegCBackendTest.*``\ 、``Vmc4BackendTest.*``\ 、 ``Vmc4ComputedGotoEmitTest.*``
     - 十秒级
     - 涉及 IR/emitter/flow 时跑
   * - 慢速组（编译生成代码 + 启动 JVM）
     - ``RegCBackendE2E.*``\ 、``RegCBackendE2EHarnessTest.*``\ 、 ``RegCSafeEnvE2E.*``\ 、``CliTest.*``
     - 约 90 秒
     - 收尾/提交前/CI

.. _regc-test-strategy-commands:

执行命令
--------

.. code-block:: sh

   # 重置配置（root 配置被 -P <子项目> 破坏后必做，见下）
   xmake f -c -p windows -m release --with_tests=y

   # 构建
   xmake build mj2x-cli
   xmake build mj2x_unittest

   # 快组
   xmake run mj2x_unittest --gtest_filter="RegCTest.*:RegCIntrinsicTest.*:RegCIntrinsicRegistryTest.*:RegCCompareIntrinsicTest.*:RegCLdcClassTest.*"

   # 中速组
   xmake run mj2x_unittest --gtest_filter="RegCBackendTest.*:Vmc4BackendTest.*:Vmc4ComputedGotoEmitTest.*"

   # 慢速组
   xmake run mj2x_unittest --gtest_filter="RegCBackendE2E.*:RegCBackendE2EHarnessTest.*:RegCSafeEnvE2E.*:CliTest.*"

   # 全量
   xmake run mj2x_unittest

.. _regc-test-strategy-benchmark:

快速迭代主验证路径（13-probe 对比 os30）
----------------------------------------

.. code-block:: sh

   # 一条命令：RegC 全量转换 -> 编译 native -> 嵌入 -> 预热 1 轮 + 3 轮取样 -> 对比 os30，报告落盘
   pwsh -File benchmark/jvm_obfuscator_test_benchmark.ps1 -JdkHome <jdk-home> -Runs 3 -SkipBuild

见 ``benchmark/README.md``\ 。

.. _regc-test-strategy-xmake-stability:

xmake 配置稳定性
----------------

- 现象：``xmake f -P <子项目目录>``\ （如 native_project）会破坏 root 配置，之后 ``xmake build mj2x-cli``\ 报 ``invalid argument: mj2x-cli``\ （target 列表失效）。
- 规避：脚本/文档统一用 ``xmake f -c ...``\ 重置后再构建；benchmark 脚本内部已按此处理（``-P``\ 显式指定 + 每次 ``-c``\ 重置）。
- 本机注意：``xmake -P <repo> build <target>``\ 形态偶发解析失败，直接以仓库为工作目录运行 ``xmake build <target>``\ 更可靠。

.. _regc-test-strategy-regression-discipline:

全量回归纪律
------------

- 长期保留的回归检查,测试清理不得顺手删除:round-trip 字节保真对照检查、maxs/SMT 与 javac 对照检查。
- 性能数据必须先做覆盖率审计。
- llvm sample E2E 外呼 ``mj2x-cli.exe``\ ,验证前须确认 CLI 已重建（``xmake build mj2x-cli``\ ）,否则跑的是旧发射器（#894 教训）。
- unittest/integration 的 skip 数含环境性 skip（本机无 clang/zig 时 LLVM 列 exec 编译与性能检查整列跳过）,跨机对数时 skip 差异属环境差异,不构成回归判据,对数只看 passed/failed。
