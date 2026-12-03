# dev_plan：mj2x 待办

> 只列待做项。已完成的工作不写日志,git log 即记录;机制与契约写进设计文档(`doc/techniques/`),回归纪律见 `doc/regc-test-strategy.rst`。

- VMC4 升级档:在 `feat/mj2x-vmc4-mutation` 分支做 period 语义变义的闭环验证,扩展 mjdbg 检测契约（变义强度模型、变义档位下各形态识别命中校验）。
- 测试集（#820）步骤 6:mjdbg 闭环验证,每用例期望 trace 输出 + weakness report 与工具端联动。
- 配置系统 GUI:设计已完成（vite+vue、schema 驱动渲染）,实现表单渲染、校验与导出。
- indy 原生派发合流（RegC 面已完成）:P5 stackc 分支、P7 vmc4 编码前改写式、P10 llvm 模块级缓存分派,三后端消费同一 MIR 载荷;P4 与 F1 随合流评估（编号见 indy 原生派发设计提案）。
- 三后端共享层抽取:待 indy 合流完成后启动,顺序为映射表 → RegisterNatives → indy 解析收尾 → 多维数组,每子项独立提交 + 全量回归;抽取面为类型格点映射表、RegisterNatives 基建、indy bootstrap 运行时解析、多维数组分配。
- 整类下沉（P3）:条件为无反射、无动态类加载、intrinsic 覆盖充分,先单类试点再铺开;排期见 roadmap §2。
- rt_protect Linux rwx 段检测:现代 HotSpot 已实测无误报,旧 JDK/其他 JVM/异常内核环境遇误报再按 safe-env 模式细化 libjvm 自身映射排除。
- RegC 并发残留:jclass 与 methodID 两写间的错配窗（需原子对或 seqlock）、字符串字面量 32 槽缓存瞬时竞态（越界安全）;并发契约见 `mj2x_regc_runtime.c` 文件头。
- backend finalize 无错误通道,三后端失败行为不一致。
- RegC intrinsic 判定热点:每条 Call 重复 match 6-10 次,应函数级一次算好 decision;统一 analyze 与 emit 的 registry 视图。
- 性能遗留:SSA 构建 O(n²)（fallthroughBlock 线性扫 / findBlockByLabel / reaching_def 无邻接表）;JAR 输出每条目全量拷贝;llvmir GlobalStringTable::intern 线性查。
- 跨仓（libs 层）:libjbytecode `Type::getArgumentTypes("")` 空描述符越界读,是 IndyBootstrapPlanTest 非确定性失败的根因;入口加 `length < 2` 检查显式抛 invalid_argument,测试改用合法最小描述符,需跨仓回归。
- 命名豁免基调:std::string vs Utf8String、int vs i32 在 CLI/codegen/后端三层各自为政,需在 AGENTS 层面定一次边界。
- LLVM 后端 + CFF:纯 SSA 无内存槽会被优化器还原,需 inline-asm 屏障或模块级 volatile 槽;dispatcher 存活缺自动化 CI 断言,目前人工跑 `work/cff_probe/` 对照。
- 交叉编译后续切片（需决策）:fat JAR + 多 ABI jar 嵌入 + NativeLoader 按平台挑选注册、bundled zig / toolchain 反射自动发现、darwin/mach ABI 档。
- Gradle 插件 + Java SDK SPI（需决策）:可替换 packer/compiler 的显式 LifecycleEvent API。
- packer（需决策）:代码段流加密 + 两阶段 loader + 免落盘,加签名流水线。
- CRT DLL 跨运行缓存（需决策）:约 12-20ms/次,解密 DLL 落盘持久化与「不落明文 DLL」约束冲突,接受现状或重评约束。
- benchmark 默认输入路径（需决策）:`-InputJar` 可覆盖,默认 Downloads 目录,改仓库样本路径或提升为配置项。
- CI runner 安装 llvm/clang（#1122 方向 1）:unittest skip 下限 4→2,integration LLVM 列 28 例转实跑。
- POSIX 600 文件权限:spool/临时文件 `Files.createFile` + posix attrs 收紧（Windows 无影响）。
- DEF_HEX 零注册死宏退役:删宏或注明口径;负值校验声明口径为 DEF_INT/DEF_U64 两类宏 + vmc4-seed/native-lib-key 两支手写校验器。
- llc / clang++ 的 SKIP 判定面缩小:待 LLVM 标准安装未上 PATH 的环境入档再开工。
- #1194:模板 glob 并入 `src/generated/` 下任意 .c/.cpp,当前 CLI 专有无风险,开放手工放置需加来源约束。
- 枚举 values/valueOf intrinsic 登记时机:现仅枚举类自身转换时点登记,调用方类先编译时调用点退通用 JNI 路径（fail-closed 仅损优化）;根治需编译序无关的登记时机。
- 锁协议 v2 写入归档页:mkdir 抢锁 + owner.txt + 验 own 后释放、tests/gates 不持锁、单 target 单命令,供 sub agent 会话引用。
- 测试分层策略文档:删已实施的计划期表格,保留分层策略与覆盖率审计方法学。
- 代码注释与 Doxygen 组名的评审代号退役（如 `regc_r3_abi`）,文档侧已完成。
