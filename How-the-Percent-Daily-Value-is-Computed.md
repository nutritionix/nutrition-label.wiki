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
Total Fat (legacy and 2018 version) | 65
Total Fat (uk version) | 70
Saturated Fat | 20
Cholesterol | 300
Sodium | 2400
Potassium (legacy version) | 3500
Potassium (2018 version) | 4700
Total Carbohydrate (legacy and 2018 version) | 300
Total Carbohydrate (uk version) | 260
Dietary Fiber | 25
Calcium | 1000
Iron | 18
Vitamin D | 20
Added Sugar | 50
Sugar (legacy and 2018 version) | 100
Sugar (uk 2018 version) | 90
Energy (kj) | 8400
Energy (kCal) | 2000
Protein (uk 2018 version) | 50
Salt (uk 2018 version) | 6

