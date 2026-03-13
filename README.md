# openclaw-compliance

> openclaw配置文件合规性自动防御检查工具

---

## 项目简介

openclaw 作为自主AI开发工具，其自动化部署能力极大提升了效率，但也带来了合规风险。**openclaw-compliance** 通过智能规则引擎，在部署前检测配置文件的合规性，提前识别风险，让AI创新与安全并重。

---

## 核心功能

- 🛡️ **危险权限检测**：自动识别可能导致数据泄露的权限配置
- 📝 **审计日志检查**：确保所有操作可追溯、可审计
- 🌍 **环境隔离验证**：防止测试/生产环境配置混淆
- ⚡ **实时风险预警**：在部署前提前发现问题，阻断风险
- 📊 **合规评分报告**：生成详细的合规评估报告（JSON/Markdown）

---

## 快速开始

### 安装

```bash
# 使用Go安装
go install github.com/autodefend/openclaw-compliance/cmd/openclaw-compliance@latest
使用
# 检查openclaw配置文件
openclaw-compliance check --config /path/to/openclaw/config.yaml

# 输出JSON格式报告
openclaw-compliance check --config config.yaml --output json

# 输出Markdown报告
openclaw-compliance check --config config.yaml --output markdown
示例输出
✓ 审计日志已启用
✓ 环境隔离已配置
⚠ 检测到生产环境删除权限（风险等级：高）
✗ 未发现熔断机制配置

总体评分：6/10（需改进）

建议：
1. 移除生产环境的删除权限
2. 添加熔断机制配置
配置规则
当前支持的检查规则：
规则ID	描述	风险等级
R001	审计日志检查	高
R002	危险权限检查	高
R003	环境隔离检查	中
R004	熔断机制检查	中
R005	权限最小化检查	中
与 autodefend 系列的关系
本项目是 autodefend AI安全防护生态 的一部分：
autodefend-collection - 集合仓库
autodefend-protocol - AI安全协议标准
autodefend-openclaw - 同一工具的品牌版本
开发路线图
v0.1.0（当前版本）
 基础CLI框架
 核心规则引擎
 YAML配置解析
 基础报告生成
v0.2.0（计划中）
 自定义规则支持
 Web报告可视化
 CI/CD集成
 GitHub Actions插件
v1.0.0（未来）
 企业级功能
 多语言支持（Python/Java SDK）
 SaaS服务平台
贡献指南
欢迎提交Issue和Pull Request！
Fork 本仓库
创建特性分支 (git checkout -b feature/AmazingFeature)
提交更改 (git commit -m 'Add some AmazingFeature')
推送到分支 (git push origin feature/AmazingFeature)
开启 Pull Request
开源协议
MIT License
联系方式
GitHub: @autodefend
Issues: https://github.com/autodefend/openclaw-compliance/issues
让openclaw更安全，让AI部署更放心。
