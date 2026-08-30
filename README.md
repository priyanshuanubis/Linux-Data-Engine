# Linux Data Engine

![Linux Data Engine](https://img.shields.io/badge/Linux-Data%20Engine-blue.svg) ![Bash](https://img.shields.io/badge/Shell-Bash-green.svg)

A lightweight Linux-based data engine for automated processing, analysis, and reporting of server logs, financial statistics, and analytical data streams.

---

## 📁 Repository Structure

```text
Linux-Data-Engine/
├── scripts/
│   └── run_all.sh        # Core execution script for data and log processing
└── outputs/
    ├── avg_tip.txt       # Average tip metric summary
    ├── formatted.txt     # Formatted analytical output example
    ├── revenue.txt       # Total revenue summary
    ├── smokers.csv       # Processed dataset analytics
    ├── status_count.txt  # HTTP status code frequency breakdown
    ├── top_ips.txt       # High-frequency IP address counts
    └── top_urls.txt      # Top requested endpoint metrics
```

---

## 🚀 Quick Start

### Execution

To run the complete data processing workflow, execute the shell script:

```bash
# Make script executable
chmod +x scripts/run_all.sh

# Run data engine processing pipeline
./scripts/run_all.sh
```

---

## 📊 Summary of Outputs

| File | Description |
| :--- | :--- |
| **`avg_tip.txt`** | Contains summary calculations for average tips across dataset records. |
| **`revenue.txt`** | Tracks total revenue calculated during log processing. |
| **`smokers.csv`** | Processed tabular data for categorical analysis. |
| **`status_count.txt`** | HTTP status code distribution (e.g., status `200` counts). |
| **`top_ips.txt`** | Frequency list of most active client IP addresses. |
| **`top_urls.txt`** | Ranking of most frequently accessed server endpoints. |

---

## ✍️ Author

**Priyanshu**  
Email: [24f2008980@ds.study.iitm.ac.in](mailto:24f2008980@ds.study.iitm.ac.in)  
GitHub: [@priyanshuanubis](https://github.com/priyanshuanubis)
