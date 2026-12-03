# 【H5】「领取」葡语统一改为 Resgatar

范围：H5 前台葡语语言包（pt-BR）全站替换，只改翻译，不改中文和页面逻辑。

## 一、替换规则

| 中文含义 | 原葡语 | 改为 | 示例 |
|---|---|---|---|
| 领取（动词） | coletar / Coletar | resgatar / Resgatar | 去领取：Coletar → Resgatar |
| 一键领取 | Coletar Tudo | Resgatar Tudo | — |
| 可领取 | Coletável | Resgatável | 可领取金额 {0}：Coletável {0} → Resgatável {0} |
| 已领取 / 被领取 | coletado / coletados / Coletado | resgatado / resgatados / Resgatado | 今日已领：Coletado hoje → Resgatado hoje |
| 领取（名词） | coleta / Coleta | resgate / Resgate | 领取时间：Hora de Coleta → Hora de Resgate |
| 领取（名词，带冠词） | na coleta | no resgate | 领取失败：Falha na coleta. → Falha no resgate. |

- 每条文案只替换上表中的词，其余内容保持不变。
- 「收集」含义的 coletar 不替换，保持原文。目前有以下 2 条：

| 编号 | 页面 | 中文 | 葡语（保持不变） |
|---|---|---|---|
| 310005 | 挖矿活动页 | 最多可收集 {amount} 个水晶。 | Colete até {amount} cristais. |
| 350011 | 抽奖活动规则 | 会员可通过充值或投注获得抽奖券，消耗抽奖券参与抽奖。收集到的道具可兑换对应奖金，每集齐一套道具可兑换一次奖金； | Os membros podem obter bilhetes de rifa depositando ou apostando, e participar do sorteio consumindo bilhetes de rifa. Os adereços coletados podem ser trocados por bônus correspondentes. Cada conjunto de adereços coletados pode ser trocado por um bônus; |

## 二、验收

- 葡语语言包中「领取」含义的文案不再出现 coletar、Coletável、coletado、coleta。
- 「收集」含义的文案保持原样。
