# Engine Size and Highway Fuel Efficiency

## About the Project

For this project, I wanted to see if the size of a car's engine has an impact on how much fuel it uses on the highway. I used R to work with the data, look for patterns, and see if there was a relationship between engine size and highway MPG.

## Research Question

Does engine size help explain highway miles per gallon (MPG)?

## Data and What I Did

I used the `mpg` dataset from the ggplot2 package in R.

- Started with 234 vehicle observations and 11 variables.
- Checked the data for missing values and duplicates.
- Selected engine size (`displ`) and highway MPG (`hwy`) for my analysis.
- Created a scatterplot to visualize the relationship.
- Calculated the correlation.
- Used linear regression to measure the relationship between the two variables.

## Results

The results showed a negative relationship between engine size and highway fuel efficiency.

- Correlation: -0.766
- R-squared: 58.68%
- Regression slope: -3.53
- P-value: Less than 0.001

The model showed that for every additional liter of engine size, highway MPG decreased by about 3.53 on average.

## What I Learned

This project helped me get more comfortable using R and working with data. I learned how to create visualizations, calculate correlations, and use linear regression to understand relationships between variables. I also learned how to interpret the results and explain what they mean.

## Tools Used
- RStudio
- R
- ggplot2
- Linear Regression
- Data Visualization

## Project Files
- R Analysis
- Final Project Presentation
