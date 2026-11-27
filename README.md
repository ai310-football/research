# AI310 足球数据研究

基于五万多场已完赛比赛、46 个联赛的历史统计。每一份研究只回答一类问题：**历史上到底是怎么样的**。

完整的图表、分联赛明细和数据截止日期见 **[ai310.football/research](https://ai310.football/research)**。这个仓库是方法和主要结论的公开说明。

## 主要结论

### 进球
- **双方都进球的比例是 52.7%**，几乎和抛硬币一样。联赛之间相差 25.7 个百分点，而对单场比赛的判断只能拉开 8.8 个百分点：差别主要在选哪个联赛，而不是选哪场比赛。
- **半场 0-0 之后**，四场里有三场下半场不会两边都进球（75.3%）。全场 3 球以上的比例从平时的水平降到 16.0%，平局率从 26.6% 升到 38.8%。
- 46 个联赛 × 6 个预测分位的大小球兑现率，见 [进球地图](https://ai310.football/research/goal-map)。

### 比分
- **1-1 是最常见的比分**，大约每八场出现一次（公允赔率 8.03）。
- 同样是 0-0，不同联赛差别很大：阿根廷乙级联赛的公允赔率是 6.19，澳超是 21.9。
- 主客镜像：净胜球越大，主队占优越明显。赢 1 球时主队是客队的 1.21 倍，赢 5 球时是 2.31 倍。

### 主客场
- 客队一球不进的比例是 31.8%，主队是 23.3%。**43 个联赛的方向全部一致**。
- 按地区、联赛、年份拆开看，包括 2020 年空场比赛的那段时期。

### 领先与翻盘
- 半场领先的一方有 73.5% 拿下全场，被翻盘只有 8.4%。
- 这个比例在 46 个联赛之间**没有显著差别**（16.2 个百分点的跨度属于噪音）。这是一条负面结果，照样公开。

### 联赛特征
- 统计了十二个维度，**只有六个在联赛之间真正分得开**。
- 阿根廷乙级联赛每 7 场就有一场 0-0，澳超要 20 场才有一场。
- "最容易翻盘的联赛"这类排行榜，跨度只有 3 个百分点，是噪音而不是联赛特征。详见 [联赛之最](https://ai310.football/research/personality)。

### 赔率与盘口
- 赔率决定让几球：主胜赔率 1.70 左右对应让半球或半一，1.30 左右对应一球半或球半，和行业对照表 30 档全部吻合。
- 常见的直觉大多经不起检验：最冷门的那一档长期回报最差，而赔率 1.30 以下的大热门损耗最小。

## 方法

- **数据范围**：只用已完赛比赛的最终结果。"预测分位"来自赛前模型，赛后不做修正。
- **显著性**：联赛之间的差异要通过统计检验才算结论。跨度看起来很大、但没通过检验的，明确标为噪音，不包装成结论。
- **负面结果照写**：没有通过检验的发现，同样公开。

## 相关页面

| 内容 | 链接 |
|---|---|
| 全部研究 | [ai310.football/research](https://ai310.football/research) |
| 进球地图 | [ai310.football/research/goal-map](https://ai310.football/research/goal-map) |
| 联赛之最 | [ai310.football/research/personality](https://ai310.football/research/personality) |
| 联赛图鉴 | [ai310.football/atlas](https://ai310.football/atlas) |
| 联赛赛程 | [ai310.football/leagues](https://ai310.football/leagues) |
| 杯赛大全 | [ai310.football/tournaments](https://ai310.football/tournaments) |

---

## English summary

Historical statistics from 50,000+ finished matches across 46 football leagues, published at **[ai310.football/research](https://ai310.football/research)**.

- Both teams score in 52.7% of matches. Leagues differ by 25.7 points; match-level prediction moves it by only 8.8.
- 1-1 is the most common scoreline (about one match in eight).
- Away teams fail to score 31.8% of the time vs 23.3% for home teams, with the same sign in all 43 leagues tested.
- A half-time leader wins 73.5% of the time. The variation between leagues is not significant; this negative result is published as well.
- Only 6 of 12 league "personality" dimensions separate leagues beyond noise.
