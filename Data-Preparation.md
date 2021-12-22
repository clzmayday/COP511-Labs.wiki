# Data Preparation

## 1. Relate Data

Relationships are a dynamic, flexible way to combine data from multiple tables for analysis. A relationship describes how two tables relate to each other, based on common fields, but does not merge the tables together. When a relationship is created between tables, the tables remain separate, maintaining their individual level of detail and domains.

Think of a relationship as a contract between two tables. When you are building a viz with fields from these tables, Tableau brings in data from these tables using that contract to build a query with the appropriate joins.

Establish the potential for joins between two tables based on related fields. Does not merge data together to create a new, fixed table. During analysis, queries the relevant tables automatically using the contextually-appropriate joins to generate a custom table of data for that analysis.

Maintains the appropriate level of detail, does not lose data, keeps appropriate aggregations, and handles nulls.

### How to relate **Player_Info.csv** to **Club_Info.csv**?

1. Drag the **Club_Info.csv** to the canvas. When you see the "noodle" between the two tables, drop that table.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/06.png)

2. Select **Club ID** in the field for both related tables.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/05.png)

### Task 1: Relate **MatchInfo2020.csv** with **Club_Info.csv**

`Hint: You can add more than one field when building the relationship`

## 2. Join Data

It is often necessary to combine data from multiple places—different tables or even data sources—to perform a desired analysis. Depending on the structure of the data and the needs of the analysis, there are several ways to combine the tables.

Merge two tables of data based on a join clause and join type to form a new, fixed table of data. Often used to add new columns of data across the same basic row structure. May cause data loss with some join types if fields are not present in all tables. May cause data duplication if tables are at different levels of detail.

### How to relate **Player_Stat.csv** to **Player_Info.csv**?

1. Select Open from the menu or double-click the first table to open the join canvas (physical layer).

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/07.png)

2. Double-click or drag another table to the join canvas.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/08.png)

## 3. Union Data

You can union your data to combine two or more tables by appending values (rows) from one table to another. To union your data in the Tableau data source, the tables must have the same basic column structure.






**Check Data**

**Data Preprocessing**