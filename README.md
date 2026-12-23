# Aviation Accident Analysis
# Aviation Safety Analysis: Aircraft Risk and Safety Evaluation

## 1. Project Overview

This project analyzes historical aviation accident data to identify factors associated with aircraft safety, passenger injuries, and aircraft destruction.

The analysis aims to support an aviation investment company in evaluating aircraft safety and identifying aircraft characteristics associated with comparatively lower accident-related risks.

Using Python and data analysis techniques, the project explores accident patterns, compares aircraft categories, and investigates how factors such as aircraft manufacturer, weather conditions, and number of engines relate to accident outcomes.

## 2. Business Problem

An aviation investment company intends to expand into the aviation industry but needs evidence-based insights to guide its aircraft purchasing decisions.

The company requires an understanding of:

- Which aircraft manufacturers demonstrate comparatively better safety outcomes.
- Whether small or large aircraft experience different injury and destruction rates.
- How weather conditions relate to accident severity.
- Whether the number of engines is associated with differences in accident outcomes.
- Which aircraft characteristics should be considered when evaluating operational risk.

## 3. Project Objectives

The main objectives are to:

1. Clean and prepare historical aviation accident data.
2. Investigate aircraft destruction rates across manufacturers.
3. Compare serious and fatal passenger injury rates between small and large aircraft.
4. Examine the relationship between weather conditions and accident outcomes.
5. Investigate accident outcomes across different engine configurations.
6. Identify patterns that can inform aircraft purchasing and safety evaluations.

## 4. Dataset

The project uses historical aviation accident records from the National Transportation Safety Board (NTSB) aviation accident database.

The dataset contains information relating to:

- Accident dates and locations.
- Aircraft manufacturers and models.
- Aircraft categories.
- Number and type of engines.
- Weather conditions.
- Passenger injuries and fatalities.
- Aircraft damage and destruction.
- Purpose of flight.

The dataset is cleaned and transformed before analysis to improve consistency and support reliable comparisons.

## 5. Data Cleaning and Preparation

The cleaning process involves:

- Removing irrelevant records and handling missing values.
- Standardizing selected categorical variables.
- Converting date fields into appropriate datetime formats.
- Cleaning passenger injury and aircraft damage columns.
- Filtering records to focus on the selected analysis period.
- Handling invalid passenger capacity and injury values.
- Creating additional variables to support the analysis.

### Derived Variables

**Aircraft Destroyed**

A binary variable identifying whether an aircraft was recorded as destroyed.

**Fatal/Serious Injury Fraction**

A metric estimating the proportion of people involved in an accident who sustained fatal or serious injuries.

**Aircraft Size**

A classification separating aircraft into small and large categories using passenger capacity.

These variables allow more consistent comparisons of accident outcomes.

## 6. Exploratory Data Analysis

The analysis investigates several dimensions of aviation safety.

### 6.1 Aircraft Destruction by Manufacturer

Aircraft destruction rates are compared across manufacturers to identify differences in recorded accident outcomes.

Manufacturers are evaluated using the proportion of accidents in which aircraft were destroyed.

### 6.2 Passenger Injury Rates for Small Aircraft

The analysis examines the distribution of fatal and serious injury fractions among small aircraft manufacturers.

Manufacturers are compared using their average injury fractions, with minimum observation thresholds applied to reduce the influence of manufacturers with very few accident records.

### 6.3 Passenger Injury Rates for Large Aircraft

A similar analysis is conducted for large aircraft to investigate differences in passenger injury outcomes.

The results provide a comparative view  of injury patterns across manufacturers.

6.4 Weather Conditions and Accident Outcomes

Weather conditions are examined to investigate their relationship with aircraft destruction and passenger injury rates.

This analysis helps identify whether recorded accident outcomes vary across different weather categories.

6.5 Number of Engines and Accident Outcomes

The analysis investigates whether accident destruction rates and injury fractions differ across aircraft with different engine configurations.

This provides additional context when evaluating aircraft characteristics and associated accident outcomes.

7. Key Findings

The project uses descriptive statistics and visualizations to identify patterns in historical accident records.

The main findings are presented through:

Differences in aircraft destruction rates across manufacturers.

Comparisons of injury distributions between small and large aircraft.

Variations in accident outcomes across weather conditions.

Differences in accident outcomes across engine configurations.

These findings should be interpreted as historical associations rather than proof that a particular aircraft characteristic directly causes an accident outcome.

8. Business Recommendations

Based on the analysis, the aviation investment company should:

Consider multiple safety indicators when evaluating aircraft manufacturers.

Assess passenger injury outcomes alongside aircraft destruction rates.

Evaluate aircraft size and engine configuration as part of a broader aircraft risk assessment.

Consider operational conditions, particularly weather-related risks.

Investigate aircraft models with consistently favorable historical safety indicators.

Conduct additional technical, financial, and regulatory assessments before making purchasing decisions.

No aircraft should be selected solely on the basis of historical accident statistics.

9. Tools and Technologies

The project uses:

Python – Programming language.

Pandas – Data manipulation and analysis.

NumPy – Numerical operations and data processing.

Matplotlib – Data visualization.

Seaborn – Statistical data visualization.

Jupyter Notebook – Interactive analysis and documentation.

PyCharm – Development environment.

Git and GitHub – Version control and project hosting.
