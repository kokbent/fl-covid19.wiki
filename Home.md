Welcome to the fl-covid19 wiki!

This wiki provides some details about some of the parameters involved in creating simulated population of Florida.

## Number of workers
* Nursing home: `nh$WORKER <- ceiling(nh$POP / 6)`
* School: `sch$WORKER <- ceiling(sch$STUDENT / 7)`
* Health facility: 8 per licensed beds
* "Normal" Workplace: 
  - (with NAICS) Probability distribution of workers is a Generalized Pareto Distribution with parameters determined using MLE of national data of the particular NAICS
  - (without NAICS) Probability distribution of workers is a Generalized Pareto Distribution with parameters determined using MLE of national data of all workplaces regardless of NAICS

## Gravity Model
The 'Gravity Model' is extensively used in generating links, between people and locations, and locations and locations. The core idea of the gravity model is that chances of each possible linkage (e.g. chances of `pers` A assigned to `loc` 1, 2, ...) are correlated to `weight / (distance * distance)`. `weight` is generally based on the "capacity" of a certain location, `distance` is the Haversine distance between the objects.
* Worker to Workplace: `weight` is the designated number of employees of the workplace. Choose one from at least 1000 nearest workplaces. Capacity concept is used here, i.e. when a worker is assigned to a workplace, the workplace's weight is reduced by one; hence the workplace becomes less and less "competitive" when more workers are assigned to it. When its weight hits zero, the workplace is no longer a candidate in the following iterations.
* Students to Schools: No `weight` for schools, except for colleges/universities which are hand determined by recently enrolled students found in the internet. Choose one from at least 50 nearest. No capacity concept.
* Households to Health Facilities: `weight` is number of licensed beds. Choose one from three nearest. No capacity concept.
* Households to households network: `weight` is pre-determined number of edges associated with a household (`rpois(hh_size)`). Capacity concept introduced. Choose `capacity` number of households from at least 1000 nearest or maximum possible when available choices less than 1000.
* Extracurricular activities: `weight` is pre-determined number of visitors (see extracurricular). No capacity concept. Choose 6 from nearest 1000. Discard any clashes with the person's workplace/nursing home, or discard the last in 6 chosen.

## Extracurricular
(TO BE WRITTEN)