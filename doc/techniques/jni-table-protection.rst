.. _jni-table-protection:

safe-env（JNI 函数表快照恢复）
================================

状态：已实现

快照 JNI 函数表，每个启用 safe-env 的方法入口恢复一次；进入方法后 JNI 调用走快照表，表上被改动的槽位对这些调用不生效。

.. list-table::
   :header-rows: 1
   :widths: auto

   * - 项
     - 值
   * - 对标术语
     - 无通用业界名；本仓内称 safe-env
   * - 作用层
     - 发射端（入口恢复）+ 运行时（快照/fail-closed）
   * - 开关
     - ``--regc-safe-env`` / ``--regc-safe-env-debug``
   * - 后端
     - RegC ✅ / StackC ❌ / LLVM ❌ / VMC4 ❌
   * - 默认
     - 关

作用于什么
------------

JNI 函数表（``JNINativeInterface_``\ ）是 native 层最常被 hook 的面：改一个 ``CallObjectMethod``\ 的槽位就能记录所有 JNI 调用、改一个 ``FindClass``\ 就能监控类加载。整个 native 层的可观测性基本建立在这张表上。

mjdbg 侧有 JNI-hook 分析工具可作常驻对照测试；safe-env 需要这个常驻工具才能成为可回归的 E2E 指标。

机制
------

#. **捕获**\ ：``JNI_OnLoad``\ 时对当前线程的 JNI 函数表做快照。
#. **恢复**\ ：每个启用 safe-env 的方法入口，把表恢复成快照内容。

于是 hook 的生效窗口被压到进入启用方法之前，方法内部的 JNI 调用走的是快照表。

fail-closed 与调试模式
------------------------

**捕获时表已污染则 ``JNI_OnLoad``\ fail closed**\，这是关键设计。若快照本身是被 hook 过的表，恢复只会把 hook 当作基线反复还原，反而固化了外部改动。宁可加载失败也不带着污染快照继续。

``--regc-safe-env-debug``\ 是调试观察模式：检出 hook 只打告警不 fail（隐含开启 ``--regc-safe-env``\ ），用于排查到底是谁在 hook。

代价
------

.. list-table::
   :header-rows: 1
   :widths: auto

   * - 维度
     - 影响
   * - 性能
     - 每方法入口一次表恢复（memcpy 量级）
   * - 兼容性
     - **fail-closed 会让合法环境加载失败**\ 。任何正常 hook（APM、监控 agent、调试器）都会触发
   * - 覆盖面
     - 只覆盖本线程 / 本 env 的表；调用方在外部做的观测不受影响

兼容性这一条是它默认关的原因：真实用户环境里 JNI 表被第三方 agent 改动并不罕见。

适配边界与暴露面
------------------

- **在恢复之后 hook**\ ：hook 方若在启用方法入口之后再改表（例如在被调用的 Java 方法里），恢复不覆盖。
- **绕过 JNI 直接调实现**\ ：拿到 ``JNINativeInterface_``\ 背后真实函数地址后，不查表也能调。
- **非 JNI 观测面**\ ：native 断点、内存扫描、ETW 等不走 JNI 表，safe-env 不覆盖。

与其他技术的关系
------------------

- 与 **运行时检查点**\ （:ref:`runtime-anti-debug`\ ）互补：一个恢复 JNI 表，一个查调试器 / JVMTI agent。两者可叠。
- 与 **native→native 直调**\ 同向：直调减少了 JNI 边界数量，safe-env 覆盖剩余的边界。
