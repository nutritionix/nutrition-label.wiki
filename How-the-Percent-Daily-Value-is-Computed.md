The formula used is:

> `Attribute Value` / (`Daily Value` * `Calorie Intake` / 2000)

**Notes:**

* `Attribute Value` => this is the value of nutrition like `Cholesterol` or `Sodium`

* If the `FDA Rounding` setting is set to be `true` then `Attribute Value` will be rounded first using the FDA Rule for this attribute (see [FDA Rounding Feature Basis](http://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064932.htm)). If it is set to `false` then the formula will simply use the `Attribute Value`

* `Calorie Intake` has a default value of `2000` but it can be changed using the plugin option `calorieIntake`

* For the `Daily Value`, see the table below ([reference 1](https://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064928.htm) 
, [reference 2](https://github.com/mattsilvllc/Nutritionix-Yii/issues/3511))

Nutrition Attribute | Daily Value
--- | ---
Total Fat (legacy version) | 65
Total Fat (2018 version) | 78
Total Fat (uk version) | 70
Saturated Fat (legacy, 2018, canada and uk version) | 20
Cholesterol (legacy, 2018 and canada version) | 300
Sodium (legacy and canada version) | 2400
Sodium (2018 version) | 2300
Potassium (legacy, 2018 and canada version) | 4700
Total Carbohydrate (legacy and canada version) | 300
Total Carbohydrate (2018 version) | 275
Total Carbohydrate (uk version) | 260
Dietary Fiber (legacy, canada and uk version) | 25
Dietary Fiber (2018 version) | 28
Calcium (legacy and 2018 version) | 1300
Calcium (canada version) | 1100
Iron (legacy and 2018 version) | 18
Iron (canada version) | 14
Vitamin D (legacy and 2018 version) | 20
Added Sugar (legacy and 2018 version) | 50
Sugar (uk version) | 90
Sugar (canada version) | 100
Energy (kj) | 8400
Energy (kCal) | 2000
Protein (uk version) | 50
Salt (uk version) | 6

