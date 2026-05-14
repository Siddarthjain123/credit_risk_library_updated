"""
CODE WORKFLOWS & DETAILED EXPLANATIONS
======================================

This document provides in-depth explanations of all code components,
how they work together, and the workflows they execute.
"""

# ============================================================================
# PART 1: DATA MODELS (credit_risk/data_models.py)
# ============================================================================

"""
DelinquencyStatus Enum
======================

Purpose:
  Defines all possible delinquency statuses a loan can have.
  Using an Enum ensures type safety and consistency across codebase.

Structure:
  - CURRENT: Loan is performing, no missed payments
  - DPD_30: 30-59 days past due
  - DPD_60: 60-89 days past due
  - DPD_90: 90+ days past due (serious delinquency)
  - CHARGED_OFF: Written off as uncollectible
  - PAID_OFF: Fully repaid
  - DEFAULT: In default status

Why Enum?
  - Type-safe: Can't accidentally use wrong status value
  - Consistent: All statuses use same format
  - Easy to iterate: Can loop through all statuses
  - Self-documenting: Code clarity

Example Usage:
  status = DelinquencyStatus.DPD_30
  if status == DelinquencyStatus.DPD_30:
      print(f"Status is: {status.value}")  # Output: "30+ DPD"
"""


"""
LoanData Dataclass
==================

Purpose:
  Represents a single loan with all its attributes.
  Dataclass automatically generates __init__, __repr__, etc.

Key Attributes:
  loan_id: Unique identifier (e.g., "LOAN_000001")
  origination_date: When loan was issued (datetime)
  observation_date: Current snapshot date (datetime)
  principal_amount: Original loan amount (float)
  current_balance: Outstanding balance (float)
  delinquency_status: Current status (DelinquencyStatus enum)
  delinquency_days: Days past due (int)
  vintage_month: Calculated as (observation_date - origination_date) / 30

Why Dataclass?
  - Automatic __init__ generation
  - Clean, readable syntax
  - Type hints for IDE autocomplete
  - Easy serialization

Workflow - Loan Creation:
  1. Receive loan data (dict, JSON, database row)
  2. Create LoanData object
  3. __post_init__ automatically calculates vintage_month
  4. Loan ready for analysis

Example:
  loan = LoanData(
      loan_id='LOAN_001',
      origination_date=datetime(2023, 1, 1),
      observation_date=datetime(2024, 1, 1),
      principal_amount=25000,
      current_balance=20000,
      delinquency_status=DelinquencyStatus.CURRENT,
      delinquency_days=0
  )
  # vintage_month automatically set to 12
"""


"""
VintageMetrics Dataclass
========================

Purpose:
  Aggregated statistics for an entire vintage cohort.
  Contains counts, rates, and averages across all loans in vintage.

Key Attributes:
  vintage_month: Cohort identifier (-18, -17, ..., -1, 0)
  total_loans: Count of loans in this vintage
  current_loans: Count in Current status
  delinquent_30_loans: Count in DPD 30+
  delinquent_60_loans: Count in DPD 60+
  delinquent_90_loans: Count in DPD 90+
  charged_off_loans: Count charged off
  paid_off_loans: Count paid off
  delinquency_rate: (delinquent / total) * 100
  charge_off_rate: (charged_off / total) * 100
  payoff_rate: (paid_off / total) * 100

Calculation Workflow:
  1. Get all loans for this vintage
  2. For each status, count loans in that status
  3. Calculate rates: count / total_loans
  4. Store in VintageMetrics object
  5. Create list of VintageMetrics (one per vintage)

Why Separate Class?
  - Encapsulates vintage-level metrics
  - Type-safe container for aggregated data
  - Easy to convert to DataFrame for analysis
"""


# ============================================================================
# PART 2: VINTAGE ANALYSIS ENGINE (credit_risk/vintage.py)
# ============================================================================

