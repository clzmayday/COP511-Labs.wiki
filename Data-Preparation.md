
***
# Data Preparation

## 1. Relate Data

Relationships are a dynamic, flexible way to combine data from multiple tables for analysis. A relationship describes how two tables relate to each other, based on common fields, but does not merge the tables together. When a relationship is created between tables, the tables remain separate, maintaining their individual level of detail and domains.

Think of a relationship as a contract between two tables. When you are building a viz with fields from these tables, Tableau brings in data from these tables using that contract to build a query with the appropriate joins.

Establish the potential for joins between two tables based on related fields. Does not merge data together to create a new, fixed table. During analysis, queries the relevant tables automatically using the contextually-appropriate joins to generate a custom table of data for that analysis.

Maintains the appropriate level of detail, does not lose data, keeps appropriate aggregations, and handles nulls.

***

**Performance Option**

**Cardinality options**

Select Many if the field values aren't unique, or you don't know. Tableau will aggregate the relevant data before forming joins during analysis.

Select One if field values are unique. During analysis, the relevant data will be joined before aggregation.

Setting this option correctly optimizes queries in the workbook when the field values in the relationship are unique. However, selecting One when field values aren’t unique can result in duplicate aggregate values being shown in the view.

**Referential Integrity options**

Referential Integrity settings determine the type of join used to get the dimension values for a measure during analysis.

Select Some Records Match if some values in the field don't have a match in the other table, or you don't know. During analysis, Tableau uses outer joins to get dimensions values for a measure. All measure values will be shown in the view, even unmatched measures.

Select All Records Match if values in the field are guaranteed to have a match in the other table. This setting generates fewer and simpler joins during analysis and optimizes queries. You might see inconsistent results during analysis (unmatched values removed or missing in view) if there are unmatched values in this table.

***

**Example:** How to relate **Player_Info** to **Club_Info**? `Read and follow the steps in Tableau`

1. Drag the **Club_Info.csv** to the canvas. When you see the "noodle" between the two tables, drop that table.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/06.png)

2. Select **Club** for **Player_Info** and **Name** for **Club_Info** in the field for both related tables.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/05.png)

***

**Task 1**: Relate **MatchInfo2020** with **Club_Info** and consider **Home Club** as the relationip connection.

**Question 1**: In Task 1, what is the cardinality options for both tables?

***

## 2. Join Data

It is often necessary to combine data from multiple places—different tables or even data sources—to perform a desired analysis. Depending on the structure of the data and the needs of the analysis, there are several ways to combine the tables.

Merge two tables of data based on a join clause and join type to form a new, fixed table of data. Often used to add new columns of data across the same basic row structure. May cause data loss with some join types if fields are not present in all tables. May cause data duplication if tables are at different levels of detail.

***

**Join Type**

1. Inner - When you use an inner join to combine tables, the result is a table that contains values that have matches in both tables. When a value doesn't match across both tables, it is dropped entirely.

2. Left - When you use a left join to combine tables, the result is a table that contains all values from the left table and corresponding matches from the right table. When a value in the left table doesn't have a corresponding match in the right table, you see a null value in the data grid.

3. Right - When you use a right join to combine tables, the result is a table that contains all values from the right table and corresponding matches from the left table. When a value in the right table doesn't have a corresponding match in the left table, you see a null value in the data grid.

4. Full Outer - When you use a full outer join to combine tables, the result is a table that contains all values from both tables. When a value from either table doesn't have a match with the other table, you see a null value in the data grid.

***

**Example:** How to join **Player_Stat** to **Player_Info**? `Read and follow the steps in Tableau`

1. Select Open from the menu or double-click the first table to open the join canvas (physical layer).

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/07.png)

2. Double-click or drag another table to the join canvas.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/08.png)

3. Check **Join Type** is **Inner** and **Join Clause** is **Name**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/09.png)

***

**Task 2:** Join the **Club_Stat** to **Club_Info**

**Task 3:** Join the **Match_Info2020** to **Match_Stat2020**

**Question 2:**  Considering the two tables in the image below, Draw four tables after the **Left Join, Right Join, Inner Join, and Outer Join**. Compare and describe the results when using the different joins. 

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/12.png)

***

## 3. Union Data

You can union your data to combine two or more tables by appending values (rows) from one table to another. To union your data in the Tableau data source, the tables must have the same basic column structure.

When field names in the union do not match, fields in the union contain null values. You can merge the non-matching fields into a single field using the merge option to remove the null values. When you use the merge option, the original fields are replaced by a new field that displays the first non-null value for each row in the non-matching fields.
***

**Example:** How to union **Match_Info2020** to **Match_Info2021**? `Read and follow the steps in Tableau`

1. Select Open from the menu or double-click the **Match_Info2020.csv** to open the join canvas (physical layer).

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/10.png)

2. Drag **Match_Info2021** below to the **Match_Info2021*. 

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/11.png)

