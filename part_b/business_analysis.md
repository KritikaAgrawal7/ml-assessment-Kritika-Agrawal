# Business Case Analysis
### B1 (a): Problem Formulation

This problem is a supervised learning problem where we are trying to predict how many items will be sold.

The target variable is `items_sold`.

The input features include things like store size, location type, promotion type, whether it is a weekend or festival, and competition around the store.

Since we are predicting a number, this is a regression problem.


### B1 (b): Problem Formulation
BRevenue is not the best measure because it can change due to pricing, discounts, or promotions.

Items sold is better because it directly shows how many products customers are actually buying.

This gives a clearer picture of demand and how effective the promotions are.

This shows that the target variable should always match the actual business goal.

### B1 (c): Problem Formulation
Using one single model for all stores may not work well because different stores behave differently.

For example, urban and rural stores may respond differently to the same promotion.

A better approach would be to either create separate models for different types of stores or include store-related features in the model.

This helps capture differences in customer behavior across locations.

### B2 (a). Data and EDA Strategy
The data from different tables can be joined using common columns like store_id and transaction_date.

The final dataset would have one row per store per time period.

Before modeling, I would create useful summaries like total items sold, number of visits, and average basket size.

This helps in making the data more meaningful for the model.

### B2 (b). Data and EDA Strategy
Before building the model, I would explore the data to understand patterns.

First, I would check how the target variable (items sold) is distributed.

Then I would look at correlations to see which features are important.

I would also compare sales across different categories like promotion type, store size, and location.

Finally, I would look at time-based trends like weekends and festivals.

These steps help in better feature selection and improving the model.

### B2 (c). Data and EDA Strategy
If most transactions happen without promotions, the data is imbalanced.

This can make the model ignore the impact of promotions.

To handle this, I would make sure both promotion and non-promotion cases are properly represented.

I can also analyze them separately to better understand their effect.

This helps the model learn more accurately.


### B3(a). Model Evaluation and Deployment
Since this is time-based data, I would split the data based on time.

Older data will be used for training and newer data for testing.

A random split is not suitable because it can mix past and future data.

For evaluation, I would use RMSE and MAE.

RMSE gives more importance to large errors, while MAE gives average error.

### B3(b). Model Evaluation and Deployment
The model can give different recommendations for the same store in different months because customer behavior changes over time.

For example, festivals or seasonal trends can affect sales.

Feature importance helps explain which factors influenced the prediction.

This makes it easier to explain the model decisions to the business team.

### B3(c). Model Evaluation and Deployment
The trained model can be saved and reused for future predictions.

Every month, new data can be processed and passed through the same pipeline to get predictions.

The model performance should be monitored regularly.

If performance drops, the model should be retrained with new data.

This ensures the model stays accurate over time.