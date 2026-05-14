"""
QUICK START GUIDE
=================

Get up and running with the Vintage Analysis Dashboard in 5 minutes!
"""

# ============================================================================
# QUICK START: STREAMLIT DASHBOARD
# ============================================================================

"""
STEP 1: Install Dependencies
=============================

Open terminal and run:

    cd /Users/siddarthjain/credit_risk_lib
    pip install -r requirements.txt

This installs all required packages:
- pandas (data processing)
- numpy (numerical computing)
- streamlit (dashboard framework)
- plotly (interactive charts)
- matplotlib, seaborn (visualization)
- and more...

Expected output: Successfully installed... ✓
"""

"""
STEP 2: Run the Dashboard
==========================

Terminal command:

    streamlit run dashboard/app.py

What happens:
  - Streamlit server starts on port 8501
  - Browser window opens automatically
  - Dashboard loads with sample data (2000 loans, 12 vintages)
  - Takes 2-5 seconds to load first time
  - Subsequent interactions are instant (due to caching)

You should see:
  ✓ Page title: "📊 Vintage Analysis Dashboard"
  ✓ Four tabs visible: Multi-Curve, Date Comparison, Vintage Age, Portfolio
  ✓ Sidebar with controls
  ✓ Main chart area (empty until you interact)
"""

"""
STEP 3: Multi-Curve Analysis (Default Tab)
============================================

What you see:
  - Checkbox selection for DPD metrics
    ☑ DPD 30+
    ☑ DPD 60+
    ☑ DPD 90+
  - (Optional) Filter by vintage cohorts
  - Large chart area

Try this:
  1. All three boxes are already checked
  2. Chart automatically displays with 3 lines
  3. Each line = one DPD metric
  4. Hover over any point to see exact value
  5. Use legend to toggle lines on/off

Interpretation:
  - Higher percentage = worse portfolio quality
  - If lines diverge = portfolio aging
  - If lines converge = portfolio stabilizing
"""

"""
STEP 4: Date Comparison Tab
=============================

Click the "📅 Date Comparison" tab

What you see:
  - Date picker showing last 3 dates
  - Metric selector (dropdown) for single metric
  - Chart area

Try this:
  1. Leave dates as-is (last 3 dates)
  2. Select DPD 60+ metric
  3. Chart shows 3 curves (one per date)
  4. Each date in different color
  5. Compare how curves evolved

Interpretation:
  - Curves moving down = improving portfolio
  - Curves moving up = deteriorating portfolio
  - Stable curves = consistent portfolio quality
"""

"""
STEP 5: Vintage Age Progression Tab
====================================

Click the "📆 Vintage Age" tab

What you see:
  - Vintage cohort selector (dropdown)
  - Metric selector (dropdown)
  - Area chart

Try this:
  1. Select any vintage (e.g., -6)
  2. Select DPD 30+ metric
  3. Chart shows how this vintage evolved
  4. X-axis = age in months (0 to 12)
  5. Y-axis = delinquency rate
  6. Shows natural progression pattern

Interpretation:
  - Typically: delinquency increases with age
  - Expected pattern: curved line going up
  - Abnormal pattern: sudden spike = problem
"""

"""
STEP 6: Portfolio Overview Tab
================================

Click the "🎯 Portfolio" tab

What you see:
  - 4 metric cards at top
  - Table of metrics by vintage

Metric Cards:
  1. Total Loans Issued: e.g., 25,000
  2. Portfolio Default Rate: e.g., 8.5% (Delta shows change)
  3. Total Delinquent Loans: e.g., 3,500 (8.5%)
  4. Vintage Cohorts: e.g., 12

Metrics Table Shows:
  Vintage | Total Loans | Current | DPD 30+ | DPD 60+ | DPD 90+ | Delinquency Rate
  -18     | 2,100       | 1,855   | 189     | 45      | 11      | 12.3%
  -17     | 2,050       | 1,804   | 185     | 43      | 18      | 12.7%
  ...     | ...         | ...     | ...     | ...     | ...     | ...

Use Case:
  - Check overall portfolio health
  - Find problematic vintages
  - Compare vintage performance
"""

# ============================================================================
# QUICK START: LIBRARY USAGE
# ============================================================================

"""
USING THE LIBRARY DIRECTLY IN PYTHON
=====================================

Import and Create Analysis:
"""

