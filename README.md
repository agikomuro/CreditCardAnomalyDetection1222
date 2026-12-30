# CreditCardAnomalyDetection — 信用卡異常偵測（20261222 版）

以 Kaggle ULB Credit Card Fraud 資料集實測十種異常偵測／分類演算法，時間順序 80/20 切分，以 PR-AUC 為主要排行榜指標。

## 快速開始

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# torch CPU 版若需另裝：pip install torch --index-url https://download.pytorch.org/whl/cpu
curl -L -o creditcard.csv https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
```

`creditcard.csv`（144 MB）不納入 git，請自行下載（見 `.gitignore`）。

## 檔案索引

| 檔案 | 說明 |
|---|---|
| `20261222.md` | EDA 探索性資料分析報告 |
| `20261222B.md` | 執行紀錄（工具/指令/環境/產出） |
| `algorithms/01–10_*.md` | 十種演算法精簡說明與可執行程式碼 |
| `benchmark_results_20261222.md` | 實測排行榜（PR-AUC/ROC-AUC/F1/Precision/Recall/耗時） |
| `benchmark_results_20261222.csv` | 排行榜原始數據 |
| `CreditCardAnomalyDetection1222.pptx` | 教學簡報（12 頁） |
| `requirements.txt` | 套件與精確版本 |

## 結論摘要

Random Forest PR-AUC 0.8113 居首但耗時 513 秒；XGBoost（0.8067，38 秒）與 LightGBM（0.7925，F1 最高 0.7011）更適合上線。無監督組最佳為 LOF（0.4480）。詳見 benchmark 報告。
