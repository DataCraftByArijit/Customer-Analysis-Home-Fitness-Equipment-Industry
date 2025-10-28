# Customer Analysis : Home Fitness Equipment Industry
This project analyzes Aerofit’s treadmill customer data to identify key demographic and behavioral characteristics influencing product preference. Through descriptive analytics and probability-based insights, it develops customer profiles to support targeted marketing and product recommendations.

# Project Overview
Aerofit, a prominent fitness equipment brand, aims to enhance its marketing and sales strategy by understanding its treadmill customers better. This project performs descriptive analytics on Aerofit’s customer dataset to explore variations in demographics and purchasing behavior across treadmill models. Using tables, charts, and two-way contingency analyses, the study identifies customer segments most likely to prefer each product. Conditional and marginal probabilities are computed to uncover relationships among variables like age, income, and product type, helping the company tailor product recommendations and promotional strategies effectively.

# Problem Statement
Aerofit’s market research team seeks to determine how customer characteristics differ across treadmill models. Understanding these differences will enable the company to recommend suitable products to new customers and design targeted marketing campaigns to improve sales conversion and customer satisfaction.

# Objectives
  - Identify demographic and behavioral characteristics of customers for each treadmill model.
  - Perform descriptive analytics to create detailed customer profiles.
  - Construct two-way contingency tables to explore relationships between customer attributes and product types.
  - Compute marginal and conditional probabilities to quantify associations between variables.
  - Derive insights to support personalized product recommendations and data-driven marketing strategies.

# Dataset Overview
  - Dataset Name: Aerofit_treadmill.csv
  - Observation Period: 3 months
  - Data Type: Customer purchase and demographic data

# Feature Description 
  - Product Purchased : Type of treadmill bought — KP281, KP481, or KP781
  - Age :	Customer's age in years
  - Gender :	Male or Female
  - Education : Years of education completed
  - MaritalStatus : Single or Partnered
  - Usage :	Average number of times the treadmill is used per week
  - Income :	Annual income (in USD)
  - Fitness :	Self-rated fitness level on a scale of 1 (poor) to 5 (excellent)
  - Miles :	Average miles the customer expects to walk/run per week

# Milestones
  - Data Import & Initial Exploration
  - Data Cleaning & Preprocessing
  - Non-Graphical Analysis
  - Graphical Analysis
  - Probability Analysis
  - Customer Profiling
  - Findings
  - Recommendations

# Findings from Non-Graphical Analysis
  - Aerofit Treadmill Model-Wise Sales
    - KP281: 44.44% of total treadmills sold
    - KP481: 33.33% of total treadmills sold
    - KP781: 22.22% of total treadmills sold
  - Buyer Demographics
    - ~58% of buyers are male
    - ~67% of buyers are below 30 years; ~7% are above 40 years
    - ~54% are moderately fit (Fitness = 3); ~84% have Fitness ≥ 3
    - 90% have 14, 16, or 18 years of education
    - ~60% are partnered
  - Expected Usage
    - ~67% plan to use the treadmill 3–4 days per week
    - ~54% expect to run 51–100 miles/week
    - ~20% expect to run 101–150 miles/week
   
# Findings from Graphical Analysis
  - Product choice has strong positive correlation with :
    - Income (0.62) – higher income → higher variant treadmill
    - Fitness (0.59) – fitter individuals prefer premium models
    - Miles (0.57) – more weekly miles → higher variant treadmill
    - Usage (0.54) – frequent users opt for advanced treadmills
    - Education (0.50) – more educated customers buy higher-end models
  - Age is positively correlated with Education (0.51)
  - Gender shows slight negative correlation with Fitness, Income, and Miles (male=0, female=1)
  - Education is positively correlated with Income – more educated customers earn more
  - Marital Status has some correlation with Age and Income
  - Usage, Miles, and Fitness are highly inter-correlated
  - Buyers with Income ≥ $70,000 and Miles > 210/week exclusively purchased KP781.

# Recommendations :
  1. Pre-Sales Questionnaire
    -  Collect key customer information during walk-ins or online inquiries :
       - Income
       - Fitness Level
       - Expected Weekly Usage
       - Expected Weekly Miles
       - Gender
       - Education
       - Age
       - Marital Status
     This will allow personalized product recommendations and improve conversion rates.

  2. Product Demonstration Strategy
     - High-Income & Active Buyers :
       - Customers with Income ≥ $70,000 and Miles > 210/week → Demonstrate KP781 first
       - Fit, active males with high income also fall in this category.
     - Moderately Active or Budget-Conscious Buyers :
       - Males with lower usage/miles → Pitch KP281
       - Females → Start with KP281, then KP481 if usage/miles goals are higher
       - KP781 is rarely suited for female buyers based on current sales trends
     - General Rule :
       - Higher Fitness, Income, Usage, and Miles → higher likelihood of choosing premium models (KP481/KP781)
       - Younger, moderately fit, or lower-income customers → entry-level KP281 preferred.
      
  3. Marketing & Upselling
     - Highlight durability, advanced features, and premium experience for KP781 to affluent, active users
     - Promote affordability and ease-of-use for KP281 to beginners or cost-conscious buyers
     - KP481 can be pitched as a balanced option for moderately active users who want better features than KP281 without the premium cost of KP781.

  4. Store Layout & Demo Placement
     - Place KP781 in premium or VIP demonstration areas, focusing on active, high-income visitors
     - Place KP281 near the entrance for quick trials, targeting first-time buyers or less active users
     - KP481 in a middle section for moderate users evaluating upgrades
    
