The formula used is:

> `Attribute Value` / (`Daily Value` * `Calorie Intake` / 2000)

**Notes:**

* `Attribute Value` => this is the value of nutrition like `Cholesterol` or `Sodium`

* If the `FDA Rounding` setting is set to be `true` then `Attribute Value` will be rounded first using the FDA Rule for this attribute (see [FDA Rounding Feature Basis](http://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064932.htm)). If it is set to `false` then the formula will simply use the `Attribute Value`

* `Calorie Intake` has a default value of `2000` but it can be changed using the plugin option `calorieIntake`

* For the `Daily Value`, see the table below ([reference 1](https://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064928.htm) 
, [reference 2](https://github.com/mattsilvllc/Nutritionix-Yii/issues/3511))
, [reference 3](https://www.fda.gov/food/nutrition-facts-label/daily-value-nutrition-and-supplement-facts-labels)

Nutrition Attribute | Legacy DV | 2018 DV | Canada DV | Canada 2018 DV | UK DV
--- | --- | --- | --- | --- | ---
Total Fat | 65 | 78 | 65 | 75 | 70
Saturated Fat | 20 | 20 | 20 | 20 | 20
Cholesterol | 300 | 300 | 300 | 300 | N/A
Sodium | 2400 | 2300 | 2400 | 2300 | N/A
Potassium | 4700 | 4700 | 3500 | 3400 | N/A
Total Carbohydrate | 300 | 275 | 300 | N/A | 260
Dietary Fiber | 25 | 28 | 25 | 28 | N/A
Calcium | 1300 | 1300 | 1100 | 1300 | N/A
Iron | 18 | 18 | 14 | 18 | N/A
Vitamin D | 20 | 20 | 5 | 20 | N/A
Added Sugar | N/A | 50 | N/A | N/A | N/A
Sugar | N/A | N/A | N/A | 100 | 90
Protein | N/A | N/A | N/A | N/A | 50
Salt | N/A | N/A | N/A | N/A | 6
Energy (kCal) | N/A | N/A | N/A | N/A | 2000
Energy (kj) | N/A | N/A | N/A | N/A | 8400