3. Select the **Match ID** if the field is not matched

***

**Task 4:** Union **Match_Stat2020** to **Match_Stat2021**

**Question 3:** Considering two tables in the image below, draw the table after the **union**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/13.png)

***

## 4. Data Preprocessing

**Merge Mismatched Fields**

When field names in the union do not match, fields in the union contain null values. You can merge the non-matching fields into a single field using the merge option to remove the null values. When you use the merge option, the original fields are replaced by a new field that displays the first non-null value for each row in the non-matching fields.

***

**Example:** How to merge the fields? `Read steps only`

1. Select two or more columns in the data grid or field list (Using **Ctrl** key)

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/15.png)

2. Click the drop-down arrow, and then select **Merge mismatched fields**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/16.png)

***

**Question 4:** I made a mistake on a field name in these tables and caused fields are mismatched. Check the tables and tell which fields are mismatched?

**Task 5:** Merge the fields which are mismatched

***

**Clean Fields**

After joining data, there are some fields that might be meaningless or duplicated. These fields can be hidden for avoiding confusion.

***

**Example:** How to hide **Name (Player_Stat)** field? `Read and follow the steps in Tableau`

1. Click the drop-down arrow of the selected field in the data grid or field list, and then select **Hide**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/17.png)

***

**Question 5:** Check all tables, write which fields need to be hidden?

**Task 6:** Hide these fields

***

**Pivot Data**

Sometimes, analyzing data that is stored in a crosstab format can be difficult in Tableau. When working with Microsoft Excel, text file, Google Sheets, and .pdf data sources, you can pivot your data from crosstab format into the columnar format.

***

**Example:** How to pivot the data? `Read the steps only`

1. Select two or more columns in the data grid or field list (Using **Ctrl** key)

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/15.png)

2. Click the drop-down arrow, and then select **Pivot**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/16.png)

3. The screen will have two more fields called **Pivot Field Names** and **Pivot Field Values** and look like below

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/18.png)

***

**Question 6:** Read the **Match** Data, Which choice is most suitable to pivot and write the reason.
1) Match ID, Round Number, Time
2) Home Club, Away Club
3) Home Yellow, Away Yellow, Home Red, Away Red
4) Home Goal, Home Shot

**Task 7:** Pivot **Home Club** and **Away Club** and renamed the Pivot Field Names as **Home/Away** and Pivot Field Values as **Club Name**.

`Hint: Re-consider the relation fields`

***

**Split Data**

If you have string fields in your data that contain multiple units of information, for example, the first and last name of a customer, it might be easier to analyze the data if you split the values in that field into separate fields. You can use split or custom split options in Tableau to separate the values based on a separator or a repeated pattern of values present in each row of the field. 

***

**Example:** How to split the **Player Name** `Read and follow the steps in Tableau`

1. Open a **Worksheet**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/19.png)

2. Right-click the **Name** in *Player_Info* folder 

3. Select **Transoform** and then select **Split**

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/20.png) 

4. Rename the generated field **Name - Split 1** to **First Name** and **Name - Split 2** to **Last Name** by right-clicking the field button

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/22.png) 

5. (If the split is not correctly working) Use *Custom Split* to split the data

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/21.png) 

***

**Question 7:** Considering splitting the **Position** data in **Player_Info**, What is the output when splitting the data in the image below?

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/23.png) 

***

**Data Types**

All fields in a data source have a data type. The data type reflects the kind of information stored in that field, for example, integers (410), dates (1/23/2015) and strings (“Wisconsin”). The data type of a field is identified in the Data pane by one of the icons shown below.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/14.png)

You can change the data type for a field either on the Data Source page or in the Data pane.

***

**Field Roles**

When you connect to a new data source, Tableau assigns each field in the data source as a dimension or measure in the Data pane, depending on the type of data the field contains. 

* **Dimensions** contain qualitative values (such as names, dates, or geographical data). You can use dimensions to categorize, segment, and reveal the details in your data. Dimensions affect the level of detail in the view
* **Measures** contain numeric, quantitative values that you can measure. Measures can be aggregated. When you drag a measure into the view, Tableau applies an aggregation to that measure (by default)

Tableau represents data differently in the view depending on whether the field is discrete (blue), or continuous (green). Continuous and discrete are mathematical terms. 

* **Continuous** means "forming an unbroken whole, without interruption"
* **Discrete** means "individually separate and distinct"

You can change the field roles for a field either on the Data Source page or in the Data pane.

***

**Question 8:** Look at all data, write the field's data type and role

1. Name in Player_Info
2. City in Club_Info
3. Time in Match_Info
4. Nationality in Player_Info
5. Round Number in Match_Info
6. Stadium in Club_Info
7. Perc Passes Completed in Player_Info
8. Goal Difference in Club_Info

***


**Calculations Field**

**Groups**

**Sets**

**Bins**

**Parameters**