"""
VintageAnalysis Class - Core Engine
====================================

Purpose:
  Main class for analyzing loan performance by vintage cohorts.
  Groups loans by origination date and tracks their evolution.

Constructor Workflow:
  __init__(loans: List[LoanData]):
    1. Accept list of LoanData objects
    2. Call _prepare_dataframe()
    3. Store resulting DataFrame for all methods

    Why DataFrame?
      - Efficient grouping/filtering operations
      - Vectorized calculations (fast)
      - Easy integration with pandas/numpy
      - Ready for statistical analysis


METHOD 1: _prepare_dataframe()
==============================

Purpose:
  Convert LoanData objects to pandas DataFrame for analysis

Workflow:
  1. Create empty list 'data'
  2. For each loan in loans list:
     a. Extract loan attributes into dictionary
     b. Append dictionary to 'data' list
  3. Convert list of dictionaries to DataFrame
     - Each row = one loan
     - Each column = one attribute
  4. Return DataFrame

Why Dictionary → DataFrame?
  - Intermediate list allows bulk conversion
  - Pandas can convert list of dicts efficiently
  - All type conversions happen automatically

Example Output:
  DataFrame columns:
  - loan_id (str)
  - origination_date (datetime64)
  - observation_date (datetime64)
  - delinquency_status (str)
  - vintage_month (int)
  - ... (all other LoanData attributes)

  DataFrame rows: 2000 (number of loans)


METHOD 2: calculate_vintage_metrics()
======================================

Purpose:
  Calculate aggregated metrics for each vintage cohort

Workflow:
  1. Get list of unique vintage months: df['vintage_month'].unique()
  2. Create empty metrics_list = []
  3. For each vintage_month in sorted order:
     a. Filter DataFrame: vintage_df = df[df['vintage_month'] == vintage]
     b. Get total count: total = len(vintage_df)
     c. Count by status:
        - current = count where status == 'Current'
        - dpd_30 = count where status == '30+ DPD'
        - dpd_60, dpd_90, charged_off, etc.
     d. Calculate rates:
        - delinquency_rate = (dpd_30 + dpd_60 + dpd_90) / total
        - charge_off_rate = charged_off / total
        - Similar for other rates
     e. Create VintageMetrics object with all values
     f. Append to metrics_list
  4. Return metrics_list

Calculation Detail - Delinquency Rate:
  delinquent_count = dpd_30_count + dpd_60_count + dpd_90_count
  delinquency_rate = delinquent_count / total_count
  
  Example:
  - Total loans in vintage: 1000
  - DPD 30+: 80 loans
  - DPD 60+: 40 loans
  - DPD 90+: 15 loans
  - Delinquent total: 80 + 40 + 15 = 135
  - Delinquency rate: 135 / 1000 = 0.135 = 13.5%

Time Complexity: O(n) where n = number of loans
Space Complexity: O(v) where v = number of unique vintages


METHOD 3: get_dpd_curves_by_vintage()
======================================

Purpose:
  Get DPD curves showing cumulative delinquency rates by vintage

Key Concept - Cumulative Delinquency:
  The chart doesn't show individual DPD levels, but cumulative:
  - DPD 30+ includes: DPD 30, DPD 60, and DPD 90 combined
  - DPD 60+ includes: DPD 60 and DPD 90 combined
  - DPD 90+ includes: DPD 90 only

  Why Cumulative?
    - Shows total delinquent loans at each threshold
    - Makes trends easier to see
    - Used by industry standard reports

Workflow:
  1. Call get_status_distribution() to get percentage breakdown
  2. Optional: Filter to selected_vintages if provided
  3. Create new columns for cumulative rates:
     a. dpd_30_plus = dpd_30_pct + dpd_60_pct + dpd_90_pct
     b. dpd_60_plus = dpd_60_pct + dpd_90_pct
     c. dpd_90_plus = dpd_90_pct (same as above)
  4. Return DataFrame with only these cumulative columns

Example Calculation:
  For a vintage with:
  - Current: 85% (healthy)
  - DPD 30: 10%
  - DPD 60: 3%
  - DPD 90: 1%
  - Charged Off: 1%
  
  Results:
  - dpd_30_plus = 10 + 3 + 1 = 14%
  - dpd_60_plus = 3 + 1 = 4%
  - dpd_90_plus = 1%

Return DataFrame:
  vintage_month | dpd_30_plus | dpd_60_plus | dpd_90_plus
  -12          | 8.5         | 2.1         | 0.5
  -11          | 9.2         | 2.5         | 0.6
  -10          | 10.1        | 3.2         | 0.8
  ...


METHOD 4: get_vintage_curve_by_date()
======================================

Purpose:
  Get performance of ALL vintages at a SPECIFIC observation date

Use Case:
  You want to see: "How did all vintages look on January 31, 2024?"

Workflow:
  1. If no observation_date provided, use latest date in dataset
  2. Filter data to this specific date: 
     date_df = df[df['observation_date'] == observation_date]
  3. For each vintage in date_df:
     a. Get all loans for this vintage on this date
     b. Count by DPD status
     c. Calculate percentages
     d. Create row in result DataFrame
  4. Return DataFrame with one row per vintage

Returns DataFrame with columns:
  vintage_month | dpd_30_plus | dpd_60_plus | dpd_90_plus | observation_date

Example:
  For observation_date = 2024-01-31:
  vintage_month | dpd_30_plus | dpd_60_plus | dpd_90_plus | observation_date
  -18          | 22.3        | 12.1        | 5.2         | 2024-01-31
  -17          | 20.1        | 11.3        | 4.8         | 2024-01-31
  -16          | 18.5        | 10.2        | 4.1         | 2024-01-31
  ...


METHOD 5: get_vintage_curves_multiple_dates()
==============================================

Purpose:
  Combine multiple single-date curves into one DataFrame

Workflow:
  1. If no observation_dates provided, use all unique dates
  2. For each observation_date:
     a. Call get_vintage_curve_by_date(observation_date)
     b. Get curve DataFrame for this date
     c. Append to list
  3. Concatenate all curves: pd.concat(all_curves)
  4. Return combined DataFrame

Returns DataFrame with all dates:
  vintage_month | dpd_30_plus | dpd_60_plus | dpd_90_plus | observation_date
  -18          | 22.3        | 12.1        | 5.2         | 2024-01-31
  -18          | 23.1        | 12.8        | 5.5         | 2024-02-29
  -18          | 24.2        | 13.5        | 5.9         | 2024-03-31
  -17          | 20.1        | 11.3        | 4.8         | 2024-01-31
  -17          | 21.2        | 12.1        | 5.1         | 2024-02-29
  ...


METHOD 6: get_vintage_age_curve()
==================================

Purpose:
  Track a SINGLE vintage as it EVOLVES OVER TIME

Key Concept:
  Show how loans in one vintage cohort change delinquency as they age

Use Case:
  "I want to see how the January 2023 vintage (12 months old now)
   evolved from issuance (0 months) to today (12 months)"

Workflow:
  1. Filter data to specific vintage_month:
     vintage_df = df[df['vintage_month'] == vintage_month]
  2. For each observation_date in this vintage:
     a. Filter to this date
     b. Calculate age_in_months:
        age = (observation_date - origination_date) / 30
     c. Count loans by DPD status
     d. Calculate percentages
     e. Create row with age, dpd metrics
  3. Return DataFrame showing evolution

Returns DataFrame:
  observation_date | age_in_months | dpd_30_plus | dpd_60_plus | dpd_90_plus
  2023-01-31      | 0             | 1.2         | 0.3         | 0.0
  2023-02-28      | 1             | 2.5         | 0.8         | 0.1
  2023-03-31      | 2             | 4.1         | 1.5         | 0.3
  2023-04-30      | 3             | 5.8         | 2.3         | 0.5
  ...
  2024-01-31      | 12            | 14.2        | 8.5         | 3.2

Interpretation:
  - Shows natural delinquency progression as loans age
  - DPD rates typically increase with age
  - Can identify if vintage behaves abnormally


METHOD 7: get_available_observation_dates()
============================================

Purpose:
  Return list of all unique observation dates in dataset

Workflow:
  1. Get unique values: df['observation_date'].unique()
  2. Sort in ascending order
  3. Return sorted list

Used by Dashboard:
  - Populates date selector dropdowns
  - Shows date range available in data
  - Enables user to pick specific dates


METHOD 8: get_available_vintages()
==================================

Purpose:
  Return list of all vintage months in dataset

Workflow:
  1. Get unique values: df['vintage_month'].unique()
  2. Sort in ascending order
  3. Return sorted list

Used by Dashboard:
  - Populates vintage selector dropdowns
  - Shows range: oldest_vintage to newest_vintage
  - Enables filtering by specific vintages


# ============================================================================
# PART 3: DASHBOARD UTILITIES (dashboard/utils.py)
# ============================================================================

"""
DashboardDataManager Class
==========================

