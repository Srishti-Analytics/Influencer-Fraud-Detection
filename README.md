📌 Project Overview
This project focuses on detecting fraudulent or suspicious influencers based on their engagement patterns and growth metrics. With the rise of influencer marketing, brands often face challenges in identifying fake influencers who manipulate metrics like followers, likes, and comments.
The objective of this project is to analyze influencer data and identify anomalies that may indicate fraudulent behavior.

🎯 Objective
To detect potential influencer fraud by analyzing engagement metrics and identifying unusual patterns using data analysis and machine learning techniques.

🛠️ Tech Stack
Python
Pandas, NumPy
Matplotlib
Scikit-learn

📊 Dataset
A dataset of 5000 influencers was generated, including features such as:
Followers
Average Likes
Average Comments
Posts per Month
Follower Growth Rate
Engagement Rate

🧹 Data Preprocessing
Handled missing and infinite values
Created new features:
Engagement Rate
Likes-to-Followers Ratio
Comments-to-Likes Ratio
Removed invalid and inconsistent data

📈 Exploratory Data Analysis (EDA)
Distribution of engagement rate
Relationship between followers and engagement
Growth rate vs engagement patterns
Identified outliers and unusual behavior

🤖 Modeling Approach
Feature scaling using StandardScaler
Applied machine learning techniques to identify anomalies and suspicious influencers

📌 Key Insights
Influencers with unusually high followers but low engagement were flagged as suspicious
Abnormal engagement ratios indicate possible fake interactions
Sudden spikes in follower growth can indicate fraudulent activity

📊 Results
The model successfully identified patterns associated with fake or low-quality influencers, helping in better decision-making for influencer marketing campaigns.

💼 Business Impact
Helps brands avoid investing in fake influencers
Improves ROI in influencer marketing
Enables data-driven influencer selection
