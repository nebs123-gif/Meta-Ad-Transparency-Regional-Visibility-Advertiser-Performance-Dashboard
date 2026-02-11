# Meta-Ad-Transparency-Regional-Visibility-Advertiser-Performance-Dashboard
This project presents a comprehensive Business Intelligence dashboard that analyzes advertiser performance and regional visibility patterns using Meta's Ad Library data for the UK market over a 90-day period. The dashboard provides actionable insights into advertising efficiency, regional CPM variations, and spend optimization opportunities.


# Meta Ad Transparency: Regional Visibility & Advertiser Performance Dashboard


 Project Overview

This project presents a comprehensive Business Intelligence dashboard that analyzes advertiser performance and regional visibility patterns using Meta's Ad Library data for the UK market over a 90-day period. The dashboard provides actionable insights into advertising efficiency, regional CPM variations, and spend optimization opportunities.

Core Question: Which advertisers and regions generate the highest return on ad visibility, and what performance patterns can be used to optimize future campaigns?

 Key Objectives

- Analyze the relationship between ad spend and impression generation across UK regions
- Identify high-performing advertisers based on visibility efficiency metrics
- Map regional cost-per-thousand-impressions (CPM) variations
- Discover optimization opportunities through spend vs. visibility analysis
- Provide data-driven recommendations for campaign targeting strategies

 Dashboard Metrics

Primary KPIs
- Total Ad Spend: £7.30K (90-day period)
- Average Number of Ads: 9.19 per advertiser
- Visibility Efficiency Score: 0.01 (normalized metric)
- Cost Per Thousand Impressions: £163.09K

Analytical Components

1. Visibility and Efficiency Score
   - Ranks advertisers by impressions generated per £ spent
   - Identifies strategic targeting effectiveness
   - Highlights efficiency outliers

2. Regional CPM Analysis
   - Geographic visualization of cost efficiency across UK regions
   - Comparative analysis of England, Wales, and Scotland
   - Identifies lower-cost regions for budget optimization

3. Spend vs. Impression Correlation
   - Scatter plot analysis revealing non-linear relationships
   - Identifies optimal spend thresholds
   - Highlights targeting quality over volume

4. Spend Share by Promoters
   - Competitive landscape analysis
   - Share of voice vs. share of spend comparison
   - Identifies over-indexing and under-indexing advertisers

5. Regional Distribution Analysis
   - Ad library presence by region
   - Identifies underutilized high-visibility regions
   - Geographic optimization opportunities

Key Insights

1. Visibility Efficiency Leaders
Finding: Smaller, targeted organizations outperformed larger advertisers in efficiency.

- Barnett Survivors Limited achieved a visibility efficiency score of 0.61
- Acorns Children's Hospice scored 0.38
- New World Politics recorded 0.34

Implication: Strategic, region-focused targeting can outperform high-budget campaigns that lack precision.

 2. Regional CPM Variations
Finding: Significant cost disparities exist across UK regions.

- England demonstrates the strongest cost-efficiency
- Wales and Scotland show noticeably higher CPM
- Regional budget reallocation could improve overall ROI by 15-25%

Recommendation: Reallocate budget towards lower-CPM regions while maintaining visibility in high-value markets.

3. Spend-Efficiency Paradox
Finding: Heavy spending doesn't guarantee proportionate visibility.

- A cluster of moderate spenders achieved strong impression counts
- Several high-spend advertisers underperformed on efficiency metrics
- Targeting quality demonstrated greater impact than budget volume

Strategy: Focus on audience precision and regional optimization rather than increasing spend linearly.

 4. Share of Voice Opportunities
Finding: Spend share doesn't always correlate with impression share.

Top Spenders by Share:
- British Red Cross: 5.2%
- Greenpeace UK: 4.1%
- Oxfam Great Britain: 3.8%
- Save the Children: 3.0%

Insight: Smaller advertisers captured competitive impression shares, indicating opportunities to reduce overspend while maintaining visibility.

 5. Regional Distribution Gaps
Finding: Imbalances in regional ad presence reveal untapped opportunities.

- Some advertisers under-utilize high-visibility, low-CPM regions
- Geographic gaps represent optimization potential
- Regional ad library presence varies significantly across promoters

 Technical Implementation

Data Sources
- Meta Ad Library API (UK Region)
- Date Range: Last 90 days
- Coverage: All active UK advertisers in Meta's transparency library

Tools & Technologies
- Visualization Platform: Microsoft Power BI Desktop
- Data Modeling: Power Query (ETL)
- Geographic Mapping: TomTom & Microsoft Bing Maps integration
- Analysis Framework: DAX (Data Analysis Expressions)

 Data Model Structure
┌─────────────────┐
│   Advertisers   │
├─────────────────┤
│ - Advertiser ID │
│ - Name          │
│ - Category      │
│ - Total Spend   │
└────────┬────────┘
         │
         │ 1:M
         │