Purpose:
  Manages data transformation for dashboard visualization

KEY STATIC METHOD 1: prepare_curve_data()
==========================================

Purpose:
  Prepare data in format needed for Plotly charts

Workflow:
  1. Accept DataFrame with analysis results
  2. Accept list of selected DPD metrics
  3. Create empty dictionary: prepared_data = {}
  4. For each metric in selected_metrics:
     a. Check if metric exists in DataFrame columns
     b. Extract x values (vintage_month or age)
     c. Extract y values (DPD percentages)
     d. Get metric label (e.g., 'dpd_30_plus' → 'DPD 30+')
     e. Get metric color (from color mapping)
     f. Store in prepared_data[metric]
  5. Return prepared_data dictionary

Returns Structure:
  {
    'dpd_30_plus': {
        'x': [−18, −17, −16, ...],
        'y': [8.5, 9.2, 10.1, ...],
        'label': 'DPD 30+',
        'color': '#FFA500'
    },
    'dpd_60_plus': {
        'x': [−18, −17, −16, ...],
        'y': [2.1, 2.5, 3.2, ...],
        'label': 'DPD 60+',
        'color': '#FF6347'
    }
  }


KEY STATIC METHOD 2: aggregate_by_date()
========================================

Purpose:
  Compute average metrics for each observation date

