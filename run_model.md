The script that runs the random forest model would have these components

1. bring in the presence points and the background points
1. create an initial model to look at variable importance. Dump the least important variables (lowest 25% right now).
1. checking for the number of groups (polygons) and making accuracy assessment decisions based on this (stratify by how many groups?)
1. tune mtry
1. runs a series of models (jack-knife routine), saves out the results. This is external validation. 
1. completes the final model using all presence points.
1. calculates cutoff information, using one or more approaches, saves out the results. 
1. calculates partial plot information for metadata. 
1. saves the final model for possible retrieval later. 