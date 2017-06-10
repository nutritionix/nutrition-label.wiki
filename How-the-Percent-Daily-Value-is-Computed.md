The formula used is:

> `Attribute Value` / (`Daily Value` * `Calorie Intake` / 2000)

**Notes:**

* `Attribute Value` => this is the value of nutrition like `Cholesterol` or `Sodium`

* If the `FDA Rounding` setting is set to be `true` then `Attribute Value` will be rounded first using the FDA Rule for this attribute (see [FDA Rounding Feature Basis](http://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064932.htm)). If it is set to `false` then the formula will simply use the `Attribute Value`

* `Calorie Intake` has a default value of `2000` but it can be changed using the plugin option `calorieIntake`

* For the `Daily Value`, see the table below ([reference](https://www.fda.gov/Food/GuidanceRegulation/GuidanceDocumentsRegulatoryInformation/LabelingNutrition/ucm064928.htm))

Nutrition Attribute | Daily Value
--- | ---
Total Fat | 65
Saturated Fat | 20
Cholesterol | 300
Sodium | 2400
Potassium | 3500
Total Carbohydrate | 300
Dietary Fiber | 25
Calcium | 1000
Iron | 18
Vitamin D | 400
Added Sugar | 50


