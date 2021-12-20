# Data Preparation

## 1. Relate Data

Establish the potential for joins between two tables based on related fields. 

Does not merge data together to create a new, fixed table. 

During analysis, queries the relevant tables automatically using the contextually-appropriate joins to generate a custom table of data for that analysis.

Maintains the appropriate level of detail, does not lose data, keeps appropriate aggregations, and handles nulls.

### How to relate Player_Info to Club Info?

1. Drag the **Club_Info.csv** to the canvas. When you see the "noodle" between the two tables, drop that table.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/06.png)

2. Select **Club ID** in the field for both related tables.

![](https://github.com/clzmayday/NeverFindMe/blob/main/Image/05.png)

### Task 1: Relate **MatchInfo2020.csv** with **Club_Info.csv**

`asdsa`



**Union Data**

Merge two or more tables of data to form a new, fixed table of data. Used to append (add new rows of) data across the same basic column structure.


**Join Data**

Merge two tables of data based on a join clause and join type to form a new, fixed table of data. Often used to add new columns of data across the same basic row structure.

May cause data loss with some join types if fields are not present in all tables. May cause data duplication if tables are at different levels of detail.



**Check Data**

**Data Preprocessing**