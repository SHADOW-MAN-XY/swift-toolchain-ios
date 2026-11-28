# swift-toolchain-ios

在 macOS 上交叉构建一份**能在 iOS 设备上原生运行**的 Swift 编译器工具链。

产物是纯命令行工具（`swiftc` / `swift-frontend` / `clang` / `ldid` 可用的 Mach-O），
**不是 .app，不注册 SpringBoard，不占常驻内存**。

## 关键参数

| 项 | 值 | 说明 |
|---|---|---|
| Swift | `swift-6.4.3-RELEASE` | 最新稳定版 |
| 部署目标 | iOS **16.0** | 产物 `LC_BUILD_VERSION minos=16.0`，可在 iOS 16.x / 17.x 运行 |
| 目标架构 | `arm64` | arm64e 设备可正常执行 |
| 宿主工具链 | `macosx-arm64` | 在 macOS runner 上构建 |
| iOS stdlib | **自带**（`build-swift-dynamic-stdlib=1`） | 编译器与 app 不依赖系统 Swift runtime |
| LLVM 后端 | 仅 `AArch64` | 砍掉 X86/WASM 后端，构建时间约省一半 |

## 为什么需要自带 stdlib

iOS 17 系统 dyld cache 里的 Swift runtime 约为 5.9，而编译器是 6.4.3 编译的。
若不自带，`swiftc` 启动时会在 `libswiftCore` 里找不到 6.x 符号而崩溃 ——
这正是 Nyxian 内置 CoreCompiler 在 iOS 17 上 SIGBUS 的同类病因。

`build-swift-dynamic-stdlib=1` 产出 `lib/swift/iphoneos/libswiftCore.dylib` 等，
编译器通过 `@rpath` 自行解析，与系统版本解耦。

## 构建

```bash
make swift            # 拉取 Swift + 兄弟仓库源码（较慢）
make swift-toolchain  # 构建 + 打包成 SwiftToolchain.zip
```

CI（`.github/workflows/main.yml`）在 `macos-26` 上执行同样步骤，产物为
`SwiftToolchain.zip` artifact。

可手动触发并选择：
- `swift_branch`：默认 `swift-6.4.3-RELEASE`
- `with_stdlib`：默认 `true`；设为 `false` 则只编编译器（快，但缺 runtime）

## 设备安装

产物目录结构：

```
SwiftToolchain/
  usr/
    bin/     swiftc, swift-frontend, clang, ld, ...
    lib/     LLVM/Swift 库, swift/host/（编译器自身 runtime）
              swift/iphoneos/（iOS 目标 stdlib）
    include/
    share/
```

装到用户可写区（**不碰系统目录**）：

```bash
mkdir -p /var/mobile/Swift
unzip SwiftToolchain.zip -d /var/mobile/Swift
export PATH=/var/mobile/Swift/SwiftToolchain/usr/bin:$PATH
```

roothide / arm64e 环境下，每个 Mach-O 需签名入库：

```bash
ldid -S <binary>
jbctl trustcache add <binary>
```

## 编译使用设备内置 SDK

iOS 设备上 `/usr/share/SDKs/iPhoneOS.sdk`（越狱源 `build-essential` 提供，
版本 iOS 16.1）可直接用：

```bash
swiftc -sdk /usr/share/SDKs/iPhoneOS.sdk \
       -target arm64-apple-ios16.1 \
       -Onone \
       main.swift -o main
```

换用其它版本 SDK 时只需改 `-sdk` 路径，不影响已构建的工具链。

## 上游

派生自 [emexlab/LLVM-On-iOS](https://github.com/emexlab/LLVM-On-iOS)
（其上游为 [XITRIX/LLVM-On-iOS](https://github.com/XITRIX/LLVM-On-iOS)）。
