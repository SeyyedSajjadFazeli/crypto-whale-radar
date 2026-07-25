<div align="center">

  <!-- Cover Image -->
  <img src="https://raw.githubusercontent.com/SeyyedSajjadFazeli/crypto-whale-radar/main/0.png" alt="Whale Radar Terminal Pro Cover" width="100%" style="border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.6);">

  <br><br>

  <h1>🐋 Whale Radar Terminal Pro</h1>
  <p><b>Advanced Real-Time On-Chain Liquidity & Order Flow Terminal</b></p>

  <!-- Badges -->
  <p>
    <a href="https://github.com/SeyyedSajjadFazeli/crypto-whale-radar"><img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
    <a href="https://streamlit.io"><img src="https://img.shields.io/badge/Streamlit-1.30+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"></a>
    <a href="https://plotly.com"><img src="https://img.shields.io/badge/Plotly-Express-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly"></a>
    <a href="https://github.com/SeyyedSajjadFazeli/crypto-whale-radar"><img src="https://img.shields.io/badge/Bilingual-EN%2FFA-10B981?style=for-the-badge" alt="Bilingual"></a>
    <a href="https://github.com/SeyyedSajjadFazeli/crypto-whale-radar/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  </p>

  <p>
    <a href="#english-documentation"><b>English Documentation</b></a> •
    <a href="#مستندات-فارسی"><b>مستندات فارسی</b></a>
  </p>

</div>

<hr>

<!-- ENGLISH SECTION -->
<div id="english-documentation">
  <h2>🌐 English Documentation</h2>

  <h3>📌 Overview</h3>
  <p>
    <b>Whale Radar Terminal Pro</b> is a high-performance, real-time analytics terminal designed for crypto traders and data analysts. It monitors large-scale institutional transactions ("whale trades"), analyzes market order flows, models liquidation clusters, and simulates order execution slippage on high-volume trades.
  </p>
  <p>
    Built with <b>Python</b>, <b>Streamlit</b>, and <b>Plotly</b>, the application provides a sleek, dark-themed dashboard with dynamic, real-time language switching between English and Persian.
  </p>

  <h3>✨ Key Features</h3>
  <ul>
    <li><b>🌐 Dynamic Bilingual Engine:</b> Toggle between English and Persian instantly without losing application state.</li>
    <li><b>🚨 Live Whale Tracking Radar:</b> Filters and displays real-time transactions based on custom USD thresholds with audio-visual alerts for mega trades ($3M+).</li>
    <li><b>📈 Interactive Technical Charts:</b> Multi-pane candlestick charts powered by Plotly, featuring MA20, Bollinger Bands, RSI, and MACD indicators.</li>
    <li><b>🎯 Liquidation & Depth Simulator:</b> Simulates order book liquidation clusters and calculates market slippage for large orders.</li>
    <li><b>🤖 AI-Driven Sentiment Signals:</b> Generates buy/sell/neutral market condition alerts by combining RSI levels with net whale liquidity flows.</li>
    <li><b>📲 One-Click Telegram Alert:</b> Share live market conditions and technical summaries directly to Telegram.</li>
    <li><b>📜 Data Export:</b> Export processed candlestick and technical data to CSV files.</li>
  </ul>

  <h3>🛠️ Tech Stack & Dependencies</h3>
  <ul>
    <li><b>Core Language:</b> Python 3.10+</li>
    <li><b>Frontend Framework:</b> Streamlit</li>
    <li><b>Interactive Visualization:</b> Plotly</li>
    <li><b>Data Processing:</b> Pandas, NumPy</li>
    <li><b>Live Refresh Engine:</b> Streamlit Autorefresh</li>
    <li><b>APIs:</b> Public Crypto Data APIs (CoinCap, Alternative.me)</li>
  </ul>

  <h3>🚀 Installation & Setup</h3>
  <ol>
    <li>
      <b>Clone the repository:</b>
      <pre><code>git clone https://github.com/SeyyedSajjadFazeli/crypto-whale-radar.git
cd crypto-whale-radar</code></pre>
    </li>
    <li>
      <b>Create and activate a virtual environment (Recommended):</b>
      <pre><code># Windows
python -m venv venv
venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate</code></pre>
    </li>
    <li>
      <b>Install dependencies:</b>
      <pre><code>pip install -r requirements.txt</code></pre>
    </li>
    <li>
      <b>Run the Streamlit application:</b>
      <pre><code>streamlit run app.py</code></pre>
    </li>
  </ol>

  <h3>📖 User Guide</h3>
  <ul>
    <li><b>Select Currency Pair & Filters:</b> Use the sidebar to switch between <code>BTC/USDT</code>, <code>ETH/USDT</code>, or <code>SOL/USDT</code>, and set the minimum whale trade threshold ($100K - $5M).</li>
    <li><b>Toggle Indicators:</b> Check or uncheck technical overlays (Moving Averages, Bollinger Bands, RSI, MACD).</li>
    <li><b>Simulate Slippage:</b> Navigate to the <b>Slippage & Order Book</b> tab, enter your target order amount, and select market liquidity depth to view execution impact.</li>
    <li><b>Switch Language:</b> Toggle between <code>فارسی</code> and <code>English</code> using the top sidebar radio button.</li>
  </ul>
</div>

<br><hr><br>