Workflow:
  1. Group DataFrame by date_column
  2. For each date group:
     a. Calculate mean of dpd_30_plus
     b. Calculate mean of dpd_60_plus
     c. Calculate mean of dpd_90_plus
     d. Calculate sum of total_loans
  3. Reset index to convert groups to columns
  4. Return aggregated DataFrame

Returns:
  observation_date | dpd_30_plus | dpd_60_plus | dpd_90_plus | total_loans
  2024-01-31      | 15.2        | 8.3         | 3.1         | 25000
  2024-02-29      | 14.8        | 8.1         | 3.0         | 25000
  2024-03-31      | 15.5        | 8.7         | 3.3         | 25000


KEY STATIC METHOD 3: calculate_trend()
=======================================

Purpose:
  Calculate trend statistics for a series of values

Workflow:
  1. Check if series has at least 2 values
  2. Get start_value = series.iloc[0]
  3. Get end_value = series.iloc[-1]
  4. Calculate change_pct:
     change_pct = ((end_value - start_value) / start_value) * 100
  5. Classify trend:
     - If change_pct > 5%: trend = 'increasing'
     - If change_pct < -5%: trend = 'decreasing'
     - Else: trend = 'stable'
  6. Return dictionary with trend stats

Returns:
  {
    'trend': 'increasing' | 'decreasing' | 'stable',
    'change_pct': 12.5,
    'start_value': 10.2,
    'end_value': 11.5
  }

Use Case:
  Input: Series of [14.0, 14.5, 15.2, 16.1] (DPD 30+ over 4 months)
  Output: {
    'trend': 'increasing',
    'change_pct': 14.86,
    'start_value': 14.0,
    'end_value': 16.1
  }
"""


"""
MetricsCalculator Class
=======================

Purpose:
  Calculate business metrics for dashboard display

KEY METHOD 1: calculate_portfolio_health()
===========================================

Purpose:
  Get overall portfolio health metrics for display cards

