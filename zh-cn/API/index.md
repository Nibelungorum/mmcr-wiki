---
title: 开始
order: 0
---

# API 参考

此节以 Minecraft **26.1.2** 的 MMCR 源码提交 [`0b50ac552`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/tree/0b50ac5526bfc310a94d004b728eb1d1191c60ac) 为基准，记录 Java 公共 API 与 KubeJS 集成层的签名、参数约束、执行语义和示例。


Java 开发使用 **Java 25**，公共 API 位于 `cn.howxu.mmcr.publicapi`。脚本门面还会返回底层实现对象，不能直接套用 Java 公共接口的类型名称。

## 文档

- [JavaAPI](JavaAPI)：完整的 Java 公共 API 参考
- [KubeJS](KubeJS)：完整的 KubeJS 集成层 API 参考

## 彩蛋

 MMCR 仅在当前已经有了14万行代码，而且这个数字应该会不断上升
 
 对于"14万行"这个数据在 JavaAPI 里展示地比较明显，因为这一个只是记录简单信息的文档具有**5562行**