┌────────▼────────┐      ┌──────────────┐
│    Campaigns    │──M:1─▶│   Regions    │
├─────────────────┤      ├──────────────┤
│ - Campaign ID   │      │ - Region ID  │
│ - Advertiser ID │      │ - Name       │
│ - Region ID     │      │ - CPM        │
│ - Spend         │      │ - Geography  │
│ - Impressions   │      └──────────────┘
│ - Ads Count     │
└─────────────────┘

Key DAX Measures

dax
Visibility Efficiency Score = 
DIVIDE(
    SUM(Campaigns[Impressions]),
    SUM(Campaigns[Spend]),
    0
)

CPM = 
DIVIDE(
    SUM(Campaigns[Spend]) * 1000,
    SUM(Campaigns[Impressions]),
    0
)

Spend Share = 
DIVIDE(
    SUM(Campaigns[Spend]),
    CALCULATE(
        SUM(Campaigns[Spend]),
        ALL(Advertisers)
    ),
    0
)

 Getting Started

Prerequisites
- Microsoft Power BI Desktop (latest version)
- Python 3.8+ (for data extraction scripts)
- Meta Ad Library API access 

 Usage Examples

Scenario 1: Identifying Cost-Efficient Regions
Use Case: A charity wants to maximize reach with a limited budget.

Dashboard Workflow:
1. Navigate to "CPM by Region" map
2. Identify low-CPM regions 
3. Cross-reference with "Number of Ads by Regional Spend"
4. Target underutilized, low-cost regions

Expected Outcome: 20-30% reduction in CPM while maintaining reach.

Scenario 2: Benchmarking Against Competitors
Use Case: An NGO wants to understand its visibility efficiency relative to peers.

Dashboard Workflow:
1. Review "Visibility and Efficiency Score" ranking
2. Locate organization position
3. Compare with "Spend Share by Promoters"
4. Identify efficiency gap or advantage

Expected Outcome: Data-driven budget reallocation strategy.

Scenario 3: Campaign Performance Audit
Use Case: A government department needs to audit advertising ROI.

Dashboard Workflow:
1. Analyze "Impression by Amount Spent" scatter plot
2. Identify position relative to trend line
3. Review regional distribution patterns
4. Generate optimization recommendations

Expected Outcome: Evidence-based performance report with actionable insights.

 Methodology

Data Collection
Data was extracted from Meta's Ad Library API with the following parameters:
- Geographic Scope: United Kingdom
- Time Period: 90 days (rolling window)
- Advertiser Types: All categories (charities, government, commercial, political)
- Platforms: Facebook and Instagram

 Metric Definitions

Visibility Efficiency Score
Efficiency = Total Impressions ÷ Total Spend (£)

Measures how many impressions an advertiser generates per pound spent. Higher values indicate better targeting efficiency.

Cost Per Thousand Impressions (CPM)
CPM = (Total Spend ÷ Total Impressions) × 1,000
Standard advertising metric showing the cost to reach 1,000 people.

Spend Share
Spend Share = Advertiser Spend ÷ Total Market Spend
Percentage of total advertising expenditure attributed to each advertiser.

Analytical Approach

1. Data Cleaning: Removed incomplete records, standardized advertiser names, geocoded regional data
2. Normalization: Calculated efficiency scores on 0-1 scale for comparability
3. Segmentation: Grouped advertisers by category, spend tier, and region
4. Visualization: Created multi-dimensional views to surface insights
5. Validation: Cross-checked findings against industry benchmarks

 Strategic Recommendations

For Advertisers

1.   Prioritize Targeting Quality Over Budget Volume
   - Focus on audience precision and regional optimization
   - Test smaller budgets in high-efficiency regions before scaling

2. Exploit Regional Cost Disparities
   - Shift budget allocation toward lower-CPM regions
   - Maintain presence in high-value markets while optimizing spend

3.  Learn from Efficiency Leaders
   - Study campaigns from high-performing advertisers
   - Adopt region-focused targeting strategies
   - Implement consistent multi-region presence

4.  Monitor Competitive Positioning 
   - Track share of voice vs. share of spend
   - Identify opportunities where competitors are overspending
   - Adjust strategy based on efficiency benchmarks

    For Platform Strategists

1.   Develop Region-Specific Pricing Models
   - Address CPM disparities across UK regions
   - Create incentives for underutilized markets

2.   Improve Transparency Tooling
   - Provide real-time efficiency metrics to advertisers
   - Offer regional performance comparisons
   - Enable automated optimization recommendations

This project is licensed under the MIT License 
Acknowledgments

- Meta Ad Library for providing transparent advertiser data
- Power BI Community for visualization best practices
- UK Digital Advertising Community for insights and feedback


Note: This dashboard analyzes publicly available Meta Ad Library data. All metrics and insights are based on transparency data provided by Meta and represent advertiser behavior in the UK market during the analyzed period.

*Last Updated: February 2026*
