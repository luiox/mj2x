# mj2x：Bytecode to Native Compiler

把 Java 字节码(`.class` / `.jar`)按方法转译为 C 源码并编译为 native 库,原方法标记为 `native`,经 JNI 与 Java 运行时互操作。定位为半 AOT 编译器:被翻译的方法在构建期完成 native 化,其余代码保持 JVM 执行。

## 构建

```bash
xmake f --with_tests=y           # 开测试(gtest 经 xrepo 自动拉取)
xmake build mj2x-cli             # CLI
xmake build mj2x_unittest        # 单元测试
```

## 运行

```bash
# 单 class：翻译 + 生成 C（方法标 native）
mj2x-cli -i Hello.class -o Hello_native.class --emit-c Hello.c

# 完整 jar：整体翻译 + 编译 DLL 并内嵌（运行命令不变）
mj2x-cli -i app.jar -o app_protected.jar --emit-c app.c --compile
java -cp app_protected.jar app.Main

# 测试
xmake build mj2x_unittest && xmake run mj2x_unittest --gtest_brief=1

# 界面语言:默认简体中文;--lang 或 MJ2X_LANG 切换
mj2x-cli --lang en_US --help
```

详细用法见 [doc/user-guide.rst](doc/user-guide.rst)。

## 文档

设计规格层（rst，Sphinx 构建，引用面由 `doc/check_refs.py` 检查），入口见 [doc/index.rst](doc/index.rst)。



