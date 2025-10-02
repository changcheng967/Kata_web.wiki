# KataGo Training Report: KW10–KW22

## Abstract
This page documents the evaluation of KataGo models KW10 through KW22.  
Each model was tested in 20-game matches against the FMGo7 baseline (Elo 14085).  
We analyze win rates, Elo progression, and efficiency to understand training dynamics, highlight peaks, and identify regressions.

---

## Methodology
- **Baseline**: FMGo7 fixed at Elo 14085  
- **Evaluation**: 20 games per model  
- **Metrics**:
  - **Win rate (%)**: Percentage of games won
  - **Calculated Elo**: Elo rating relative to baseline
  - **Weighted Elo**: Adjusted for sample size
  - **Efficiency**: Elo gain relative to training samples

---

## Results

### Performance Table

| Model | Games | Wins | Losses | Win Rate (%) | Calculated Elo | Weighted Elo | Samples | Elo Realistic | Efficiency |
|-------|-------|------|--------|--------------|----------------|--------------|---------|---------------|------------|
| KW10  | 20    | 6    | 14     | 30           | 13929.37       | 13905.60     | 50,000  | 4643          | 565.17     |
| KW11  | 20    | 9    | 11     | 45           | 14049.78       | 13982.14     | 200,000 | 4656          | 556.31     |
| KW12  | 20    | 8    | 12     | 40           | 14014.56       | 13965.44     | 400,000 | 4652          | 560.04     |
| KW13  | 20    | 5    | 15     | 25           | 13858.93       | 13851.91     | 600,000 | 4635          | 568.59     |
| KW14  | 20    | 7    | 13     | 35           | 13964.59       | 13919.20     | 1,240,000 | 4647        | 560.77     |
| KW15  | 20    | 9    | 11     | 45           | 14046.62       | 13994.89     | 1,940,000 | 4656        | 559.54     |
| KW16  | 20    | 7    | 13     | 35           | 13929.37       | 13929.37     | 2,640,000 | 4643        | 570.03     |
| KW17  | 20    | 10   | 10     | 50           | 14085.00       | 14051.20     | 2,840,000 | 4660        | 563.19     |
| KW18  | 20    | 11   | 9      | 55           | 14120.22       | 14068.31     | 3,050,944 | 4663        | 559.56     |
| KW19  | 20    | 14   | 6      | 70           | **14232.19**   | **14144.77** | 3,505,824 | **4674**    | 552.53     |
| KW20  | 20    | 8    | 12     | 40           | 14014.56       | 13993.51     | 3,525,824 | 4652        | 565.75     |
| KW21  | 20    | 7    | 13     | 35           | 13964.59       | 13916.09     | 3,600,000 | 4647        | 560.13     |
| KW22  | 20    | 12   | 8      | 60           | 14170.19       | 14075.08     | 3,697,824 | 4668        | 550.90     |

---

## Analysis

### Training Progression
- **KW10–KW13**: Early instability, low win rates (25–40%), negative Elo differences  
- **KW14–KW17**: Gradual recovery, KW17 reached parity with baseline (Elo 14085)  
- **KW18–KW19**: Clear improvement, KW19 peaked with 70% win rate and Elo 14232  
- **KW20–KW21**: Regression, performance dropped back near 14000 Elo  
- **KW22**: Recovery, 60% win rate and Elo 14170, though still below KW19  

### Efficiency
- Efficiency values ranged ~550–570  
- KW19, despite being strongest, showed slightly lower efficiency (552.5), reflecting diminishing returns at higher sample counts  

---

## Discussion
- **KW19 is the strongest model** in this series, outperforming all others  
- **KW20–KW21 regressions** suggest instability, possibly due to data variance or hyperparameter sensitivity  
- **KW22 recovery** indicates that continued training can regain lost ground, though surpassing KW19 remains a challenge  

---

## Conclusion
- **KW19 remains the benchmark** for this training run  
- **KW22 shows promise**, but further tuning and larger datasets may be needed to exceed KW19  
- Future work should focus on stabilizing training beyond 3.5M samples, refining learning rate schedules, and expanding evaluation sets for more reliable Elo estimates  

---
