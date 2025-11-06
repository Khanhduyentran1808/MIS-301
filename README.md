**1. Data overview**

The dataset used in this analysis is named “Cost_of_Living” and contains 201 rows and 5 columns. It provides information about cost of living, including demographic factors such as country, year, average monthly income, cost of living, region. Two additional columns: average_monthly_income and region, represent each country’s economic condition and geographical classification.

 **2.Data Cleaning**

 Two additional columns — Average Monthly Income and Region — were added to enrich the dataset and allow for deeper regional and economic comparisons.
In the column Region, some values were missing. Using logical classification, I filled in the missing values based on each country’s continent (e.g., Canada → North America, Germany → Europe).
→ Reason: Completing missing region data ensures accuracy and enables regional-level analysis without bias or loss of information.
I reviewed the dataset for duplicate records and found none, confirming data uniqueness and integrity.

**3. Descriptive Analytics**

****Insight 1:** Comparison between Cost of Living and Average Monthly Income**

<img width="872" height="466" alt="image" src="https://github.com/user-attachments/assets/f8e0a26a-52ee-4552-9d13-48044f7fcec0" />




**Description:**
The first chart compares the total cost of living and the average monthly income across various countries such as Australia, Brazil, Canada, France, Germany, Japan, India, Mexico, Russia, South Africa, and the United States.

**Analysis:**
Australia and the United States show both high income and high cost of living, indicating developed economies where higher income compensates for higher expenses.
India and Brazil have low costs of living and lower incomes, reflecting developing economies with lower purchasing power.
European countries such as France and Germany maintain a balance between income and living cost, suggesting relatively stable living standards.
Interestingly, Canada’s average monthly income is slightly lower than its cost of living, implying potential affordability challenges.

**Insight:**
→ Countries with higher income levels also tend to have higher costs of living, demonstrating a positive correlation between the two variables.
→ However, disparities like in Canada or Brazil show that income growth doesn’t always keep pace with living expenses, which can affect quality of life.

****Insight 2:** Total Cost of Living by Country**
<img width="888" height="452" alt="image" src="https://github.com/user-attachments/assets/eea1297a-7dff-4a95-a03a-e5c97517cb74" />




**Description:**
The second chart displays the total sum of cost of living for all countries in the dataset.

**Analysis:**
Australia has the highest total cost of living, followed by the United States and France.
Russia, India, and Brazil record the lowest total costs, suggesting lower overall living expenses.
The significant gap between the top and bottom countries highlights differences in economic development and living standards.

**Insight:**
→ The cost of living varies widely across countries, indicating that geographical and economic factors strongly influence daily expenses.
→ These findings can guide decisions for relocation, investment, or salary adjustment policies across global branches.