Workflow:
  1. Sum total_loans across all vintages
  2. Calculate average DPD 30+: mean of all dpd_30_plus values
  3. Calculate average DPD 60+: mean of all dpd_60_plus values
  4. Calculate average DPD 90+: mean of all dpd_90_plus values
  5. Call _assess_stress() to classify portfolio stress level
  6. Return dictionary with all metrics

Returns:
  {
    'total_loans': 25000,
    'avg_dpd_30_plus': 14.5,
    'avg_dpd_60_plus': 8.2,
    'avg_dpd_90_plus': 3.1,
    'portfolio_stress': 'Stressed'
  }

KEY METHOD 2: _assess_stress()
===============================

Purpose:
  Classify portfolio stress level based on DPD rate

Classification Logic:
  - DPD < 2%: 'Healthy' (excellent portfolio quality)
  - DPD 2-5%: 'Stable' (good portfolio quality)
  - DPD 5-10%: 'Stressed' (concerning portfolio quality)
  - DPD ≥ 10%: 'Critical' (urgent action needed)

Used by Dashboard:
  - Color-coded metric displays
  - Alert users to portfolio stress
"""


"""
ChartFormatter Class
====================

Purpose:
  Format data for Plotly chart creation

KEY METHOD: format_for_line_chart()
===================================

Purpose:
  Convert DataFrame to Plotly-ready chart data structure

Workflow:
  1. Create chart_data dictionary with metadata
  2. Set x_axis information:
     a. Get x column title
     b. Extract x values as list
  3. For each y column in y_cols:
     a. Check if column exists in DataFrame
     b. Extract y values as list
     c. Get metric label and color
     d. Create series object
     e. Append to chart_data['series'] list
  4. Return chart_data

Returns Structure:
  {
    'title': 'Chart Title',
    'x_axis': {
        'title': 'Vintage Month',
        'data': [−18, −17, −16, ...]
    },
    'series': [
        {
            'name': 'DPD 30+',
            'data': [8.5, 9.2, 10.1, ...],
            'color': '#FFA500'
        },
        {
            'name': 'DPD 60+',
            'data': [2.1, 2.5, 3.2, ...],
            'color': '#FF6347'
        }
    ]
  }
"""


# ============================================================================
# PART 4: STREAMLIT DASHBOARD (dashboard/app.py)
# ============================================================================

"""
Streamlit Dashboard Architecture
=================================

Page Flow:
  1. Streamlit initializes on first load
  2. Page configuration set: wide layout, sidebar
  3. Custom CSS loaded for styling
  4. load_data() called (cached, runs once)
  5. Header rendered
  6. Sidebar controls rendered
  7. Tab interface created
  8. User interacts → specific tab function called
  9. Charts rendered in browser


CACHE DECORATOR: @st.cache_resource
====================================

Purpose:
  Cache expensive computations to avoid re-running

Workflow:
  @st.cache_resource
  def load_data():
      loans = generate_sample_loans(...)
      analysis = VintageAnalysis(loans)
      return analysis
  
  First call: Runs function, returns result, caches it
  Subsequent calls: Returns cached result (no re-execution)
  
  Why?
    - Data generation is expensive (2000 loans)
    - VintageAnalysis preprocessing is expensive
    - Without cache, regenerates on every button click
    - With cache, instant response to interactions


CHART CREATION FUNCTION 1: create_multi_curve_chart()
=====================================================

Purpose:
  Create Plotly line chart with multiple DPD curves

Workflow:
  1. Call vintage_analysis.get_dpd_curves_by_vintage(selected_vintages)
  2. Create empty Plotly Figure: fig = go.Figure()
  3. Define metric configuration (colors, labels):
     {
       'dpd_30_plus': {'color': '#FFA500', 'label': 'DPD 30+'},
       'dpd_60_plus': {'color': '#FF6347', 'label': 'DPD 60+'},
       'dpd_90_plus': {'color': '#DC143C', 'label': 'DPD 90+'}
     }
  4. For each selected_metric:
     a. Check if in returned data
     b. Create Scatter trace:
        - x = vintage_month values
        - y = metric values
        - mode = 'lines+markers' (line with points)
        - color = from config
        - hover_template = formatted tooltip text
     c. Add trace to figure: fig.add_trace()
  5. Update layout (titles, legend, styling)
  6. Return interactive Plotly figure