# Code example 1: Basic usage
from credit_risk import VintageAnalysis
from credit_risk.utils import generate_sample_loans

# Generate sample data
loans = generate_sample_loans(num_loans=2000, num_vintages=12)
print(f"Created {len(loans)} sample loans")

# Create analysis
analysis = VintageAnalysis(loans)
print("Analysis initialized")


# Code example 2: Get DPD curves
dpd_curves = analysis.get_dpd_curves_by_vintage()
print("\nDPD Curves:")
print(dpd_curves)
# Output shows DataFrame with columns:
#   vintage_month, dpd_30_plus, dpd_60_plus, dpd_90_plus


# Code example 3: Get portfolio summary
summary = analysis.summary_report()
print("\nPortfolio Summary:")
print(f"  Total Loans: {summary['total_loans_issued']:,}")
print(f"  Default Rate: {summary['portfolio_default_rate']*100:.2f}%")
print(f"  Delinquency Rate: {summary['portfolio_delinquency_rate']*100:.2f}%")
print(f"  Vintages: {summary['total_vintages']}")


# Code example 4: Get vintage curve at specific date
from datetime import datetime
date = datetime.now()
curve = analysis.get_vintage_curve_by_date(date)
print(f"\nVintage curve as of {date.date()}:")
print(curve)


# Code example 5: Track single vintage evolution
vintage_evolution = analysis.get_vintage_age_curve(-6)
print("\nVintage -6 evolution (6 months old):")
print(vintage_evolution)
# Shows how this vintage's delinquency changed as it aged


# Code example 6: Get metrics by vintage
metrics = analysis.calculate_vintage_metrics()
for m in metrics[:3]:  # Show first 3 vintages
    print(f"\nVintage {m.vintage_month}M:")
    print(f"  Total Loans: {m.total_loans}")
    print(f"  Delinquency Rate: {m.delinquency_rate*100:.2f}%")
    print(f"  Charge-off Rate: {m.charge_off_rate*100:.2f}%")

"""
Expected Output:
================

Vintage -18M:
  Total Loans: 2100
  Delinquency Rate: 12.3%
  Charge-off Rate: 2.1%

Vintage -17M:
  Total Loans: 2050
  Delinquency Rate: 12.7%
  Charge-off Rate: 2.3%

Vintage -16M:
  Total Loans: 2080
  Delinquency Rate: 13.1%
  Charge-off Rate: 2.5%
"""

# ============================================================================
# QUICK START: CUSTOMIZATION
# ============================================================================

"""
GENERATE DIFFERENT SAMPLE DATA
===============================

Want to test with different data? Modify parameters:

Example 1: Small dataset
    loans = generate_sample_loans(num_loans=500, num_vintages=6)

Example 2: Large dataset (slower but more realistic)
    loans = generate_sample_loans(num_loans=10000, num_vintages=24)

Example 3: Load your own data
    1. Create list of LoanData objects from your CSV/database
    2. Pass to VintageAnalysis: analysis = VintageAnalysis(your_loans)
    3. Everything else works the same!

Example of creating LoanData from dict:
    
    from credit_risk import LoanData, DelinquencyStatus
    from datetime import datetime
    
    loan = LoanData(
        loan_id='MY_LOAN_001',
        origination_date=datetime(2023, 1, 15),
        observation_date=datetime(2024, 4, 21),
        principal_amount=25000,
        current_balance=22000,
        delinquency_status=DelinquencyStatus.CURRENT,
        delinquency_days=0,
        payment_amount=450,
        interest_rate=8.5,
        loan_term_months=60,
        customer_score=720,
        loan_purpose='Personal',
        region='North'
    )
"""

"""
CUSTOMIZE DASHBOARD APPEARANCE
===============================

Edit .streamlit/config.toml to change:
  - Colors (primaryColor, backgroundColor, etc.)
  - Font (font setting)
  - Server behavior (port, headless, etc.)

Example - Dark theme:

    [theme]
    primaryColor = "#1f77b4"
    backgroundColor = "#111111"        # Dark background
    secondaryBackgroundColor = "#222222" # Dark widgets
    textColor = "#FFFFFF"               # White text
    font = "monospace"

Then restart dashboard to see changes.
"""

# ============================================================================
# COMMON ISSUES & SOLUTIONS
# ============================================================================

