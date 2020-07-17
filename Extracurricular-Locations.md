In the model, every person (for now) may move from their household to either a workplace, or a school daily. In addition, they would also go to one of the pre-assigned extracurricular locations by some probabilities.

Workplaces, health facilities and nursing homes may act as an extracurricular location. IOW, schools are not for extracurricular activities.

Each of these locations are assigned a "number of visitor" which acts as the weight in the gravity calculations. Aside from "inactive" locations, all locations have at least a "number of visitor" of 1:
* Health facilities: Initial idea was number of licensed beds divided by 2, this lead to an overall mean "number of visitor" of ~100 which are overly dominant; optimal number would be division of 30, which lead to overall mean of ~7
* Nursing home: Initial idea was number of residents divided by 2, this lead to an overall mean "number of visitor" of ~20 which are still dominanting; optimal number would be division of 5, which lead to overall mean of ~5
* "Normal" workplace: `ceiling(rpareto(mean=1.1)-1)`. Choice of mean = 1.1 gives stability to the mean of the generated numbers (`mean=1` causes expectation of a Pareto distribution undefined). Overall mean of generated numbers (based on certain seed) was ~7 with max of ~200000.