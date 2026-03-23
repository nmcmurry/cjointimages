#######################################################################################
##### Sample code for implementing a conjoint experiment with images in SurveyCTO #####
#######################################################################################

This file contains the following:
* conjoint_sample.xls: the SurveyCTO program
* voting_game_permutations.csv: A file containing all possible attribute orderings
* JPEG files with images for each conjoint attribute option

In this example, there are 5 binary attributes, 5 rounds, and 2 choices per round. The order of the attributes is randomized
between respondents. There are no restrictions on attribute combinations, other than that two profiles in a given choice task
cannot be exactly the same.

The basic logic is as follows:

1.	Draw one of 120 possible attribute orders (line 14)
2.	Pull the selected attribute order from a separate csv file called “voting_game_permutations.csv” (line 16)
3.	Pull the order for each attribute based on the selected permutation (lines 17-21)
4.	Draw 1 or 0 for each attribute for each candidate (lines 24-33)
5.	Record whether candidates A and B have the same attributes (lines 34-40)
6.	If the candidates are the same on all 5 attributes, redraw until you get a draw where this is not the case. Repeat step 4 until there are 5 unique draws (draws where candidates A and B are NOT identical). (line 23)
7.	Start loop for each round (line 45)
8.	Record values for each attribute for each candidate (lines 48-57)
9.	Build the candidates display. Each block starting on line 60 refers to an attribute order. So everything labeled a1 (i.e. rd_a1_gift) refers to the first attribute. If the order of “gift” is 1, the gift attribute is relevant for that block. If the order of “promises” is 1, the promises attribute is relevant for that block, etc etc. Then for each attribute, every combo of 0 and 1 for candidates A and B is listed, and filtered based on the draw for that attribute for that round. For example, line 61 (rd_a1_gift_1_1) represents the first row of the candidate profile where the “gift” attribute takes a 1 for both candidates AND the gift attribute is the first attribute. This will pull up 2 “yes” images in next to each other in the first row of the candidate profile. “Compact-2” in the appearance column indicates that the question should appear as a table. The image file names (in this case, “gift_yes.jpg” and “gift_yes.jpg”) are referenced in the Choices sheet under the list name “gift_1_1.”
10.	Step 9 repeats for each attribute.
11.	Ask the respondent which candidate they would select (line 190).
12.	Steps 9-11 repeat for each round (5 times).