"""
ISSUE 1: Module not found error
================================

Error: ModuleNotFoundError: No module named 'streamlit'

Solution:
  1. Ensure you're in correct directory
  2. Run: pip install -r requirements.txt
  3. Verify installation: python -c "import streamlit; print(streamlit.__version__)"

ISSUE 2: Dashboard won't start
================================

Error: Address already in use

Solution:
  1. Another process using port 8501
  2. Kill existing process: pkill -f streamlit
  3. Or use different port: streamlit run dashboard/app.py --server.port 8502

ISSUE 3: No data displayed
================================

Error: Empty charts or "No data available"

Solution:
  1. Clear cache: Delete .streamlit/cache files
  2. Reload dashboard: Press R in terminal
  3. Check generate_sample_loans is working

ISSUE 4: Slow charts
================================

Error: Charts take long time to render

Solution:
  1. Filter to fewer vintages
  2. Filter to fewer dates
  3. Use smaller dataset for testing
  4. Upgrade hardware for large datasets
"""

# ============================================================================
# NEXT STEPS
# ============================================================================

"""
WHAT TO DO NEXT
================

1. EXPLORE THE DASHBOARD
   - Try all 4 tabs
   - Interact with filters
   - Hover over charts for details
   - Click legend to toggle series

2. READ DOCUMENTATION
   - README.md: Comprehensive project overview
   - CODE_WORKFLOWS.md: Detailed code explanations (this file)
   - Module docstrings: In-code documentation

3. CUSTOMIZE FOR YOUR DATA
   - Load your own loan data
   - Run analysis on real portfolio
   - Generate custom reports

4. EXTEND THE DASHBOARD
   - Add new metrics
   - Create new tabs
   - Add export functionality
   - Connect to database

5. INTEGRATE WITH PRODUCTION
   - Deploy dashboard to server
   - Set up automated data updates
   - Connect to data warehouse
   - Add user authentication

6. BUILD ADVANCED FEATURES
   - Scenario analysis
   - Forecast curves
   - Machine learning predictions
   - Risk stratification models
"""

# ============================================================================
# FILE LOCATIONS REFERENCE
# ============================================================================

"""
KEY FILE LOCATIONS
===================

Core Library:
  /Users/siddarthjain/credit_risk_lib/credit_risk/
    - vintage.py        Main analysis engine
    - data_models.py    Data classes
    - roll_rate.py      Roll rate analysis
    - visualizer.py     Visualization utilities
    - utils.py          Helper functions

Dashboard:
  /Users/siddarthjain/credit_risk_lib/dashboard/
    - app.py            Main Streamlit app
    - utils.py          Dashboard utilities

Configuration:
  /Users/siddarthjain/credit_risk_lib/
    - requirements.txt  Python dependencies
    - README.md         Project documentation
    - CODE_WORKFLOWS.md Code explanations
    - .streamlit/config.toml  Streamlit settings
"""

# ============================================================================
# PERFORMANCE TIPS
# ============================================================================

"""
MAKE DASHBOARD FASTER
=====================

1. Use @st.cache_resource for expensive operations
   - Data loading (done)
   - Analysis calculation (done)
   
2. Filter data before processing
   - Select specific vintages
   - Select specific date ranges
   - Reduces data size

3. Pre-compute metrics
   - Save metrics to database
   - Load pre-computed results
   - Faster than real-time calculation

4. Optimize for large datasets
   - Use aggregation/sampling
   - Pre-aggregate by month
   - Use time-series databases

5. Monitor performance
   - Use Streamlit profiler
   - Check network requests
   - Profile Python code
"""

# ============================================================================
# SUCCESS CHECKLIST
# ============================================================================

"""
VERIFY EVERYTHING WORKS
========================

☐ Dependencies installed (pip install -r requirements.txt)
☐ Dashboard starts (streamlit run dashboard/app.py)
☐ Sample data loads (takes 2-5 seconds)
☐ Multi-Curve tab displays chart
☐ Date Comparison tab works
☐ Vintage Age tab shows progression
☐ Portfolio Overview tab displays metrics
☐ Can interact with charts (hover, zoom, pan)
☐ Can switch tabs
☐ Can apply filters
☐ Metrics display correctly

If all ☑ Congratulations! 🎉 System is working perfectly!
"""
