# Customer Analysis for AeroFit (Industry : Home Fitness Equipment)
This project explores AeroFit’s treadmill customer data from the past three months to analyze how purchasing behavior and product preference vary across different demographics — focusing on age, gender, education, marital status, income, fitness level, and expected usage.

# Project Overview
This project examines AeroFit’s treadmill sales data to uncover how spending behavior and model preferences vary across different customer profiles. It aims to answer key questions such as: Which demographic is most likely to buy the premium KP781 model? How do fitness levels and income correlate with the treadmill tier purchased? The insights derived can help AeroFit refine its marketing, product demonstration strategies, and sales upselling for better customer targeting.

# Problem Statement
The market research team at AeroFit wants to identify the characteristics of the target audience for each type of treadmill offered by the company, to provide a better recommendation of the treadmills to the new customers. The team decides to investigate whether there are differences across the product with respect to customer characteristics.

# Objectives
  * Perform descriptive analytics to create a customer profile for each AeroFit treadmill product by developing appropriate tables and charts.
  * Construct two-way contingency tables for each product and compute all conditional and marginal probabilities along with their business impacts.
  * Perform missing value and outlier detection to ensure data quality.
  * Explore relationships and correlations among different factors using heatmaps and pair plots.
  * Provide clear, actionable recommendations for the business based on the analytical inferences without using technical jargon.

# Data Set
  * Product Purchased: KP281, KP481, or KP781
  * Age: In years
  * Gender: Male / Female
  * Education: In years
  * MaritalStatus: Single or partnered
  * Usage: The average number of times the customer plans to use the treadmill each week
  * Income: Annual income (in $)
  * Fitness: Self-rated fitness on a 1-to-5 scale
  * Miles: The average number of miles the customer expects to walk/run each week

# Milestones
  * Import the dataset and observe basic metrics like the shape of data, data types, and statistical summaries.
  * Perform Non-Graphical Analysis, including value counts and unique attributes.
  * Conduct Visual Analysis (Univariate & Bivariate) using distplots, countplots, histograms, and boxplots.
  * Check correlation among attributes using Heatmaps.
  * Calculate marginal and conditional probabilities using pandas crosstab.
  * Detect missing values and outliers based on Z-scores and boxplots.
  * Extract Business Insights based on the analysis.
  * Provide business recommendations.

# Findings
  * No missing or null values were found in the dataset.
  * Male buyers have higher value outliers from both an Income and Miles perspective.
  * 44.44% of the treadmills sold are KP281, 33.33% are KP481, and 22.22% are KP781.
  * Approximately 58% of AeroFit treadmill buyers are male.
  * Approximately 67% of the buyers fall in the below 30 age group, and very few (approx 7%) fall in the above 40 age group.
  * 90% of the buyers have an education level of 14, 16, or 18 years put together.
  * Approximately 60% of the treadmill buyers are "Partnered".
  * Approximately 84% of the buyers are moderately fit or better (Fitness >= 3).
  * Approximately 67% of buyers want to use the machine for 3-4 days a week.
  * Product choice has a high correlation with Income (0.62), Fitness (0.59), Miles (0.57), and Usage (0.54).
  * As income, expected miles, and fitness levels increase, the purchase of the higher variant treadmill increases.
  * If the customer's income is over $70,000 and expected miles are above 210, the KP781 is the choice made by all buyers.

# Recommendations
  * Implement a Pre-Sales Questionnaire to collect key customer information (Income, Fitness, Usage, Miles, Gender, Education, Age, Marital Status) during walk-ins or online inquiries to improve personalized recommendations and conversion rates.
  * Demonstrate the KP781 first to high-income and active buyers (Income >= $70,000 and Miles > 210/week).
  * Pitch the entry-level KP281 to males with lower usage/miles.
  * Start with the KP281 for female buyers, moving to the KP481 if their usage/miles goals are higher, as the KP781 is rarely suited for female buyers based on current trends.
  * Highlight durability, advanced features, and premium experience for the KP781 to affluent, active users in marketing campaigns.
  * Promote affordability and ease-of-use for the KP281 to beginners or cost-conscious buyers.
  * Pitch the KP481 as a balanced option for moderately active users who want better features than the KP281 without the premium cost.
  * Optimize store layout by placing the KP781 in premium or VIP demonstration areas, placing the KP281 near the entrance for quick trials by first-time buyers, and placing the KP481 in a middle section for moderate users evaluating upgrades.

# Colab Link
  * https://colab.research.google.com/drive/1iuXoNdMgLG21OyhSZfSa9_yAGARXsP2S

# Data Link
  * https://drive.google.com/file/d/1GBjnoDhcbmr2M0EyIOipagb2tr3hhv4B/view?usp=drive_link
