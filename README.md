Summary - This program takes in a csv of all the Federalist Papers. It takes in this data
          and trains a model off of it using resources from the sklearn module. It is designed
          to predict the authorship of the disputed authorship papers of the Federalist Papers.
          It does this with a high accuracy. 
REQUIREMENTS - Both the modules of pandas and sklearn must be installed and accessible.
Programmer - Kevin Heleen
Input -   The only input that this program takes in is from the "fedPapers85.csv" file. It
          is all of the Federalist Papers, which are then immediately put into a dataframe.
Output -  There is a significant amount of output directly to the notebook. The accuracy of
          the predicition is outputted, along with what the prediction for each of the disputed 
          essays. Most seem to be Madison, with the exception of Hamilton.