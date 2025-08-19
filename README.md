<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>E-commerce Sales Dashboard — README</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root{
      --bg:#0f1220; --card:#171a2b; --muted:#9aa4b2; --text:#e7e9ee; --accent:#7c6cff;
      --ok:#22c55e; --warn:#f59e0b; --bad:#ef4444; --border:#262b44;
    }
    body{margin:0; font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:var(--text); background:linear-gradient(180deg,#0e1020,#0b0d1a);}
    a{color:var(--accent); text-decoration:none}
    a:hover{text-decoration:underline}
    .container{max-width:980px; margin:40px auto; padding:0 20px}
    .hero{background:linear-gradient(135deg,rgba(124,108,255,.12),rgba(124,108,255,.04));
      border:1px solid var(--border); padding:28px; border-radius:20px}
    .badges img{height:22px; margin-right:8px; vertical-align:middle}
    h1{font-size:34px; margin:0 0 8px}
    h2{margin-top:36px; font-size:24px}
    h3{margin-top:22px; font-size:18px; color:#cfd3dd}
    p{color:var(--muted); line-height:1.7}
    code, pre{background:#0b0d18; color:#e7e9ee; border:1px solid var(--border); border-radius:10px}
    code{padding:2px 6px}
    pre{padding:14px; overflow:auto}
    .grid{display:grid; gap:14px}
    .grid.cols-2{grid-template-columns:repeat(2,minmax(0,1fr))}
    .card{background:var(--card); border:1px solid var(--border); border-radius:18px; padding:16px}
    .kpi{display:grid; gap:10px}
    .kpi .row{display:flex; justify-content:space-between; padding:8px 12px; border-radius:12px; background:#0f1326}
    .ok{color:var(--ok)} .warn{color:var(--warn)} .bad{color:var(--bad)}
    table{width:100%; border-collapse:separate; border-spacing:0; overflow:hidden; border-radius:14px; border:1px solid var(--border)}
    th, td{padding:10px 12px; border-bottom:1px solid var(--border); text-align:left}
    th{background:#12152a; color:#cfd3dd}
    tr:last-child td{border-bottom:none}
    .gallery img{width:100%; border-radius:14px; border:1px solid var(--border)}
    .pill{display:inline-block; padding:6px 10px; border:1px solid var(--border); border-radius:999px; margin:4px 6px 0 0; background:#13162a; color:#cfd3dd; font-size:12px}
    footer{margin:40px 0 10px; color:#7f8896; font-size:13px}
  </style>
</head>
<body>
  <div class="container">
    <section class="hero">
      <h1>📊 E-commerce Sales Dashboard</h1>
      <p>Interactive analytics dashboard to track revenue, orders, customers, and product/category performance across time, channels, and regions. Built for fast exploration and clear, actionable insights.</p>
      <div class="badges" aria-label="badges">
        <img alt="License" src="https://img.shields.io/badge/License-MIT-informational" />
        <img alt="Status" src="https://img.shields.io/badge/Status-Active-success" />
        <img alt="Made with" src="https://img.shields.io/badge/Made%20with-Python%20%7C%20SQL%20%7C%20Power%20BI-7c6cff" />
      </div>
      <p><strong>Live demo:</strong> <a href="#" target="_blank" rel="noopener">Add link here</a> • <strong>Sample data:</strong> <a href="./data/sample_orders.csv">data/sample_orders.csv</a></p>
    </section>

    <h2>✨ Features</h2>
    <div class="grid cols-2">
      <div class="card">
        <h3>Core KPIs</h3>
        <div class="kpi">
          <div class="row"><span>Total Revenue</span><strong>$ <code>sum(sales)</code></strong></div>
          <div class="row"><span>Orders</span><strong><code>count(order_id)</code></strong></div>
          <div class="row"><span>Avg. Order Value</span><strong><code>revenue / orders</code></strong></div>
          <div class="row"><span>Gross Margin</span><strong><code>(revenue - cost) / revenue</code></strong></div>
          <div class="row"><span>Customer Retention</span><strong class="ok">↑</strong></div>
        </div>
      </div>
      <div class="card">
        <h3>Interactive Views</h3>
        <ul>
          <li>Time series: daily / weekly / monthly sales</li>
          <li>Category & product performance</li>
          <li>Region & channel breakdown</li>
          <li>RFM & cohort analysis (repeat behavior)</li>
          <li>Top N products, customers, and cities</li>
        </ul>
      </div>
    </div>

    <h2>🧱 Tech Stack</h2>
    <p>
      <span class="pill">Python (pandas, numpy)</span>
      <span class="pill">SQL (PostgreSQL/MySQL)</span>
      <span class="pill">Power BI / Tableau</span>
      <span class="pill">Plotly / Matplotlib</span>
      <span class="pill">dbt (optional)</span>
      <span class="pill">Docker (optional)</span>
    </p>

    <h2>📁 Project Structure</h2>
    <pre><code>.
├── data/
│   ├── sample_orders.csv
│   ├── sample_customers.csv
│   └── sample_products.csv
├── models/                # dbt or SQL transform scripts
│   ├── dim_customers.sql
│   ├── dim_products.sql
│   └── fct_orders.sql
├── notebooks/             # EDA & experiments
│   └── 01_eda.ipynb
├── reports/               # Exports (PDF/PNG) of dashboard
├── src/
│   ├── etl.py             # extract/clean/load
│   ├── metrics.py         # KPI calculations
│   └── viz.py             # chart builders
├── dashboard/             # .pbix (Power BI) or .twbx (Tableau) or web app
│   └── ecommerce_sales.pbix
├── tests/
│   └── data_quality.sql
├── LICENSE
├── README.html
└── requirements.txt
</code></pre>

    <h2>⚡ Quick Start</h2>
    <ol>
      <li>Clone the repo and install deps:
        <pre><code>git clone &lt;your-repo&gt; && cd &lt;your-repo&gt;
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt</code></pre>
      </li>
      <li>Place CSVs in <code>/data</code> or set DB creds via <code>.env</code>.</li>
      <li>Run ETL & metrics:
        <pre><code>python src/etl.py
python src/metrics.py</code></pre>
      </li>
      <li>Open the dashboard:
        <ul>
          <li><strong>Power BI:</strong> open <code>dashboard/ecommerce_sales.pbix</code> and click <em>Refresh</em>.</li>
          <li><strong>Tableau:</strong> open <code>.twbx</code> and update the data source.</li>
          <li><strong>Web app:</strong> run <code>python src/viz.py</code> (if provided).</li>
        </ul>
      </li>
    </ol>

    <h2>🧪 Sample SQL</h2>
    <pre><code>-- Monthly revenue & AOV
SELECT
  DATE_TRUNC('month', order_date) AS month,
  SUM(sales) AS revenue,
  COUNT(DISTINCT order_id) AS orders,
  ROUND(SUM(sales) / NULLIF(COUNT(DISTINCT order_id),0), 2) AS aov
FROM fct_orders
GROUP BY 1
ORDER BY 1;

-- Top 10 products by revenue
SELECT p.product_name, SUM(o.sales) AS revenue
FROM fct_orders o
JOIN dim_products p USING (product_id)
GROUP BY 1
ORDER BY revenue DESC
LIMIT 10;</code></pre>

    <h2>📚 Data Dictionary (excerpt)</h2>
    <table>
      <thead><tr><th>Field</th><th>Type</th><th>Description</th></tr></thead>
      <tbody>
        <tr><td>order_id</td><td>STRING</td><td>Unique order identifier</td></tr>
        <tr><td>order_date</td><td>DATE/TIMESTAMP</td><td>Order timestamp (UTC)</td></tr>
        <tr><td>customer_id</td><td>STRING</td><td>Unique customer identifier</td></tr>
        <tr><td>product_id</td><td>STRING</td><td>SKU/product code</td></tr>
        <tr><td>qty</td><td>INT</td><td>Units sold</td></tr>
        <tr><td>price</td><td>DECIMAL</td><td>Unit selling price</td></tr>
        <tr><td>cost</td><td>DECIMAL</td><td>Unit cost of goods</td></tr>
        <tr><td>sales</td><td>DECIMAL</td><td><code>qty * price</code></td></tr>
        <tr><td>margin</td><td>DECIMAL</td><td><code>sales - (qty * cost)</code></td></tr>
        <tr><td>channel</td><td>STRING</td><td>Sales channel (Web, App, Marketplace)</td></tr>
        <tr><td>region</td><td>STRING</td><td>Geo region/state/city</td></tr>
      </tbody>
    </table>

    <h2>📈 Screenshots</h2>
    <div class="grid">
      <div class="gallery"><img alt="Overview" src="./reports/dashboard-overview.png" /></div>
      <div class="gallery"><img alt="Category Performance" src="./reports/category-performance.png" /></div>
      <div class="gallery"><img alt="Cohort Analysis" src="./reports/cohort-analysis.png" /></div>
    </div>
    <p><em>Tip:</em> Export images from your BI tool and place them in <code>/reports</code>.</p>

    <h2>✅ Data Quality Checks</h2>
    <ul>
      <li>Not null: <code>order_id</code>, <code>order_date</code>, <code>customer_id</code>, <code>product_id</code></li>
      <li>Valid ranges: <code>qty &gt;= 1</code>, <code>price &gt;= 0</code>, <code>cost &gt;= 0</code></li>
      <li>Referential integrity: orders ↔ customers/products</li>
      <li>Duplicate handling: dedupe orders by <code>(order_id, product_id)</code></li>
    </ul>

    <h2>🧭 How to Use the Dashboard</h2>
    <ol>
      <li>Select a date range (default: last 12 months).</li>
      <li>Filter by channel, region, category.</li>
      <li>Drill down from total revenue → category → product → order.</li>
      <li>Watch AOV, conversion, and margin trends for anomalies.</li>
      <li>Export selected views to CSV/PDF for sharing.</li>
    </ol>

    <h2>🔧 Configuration</h2>
    <ul>
      <li>Set environment variables in <code>.env</code>:
        <pre><code>DB_URL=postgresql://user:pass@host:5432/db
DATA_PATH=./data</code></pre>
      </li>
      <li>Edit thresholds in <code>src/metrics.py</code> (e.g., “Low Stock &lt; 20 units”).</li>
    </ul>

    <h2>🤝 Contributing</h2>
    <ol>
      <li>Fork the repo &amp; create a branch: <code>feat/your-feature</code></li>
      <li>Add tests for data quality/metrics if applicable.</li>
      <li>Open a PR with screenshots and a short demo GIF.</li>
    </ol>

    <h2>📄 License</h2>
    <p>Released under the <a href="./LICENSE">MIT License</a>.</p>

    <h2>📫 Contact</h2>
    <p>Maintainer: <a href="mailto:youremail@example.com">youremail@example.com</a> • LinkedIn/GitHub: <a href="#">Add links</a></p>

    <footer>
      <p>Pro tip: If you’re using GitHub, you can keep this file as <code>README.md</code> and embed the HTML above directly — GitHub renders most HTML tags inside Markdown.</p>
    </footer>
  </div>
</body>
</html>
