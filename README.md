# Cyber-Kawaii Idol Scrapbook

一个用于生成原创 Y2K cyber-kawaii 偶像粉丝杂志拼贴海报的 Codex skill。

## 支持能力

- 单人肖像、双人互动、三人三角构图、4–6 人小组和 7 人以上成员档案
- 九种可选择子风格，并支持基于参考图的单风格或主次组合推荐
- 多人模式下明确人物数量、参考图映射、站位、距离、动作、接触、视线和视觉层级
- Glossy Fan-Zine Archive、Cyber Chrome Idol、Hyperpop Colorburst 等 Y2K 拼贴方向
- 统一处理布局、色彩、字体、图像碎片、光影、材质和生成后质量检查

## 在 Codex 中使用

将此目录放入：

```text
%USERPROFILE%\\.codex\\skills\\cyber-kawaii-idol-scrapbook
```

然后使用 `$cyber-kawaii-idol-scrapbook` 调用。没有指定子风格时，skill 会先展示完整子风格菜单；指定多人时，会先建立人物关系与构图计划。

## 目录

- `SKILL.md`：主工作流
- `references/substyles.md`：九种子风格
- `references/style-card.md`：布局、色彩、字体、材质和提示词规则
- `references/multi-person.md`：多人关系、身份一致性和多人 QA 规则
- `cases/`：本次工作流中的生成案例

## 案例说明

案例目录只收录生成海报和视觉测试结果，不收录 Pinterest 批量下载的原始图片，也不包含未授权的原始参考素材。详见 [`cases/README.md`](cases/README.md)。

## 原创与参考说明

参考图只用于抽取构图、色彩、光影、材质和图像策略。生成时应重新设计布局、短文字、装饰系统和碎片组合，避免复制原图的 logo、水印、名人身份、完整排版或长段落文字。