Plotly Trace Details:
  Scatter(
      x=[−18, −17, −16, ...],           # X values
      y=[8.5, 9.2, 10.1, ...],          # Y values
      mode='lines+markers',             # How to display
      name='DPD 30+',                   # Legend label
      line=dict(color='#FFA500', width=3),  # Line style
      marker=dict(size=8),              # Point style
      hovertemplate='formatted text'    # Tooltip on hover
  )

Hover Template Example:
  User hovers over point → Shows:
  "DPD 30+
   Vintage: -12M
   Rate: 8.5%"


CHART CREATION FUNCTION 2: create_date_comparison_chart()
==========================================================

Purpose:
  Create chart comparing curves across multiple dates

Workflow:
  1. If no dates provided, use last 3 dates in dataset
  2. Get color palette from Plotly: colors = px.colors.qualitative.Set2
  3. Create empty Plotly Figure
  4. For each observation_date in selected_dates:
     a. Call get_vintage_curve_by_date(observation_date)
     b. Get curve for all vintages on this date
     c. Assign color from palette: colors[idx % len(colors)]
     d. Create Scatter trace with this date's curve
     e. Use date as legend name
     f. Add to figure
  5. Update layout
  6. Return figure

Result:
  Multiple lines on same chart, each representing different date
  User can see curve evolution across dates


CHART CREATION FUNCTION 3: create_vintage_age_progression_chart()
================================================================

Purpose:
  Show how single vintage's delinquency evolves as it ages

Workflow:
  1. Call vintage_analysis.get_vintage_age_curve(selected_vintage)
  2. Get curve showing DPD progression with age
  3. Create Plotly Figure
  4. Create Scatter trace:
     - x = age_in_months (0, 1, 2, 3, ..., 12)
     - y = selected_dpd_metric values
     - mode = 'lines+markers'
     - fill = 'tozeroy' (fill area under curve)
  5. Update layout
  6. Return figure

Result:
  Area chart showing vintage aging pattern
  Example: Vintage starts at 1% DPD 90+, increases to 3% as it ages


TAB 1: render_multi_curve_tab()
===============================

Purpose:
  Render Multi-Curve Analysis tab

Workflow:
  1. Display header and description
  2. Create two columns for controls
  3. Column 1: Metric selector
     - Multiselect widget for DPD metrics
     - Default: all three (30+, 60+, 90+)
     - User can pick any combination
  4. Column 2: Info box about selection
  5. Create two more columns for vintage filter
  6. Column 1: Vintage selector (optional)
     - Multiselect widget for specific vintages
     - Default: empty (show all)
  7. Column 2: Info box
  8. If metrics selected:
     a. Call create_multi_curve_chart() with user selections
     b. Display chart: st.plotly_chart(fig)
     c. Display statistics below:
        - Average of each metric
        - Change (delta) from first to last
  9. Else: Show warning to select metrics


TAB 2: render_date_comparison_tab()
===================================

Purpose:
  Render Date Comparison tab

Workflow:
  1. Display header and description
  2. Create two columns
  3. Column 1: Date selector
     - Multiselect widget showing all available dates
     - Default: last 3 dates
  4. Column 2: Metric selector (single)
     - Dropdown widget (only one metric at a time)
     - Default: 'dpd_30_plus'
  5. If dates selected:
     a. Call create_date_comparison_chart()
     b. Display chart
     c. Display data table below showing all values
  6. Else: Show warning


TAB 3: render_vintage_age_tab()
===============================

Purpose:
  Render Vintage Age Progression tab

Workflow:
  1. Display header and description
  2. Create two columns
  3. Column 1: Vintage selector
     - Dropdown (single vintage selection)
     - Default: most recent vintage
  4. Column 2: Metric selector
     - Dropdown (single metric)
     - Default: 'dpd_30_plus'
  5. Call create_vintage_age_progression_chart()
  6. Display chart
  7. No additional controls needed


