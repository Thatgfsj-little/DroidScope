# DroidScope

面向纯文本 Agent 的无头 Android 兼容运行与回归诊断工具。计划用 Rust 驱动 APK 执行、读取界面语义、对齐两个版本的运行事件，并把异常关联到可复查的证据。

**当前阶段为设计与立项。** [完整开发计划及第一阶段任务](docs/ROADMAP.md)

目标用法（尚未实现）

```bash
droidscope run app.apk --at 1s,3s,10s --out runs/demo
droidscope diff old.apk new.apk --out runs/comparison
```

先支持 Linux x86_64 无桌面宿主，优先验证 ARM64 翻译。无需手机、KVM、OCR 或视觉模型。仅测试自有或获授权的应用。

## License

[Apache-2.0](LICENSE) · [No Claude 项目倡议](NO_CLAUDE.md)
