# Blood glucose
Your blood glucose (blood sugar) level has stark effects on your health. The main threat of hypoglycemia is loss of brain function, while hyperglycemia causes extreme dehydration.

Blood glucose is clamped to a range between 0.0 and 50.0 mmol/l (900 mg/dl).

## Moodles
| Moodle | Description | Blood glucose |
| ------ | ----------- | ------------- |
| **Hyperosmolar hyperglycemic state** | Syrup running through your veins, you're drying out from the inside... | ≥ 40.0 mmol/l |
| **Severe hyperglycemia** | Your blood sugar is way too high. Quickly becoming dehydrated. Take plenty of insulin and watch for ketones. | ≥ 24.0 mmol/l |
| **High blood sugar** | Thirstier than normal. Correct your blood glucose with insulin. | ≥ 16.7 mmol/l |
| **Going high** | Your blood glucose is over target. Correct with some insulin. | ≥ 10.0 mmol/l |
| **Going low** | Your blood sugar is way too high. Quickly becoming dehydrated. Take plenty of insulin and watch for ketones. | ≤ 3.9 mmol/l |
| **Low blood sugar** | Weak, shaky, and sweaty. Avoid insulin and eat something sweet to increase your blood glucose. | ≤ 2.5 mmol/l |
| **Severe hypoglycemia** | Can't think... Burning up... In urgent need of sugar or glucagon. | ≤ 1.9 mmol/l |
| **Diabetic coma** | Neurons non-functional due to a lack of glucose. If you don't recover soon, organs will start failing. | ≤ 0.8 mmol/l |

## Hypoglycemia
Effects of hypoglycemia, or low blood sugar, begin below 4.0 mmol/l (72 mg/dl). The effects scale based on how many "points" (1.0 mmol/l or 18 mg/dl) the player is below this threshold.
- Adrenaline is raised by 50 for every point below at a rate of 10/s.
- Energy is decreased by 0.035/s for every point below. (This is affected by the "Sleep cycle speed" setting.)
- The player will wake up if their blood sugar is below 3.0 mmol/l (54 mg/dl) while asleep, unless their energy is below 20.
- Arm limbs become weaker (divided by 1 + the number of points below).
- Permanent mood is decreased by 0.02/s for every point below.
- Temporary mood is reduced by 5 for every point below.
- Consciousness is capped to `12.5 + 21.875 * bloodSugar`, which will cap it to 30 and immobilize the player at 0.8 mmol/l (~14 mg/dl).
- Below 0.6 mmol/l (~11 mg/dl), consciousness decreases at a rate of 1/s and brain health decreases at 0.2/s.
- Below 0.25 mmol/l, fibrillation begins and is forced to progress until reaching 0 or 100.

## Hyperglycemia
Effects of hyperglycemia, or high blood sugar, begin above 10.0 mmol/l (180 mg/dl). The effects scale based on how many "points" (1.0 mmol/l or 18 mg/dl) the player is above this threshold.

- Hydration is reduced by 0.2 times the base thirst rate for every point above. This means you will get thirsty twice as fast at 15.0 mmol/l (270 mg/dl), three times as fast at 20 mmol/l (360 mg/dl), and so on.
- Saturation is reduced by 0.035 times the base hunger rate for every point above.
- Blood viscosity is raised by 1 for every point above 20 mmol/l (360 mg/dl) at a rate of 0.1/s.
- The rate at which limbs heal is reduced by 0.025 for every point above, meaning they will heal half as quickly at 30.0 mmol/l (540 mg/dl) and won't heal at all at the maximum of 50.0 mmol/l (900 mg/dl).

## Affected by
Glucose rises naturally at a rate of 0.03 mmol/l (0.54 mg/dl) per second. Eating carbohydrates will raise it further, while insulin lowers it.

Changes to blood glucose don't occur immediately, but over time according to the [effect curves](Effect-curves).

### Pancreas
The body's pancreas should act to try to normalize blood glucose. Every 30 seconds, if blood glucose is out of range, it will apply a "push" with either insulin or glucagon to push it back to a normal level:
- If above 5.6 mmol/l (~101 mg/dl), enough insulin is applied to reach halfway to 4.0 mmol/l (72 mg/dl).
- If below 4.4 mmol/l (~79 mg/dl), enough glucagon is applied to reach halfway to 6.0 mmol/l (108 mg/dl).
However, the experiment is diabetic and the effect of the pancreas is reduced to 5% of this. (This is affected by the "Pancreatic function" setting.)
Insulin given by the pancreas helps to avoid [ketones](Ketones) and is affected by insulin sensitivity.