<!-- PERSIAN SECTION -->
<div id="مستندات-فارسی" dir="rtl" align="right">
  <h2>🇮🇷 مستندات فارسی</h2>

  <h3>📌 درباره پروژه</h3>
  <p>
    <b>ترمینال رادار نهنگ‌های کریپتو (Whale Radar Terminal Pro)</b> یک ابزار تحلیلی و پیشرفته برای رصد زنده معاملات سنگین (نهنگ‌ها)، تحلیل جریان نقدینگی، شبیه‌سازی سطوح لیکوئیدیشن و محاسبه اسلیپیج (لغزش قیمت) در بازار رمزارزها است.
  </p>
  <p>
    این برنامه با استفاده از زبان <b>پایتون</b>، فریم‌ورک <b>استریملایت</b> و کتابخانه <b>پلاتلی</b> توسعه یافته و دارای رابط کاربری دوزبانه (فارسی و انگلیسی) با قابلیت سوییچ آنی است.
  </p>

  <h3>✨ ویژگی‌های کلیدی</h3>
  <ul>
    <li><b>🌐 سیستم دوزبانه پویا:</b> امکان تغییر آنی زبان برنامه بین فارسی و انگلیسی بدون بازنشانی وضعیت.</li>
    <li><b>🚨 رادار زنده معاملات نهنگ‌ها:</b> فیلتر و رصد هوشمند معاملات سنگین بر اساس آستانه دلاری همراه با هشدار صوتی برای تراکنش‌های بالای ۳ میلیون دلار.</li>
    <li><b>📈 نمودارهای تعاملی و چندگانه:</b> رسم چارت‌های کندل‌استیک با اندیکاتورهای MA20، باندهای بولینگر، RSI و MACD.</li>
    <li><b>🎯 شبیه‌ساز لیکوئیدیشن و اسلیپیج:</b> محاسبه اثر نقدینگی بازار و میزان جابجایی قیمت برای سفارشات سنگین.</li>
    <li><b>🤖 سیگنال‌دهی هوشمند (AI):</b> تحلیل همزمان شاخص RSI و جریان خالص نقدینگی نهنگ‌ها جهت تشخیص اشباع خرید یا فروش.</li>
    <li><b>📲 اشتراک‌گذاری در تلگرام:</b> ارسال سریع گزارش لحظه‌ای بازار به تلگرام با یک کلیک.</li>
    <li><b>📜 دانلود داده‌ها:</b> امکان خروجی گرفتن از داده‌های آن‌چین و چارت به فرمت CSV.</li>
  </ul>

  <h3>🛠️ تکنولوژی‌های استفاده‌شده</h3>
  <ul>
    <li><b>زبان اصلی:</b> پایتون (Python 3.10+)</li>
    <li><b>فریم‌ورک رابط کاربری:</b> Streamlit</li>
    <li><b>کتابخانه نمودار:</b> Plotly</li>
    <li><b>پردازش داده:</b> Pandas, NumPy</li>
    <li><b>به‌روزرسانی زنده:</b> Streamlit Autorefresh</li>
  </ul>

  <h3>🚀 راهنمای نصب و اجرا</h3>
  <ol>
    <li>
      <b>کلون کردن ریپازیتوری:</b>
      <pre dir="ltr"><code>git clone https://github.com/SeyyedSajjadFazeli/crypto-whale-radar.git
cd crypto-whale-radar</code></pre>
    </li>
    <li>
      <b>ساخت و فعال‌سازی محیط مجازی (پیشنهادی):</b>
      <pre dir="ltr"><code># در ویندوز
python -m venv venv
venv\Scripts\activate

# در لینوکس / مک
python3 -m venv venv
source venv/bin/activate</code></pre>
    </li>
    <li>
      <b>نصب کتابخانه‌های مورد نیاز:</b>
      <pre dir="ltr"><code>pip install -r requirements.txt</code></pre>
    </li>
    <li>
      <b>اجرای برنامه:</b>
      <pre dir="ltr"><code>streamlit run app.py</code></pre>
    </li>
  </ol>

  <h3>📖 راهنمای استفاده</h3>
  <ul>
    <li><b>تنظیم جفت‌ارز و فیلتر:</b> از منوی سمت چپ جفت‌ارز مورد نظر (<code>BTC/USDT</code> و...) و حداقل حجم معامله نهنگ‌ها را مشخص کنید.</li>
    <li><b>مدیریت اندیکاتورها:</b> نمایش اندیکاتورهای فنی روی چارت را بر اساس نیاز خود فعال یا غیرفعال کنید.</li>
    <li><b>محاسبه اسلیپیج:</b> به تب «شبیه‌ساز اسلیپیج» بروید، حجم معامله خود را وارد کنید تا میزان جابجایی قیمت بازار شبیه‌سازی شود.</li>
    <li><b>تغییر زبان:</b> با استفاده از دکمه رادیویی بالای سایدبار، زبان برنامه را بین فارسی و انگلیسی تغییر دهید.</li>
  </ul>
</div>

<br><hr><br>

<!-- FOOTER -->
<div align="center">
  <h3>👨‍💻 Developed By</h3>
  <p><b>Seyyed Sajjad Fazeli</b><br><i>Senior Full-Stack Developer & Data Analyst</i></p>
  <p>
    <a href="https://github.com/SeyyedSajjadFazeli"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  </p>
  <p><small>© 2026 Whale Radar Terminal Pro. Released under the MIT License.</small></p>
</div>
