
Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

Task 1: Understand the Business Problem

1.What decision needs to be made

Company leadership wants to know if new onboarding and activation campaign should be launched to all users for early reveneu realisation

2.Who the decision impacts

Decision directly impacts new user i.e treatment group

3.What metric should improve

The objective of the campaign is to improve user conversion and early engagement. 

4.What risks must be monitored

a) Increase in support ticket
b) Drop in engagement score
c) % increase in refund request

5.What evidence is required before making a recommendation

a) Significant Increase in onboarding completion rate p<0.05
b) Positive change in started trial and converted to paid
c) higher average engagement_score for the treatment group compared to control.



Task 2: Define the North Star Metric

Increase in revenue generation in 30 days 

a) Why this metric is the main success metric

It indicate that user find new onboarding and activation process favoring ,less time consuming,easy to handle hence prefer choice to make decision leading to revenue generation

if user find process difficult there will be increase in support tickets followed by churn

b) Why other metrics are supporting metrics instead of the North Star

visit to landing page, start using followed by onboarding completion & converted to paid beyond 30 days dont assure that the new process is favoring client. There is risk client getting churn .

c) How this metric connects to business growth

Growth is always calculated base on revenue generation comparing with new and old process.
Business generating early revenue is good indicator customer favoring products and likely to recommend other users

d)What could go wrong if this metric is optimized blindly

Any late revenue realization doesn't indicate successful rollout of new onboarding and activation process. 


Task 4: Clean and Prepare Experiment Data

1)Missing values
Device type and traffic source has miss value. It is identified using count function

2)Group counts
Each column is identified using count function.Total 2 unique group found control and treatment

3)Duplicate user IDs
Countif formula used to find duplicate user. There are 8 user id which are duplicate

4)Invalid binary values
No issue found

5)Outliers in revenue
average of revenue is 52.82 ,mean is 0 and max is 8610.72 so there are outlier exist
there are 1336 records are with 0 revenue so median is also 0

6)Segment distribution across groups
Region = Unique count 4 =Formula use counta(unique(range))
Device_type= unique count 4
tariff_source = unique count 6
plan_type = unique count 3