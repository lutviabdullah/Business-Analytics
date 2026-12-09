<div align="center">

  <!-- Animated Typing Header -->
  <a href="https://github.com/lutviabdullah/Business-Analytics/blob/main/BusinessElecs.ipynb">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=D946EF&center=true&vCenter=true&width=720&lines=BusinessElecs+%E2%80%A2+Electronics+Sales+Analytics;Branch+Revenue+%26+Profitability+Analysis+(n+%3D+100);Python+%E2%80%A2+Pandas+%E2%80%A2+Matplotlib+%E2%80%A2+Google+Colab" alt="BusinessElecs Analytics" />
  </a>

  <p>
    End-to-end exploratory sales, revenue, and profitability analysis across 5 Indonesian regional branches using <b>Python</b>, <b>Pandas</b>, and <b>Matplotlib</b>.
  </p>

  <!-- Interactive Launch & Tech Stack Badges -->
  <p>
    <a href="https://colab.research.google.com/github/lutviabdullah/Business-Analytics/blob/main/BusinessElecs.ipynb" target="_blank">
      <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" />
    </a>
    <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
    <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
    <img src="https://img.shields.io/badge/Dataset-100_Transactions_%C3%97_6_Cols-EC4899?style=flat-square" alt="Dataset" />
  </p>

  <!-- Quick Navigation -->
  <p>
    <a href="#-analytics-pipeline">Pipeline</a> •
    <a href="#-key-business-findings">Key Findings</a> •
    <a href="#-regional-revenue-leaderboard">Branch Leaderboard</a> •
    <a href="#-dataset-schema">Dataset</a> •
    <a href="#-quick-start">Quick Start</a>
  </p>

</div>

---

## 🔄 Analytics Pipeline

```mermaid
flowchart LR
    A[("📄 penjualan.csv<br/>100 Records • 6 Columns")] --> B["⚙️ Feature Engineering<br/>Pendapatan = Harga × Jumlah"]
    B --> C["💰 Margin Modeling<br/>Biaya (20%) & Laba Bersih"]
    C --> D["🏢 Regional Aggregation<br/>GroupBy Cabang (5 Cities)"]
    D --> E["📊 Visual Reporting<br/>Branch Revenue Bar Chart"]
