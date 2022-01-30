Welcome to the lotto wiki!

# Design
## Work Flow
1. Layout & Component Design
2. Database Design
3. Funtion Design
---
## Component
![Image](https://github.com/wendyisdream/lotto/blob/main/design/component.png "Component")
---
## Database
Calculate how many times the number is included in winning number.  
Represent it as arrary   
+ winningNumTimes[45] 
  - Description : How many times each number is represented. 
  - Defined File : App.vue
+ winningNumList[30] 
  - Description : DB for winning  number list per each weeek.
  - Defined File  : App.vue
+ weeks 
  - Description : weeks ...
  - Defined File : App.vue
---
## Function
+ getWinningNumber(weeks) --> App.vue
  - weeks : how many weeks 
+ calculateSummary
+ setWeeks --> LottoInput 