TAB 4: render_portfolio_overview_tab()
======================================

Purpose:
  Render Portfolio Overview tab

Workflow:
  1. Display header and description
  2. Get summary_report() from vintage_analysis
  3. Create 4 metric cards in row:
     - Card 1: Total Loans Issued
     - Card 2: Portfolio Default Rate (with delta)
     - Card 3: Total Delinquent Loans (with delta)
     - Card 4: Number of Vintages
  4. Display horizontal line separator
  5. Get vintage metrics:
     - Call calculate_vintage_metrics()
     - Convert to DataFrame with useful columns
  6. Display metrics table
     - Columns: Vintage, Total Loans, Current, DPD 30+, DPD 60+, DPD 90+, Delinquency Rate
     - Rows: One per vintage
     - Formatted nicely


MAIN FUNCTION: main()
======================

Purpose:
  Entry point that orchestrates entire dashboard

Workflow:
  1. Load data: analysis = load_data()
  2. Render header: render_header()
  3. Render sidebar: render_sidebar_controls()
  4. Create tab container with 4 tabs:
     - Tab 1: Multi-Curve Analysis
     - Tab 2: Date Comparison
     - Tab 3: Vintage Age Progression
     - Tab 4: Portfolio Overview
  5. For each tab:
     a. Call corresponding render function
     b. Pass analysis object
  6. Render footer with timestamp
  7. User interacts, Streamlit re-runs main() with updated selections


# ============================================================================
# PART 5: END-TO-END USER WORKFLOW EXAMPLE
# ============================================================================

"""
Complete Workflow: Multi-Curve Analysis
========================================

Step 1: User Opens Dashboard
  - Browser loads: http://localhost:8501
  - Streamlit initializes
  - load_data() called (cached if exists)
    - generate_sample_loans(2000 loans, 12 vintages)
    - VintageAnalysis(loans) created
    - Result cached for subsequent interactions

Step 2: User Selects DPD Metrics
  - User sees Multi-Curve tab
  - Checks: DPD 30+, DPD 60+, DPD 90+ (already selected)
  - User clicks to add/remove metrics
  - Streamlit detects selection change

Step 3: Dashboard Recomputes Chart
  - create_multi_curve_chart() called with selections
  - Calls: get_dpd_curves_by_vintage()
    - Calls: get_status_distribution()
      - For each vintage: count loans by status
      - Calculate percentages
    - For each metric:
      - Calculate cumulative rate
  - Creates Plotly Figure with 3 traces
  - Streamlit renders to browser

Step 4: User Sees Chart
  - Chart displays with multiple colored lines
  - Each line = one DPD metric
  - Can hover to see exact values
  - Can zoom/pan for details
  - Can click legend to toggle series

Step 5: User Interacts With Chart
  - Hovers over point
  - Sees tooltip: "DPD 30+, Vintage: -12M, Rate: 8.5%"
  - Clicks to zoom into region
  - Uses legend to hide/show series

Step 6: User Applies Vintage Filter
  - Selects only recent vintages: -6, -5, -4, -3, -2, -1
  - Streamlit re-runs main()
  - get_dpd_curves_by_vintage([-6,-5,-4,-3,-2,-1]) called
  - Chart updates to show only 6 vintage curves
  - Metrics recalculated and displayed

Step 7: User Views Statistics
  - Below chart sees 3 metric cards:
    - "DPD 30+: 14.2% (Δ +1.5%)"
    - "DPD 60+: 8.5% (Δ +0.8%)"
    - "DPD 90+: 3.2% (Δ +0.2%)"
  - Delta shows change from oldest to newest vintage

Step 8: User Switches Tabs
  - Clicks "Date Comparison" tab
  - Dashboard switches to render_date_comparison_tab()
  - Gets available observation dates
  - Displays date selector with last 3 dates pre-selected
  - User sees new interface for this tab
  - Previous tab state preserved in session_state


Complete Workflow Ends ✓
=========================
"""
