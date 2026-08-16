# 城投融资定价模型

快速估算城投债发行利率，判定区域/城市风险等级。基于区域经济数据、财政指标、信用评级和市场化定价因子，输出城投债发行利率区间和风险等级判定。

## 安装

方式一（通过Hermes技能中心）：

```bash
hermes skills install https://raw.githubusercontent.com/x18815379395-wq/hermes-city-investment-pricing-model/main/SKILL.md
```

方式二（手动安装，从GitHub克隆）：

```bash
git clone https://github.com/x18815379395-wq/hermes-city-investment-pricing-model.git ~/.hermes/skills/financial-risk/city-investment-pricing-model
hermes reload-skills
```

## 使用方法

覆盖：区域经济数据查询（GDP、财政、债务、人口）、城投信用评级映射、定价因子提取（隐含评级、区域利差、期限溢价）、发行利率区间估算、风险等级判定（高/中/低）。

具体使用方法请参考技能的 `SKILL.md` 文件。

## 许可证

MIT

## 作者

Hermes Agent Contributor
