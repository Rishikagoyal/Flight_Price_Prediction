# Flight_Price_Prediction

## Summary

 This project aimed to create a machine learning model that could
 accurately estimate airplane ticket pricing based on a variety of
 variables such as airline, source, destination, number of stops, trip
 duration, and travel dates. Thorough cleaning and preprocessing were
 performed on the data, which included encoding category variables,
 addressing missing values, and parsing conflicting time formats. The
 dataset was converted into a format appropriate for model training
 using appropriate feature engineering.
 Several regression models, such as Random Forest, Decision Tree, and
 Linear Regression, were assessed. With an R2 score of 0.82 and an
 RMSE of around ₹1965, the Random Forest Regressor yielded the most
 dependable results following hyperparameter optimization with
 RandomizedSearchCV. For airline businesses or travel platforms, the
 final model offers a strong basis for forecasting and optimizing ticket
 pricing strategies.

## Tools Used
1. Python:Core programming language used for all data handling,
 modeling, and evaluation
2. Pandas: Used for preprocessing, data manipulation, and cleaning.
3. NumPy: Used to handle arrays and perform mathematical computations.
4. Matplotlib and Seaborn: visualization tools for data processing and
 graphing.
5. Scikit-learn: machine learning library used for model testing, evaluation,
 and training

## Challenges Faced

1. Missing Values in Columns:
 Several fields in the dataset have missing values, including the Price,
 Route, and Total_Stops columns. To deal with this, we employed mode
 values for categorical columns and median imputation for numerical
 ones. This made sure that we didn't introduce distortion while still
 preserving valuable data.
2. Inconsistent or Irregular Formats in Date and Time:
 The Date_of_Journey, Arrival_Time, and Duration columns had string
 formats. We converted them into usable numerical features like day,
 month, hour, and minutes for better model performance.
3. Handling Categorical Variables
 We converted categorical variables like Airline, Source, and Destination
 into binary columns using One-Hot Encoding. This allowed the model to
 process them without implying any ordinal relationship
4.  Complex Feature: Route Column
 Instead of parsing the complex Route strings, we extracted the number of
 stops from the Total_Stops column for a cleaner and more reliable
 feature.
5.  Choosing the Right Algorithm:
 We compared Linear Regression, Decision Tree, and Random Forest
 models using RMSE and R² scores. Random Forest with
 RandomizedSearchCV delivered the best performance.

## Conclusion

 The Flight Fare Prediction project successfully applied machine learning
 techniques to forecast airline ticket prices with high accuracy. Through
 effective data preprocessing, insightful feature engineering, and
 comparative model evaluation, the Random Forest Regressor emerged
 as the most reliable model with an R² score of 0.82 and an RMSE of
 approximately ₹1965. The final model demonstrates strong predictive
 capabilities and is well-suited for deployment in airline pricing systems
 or travel platforms, enabling smarter, data-driven decision-making for
 both businesses and consumers.
