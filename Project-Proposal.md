Welcome to the Emergency-Department-Volume-and-Capacity wiki!

**Project Name:**
Emergency Department Forecasting and Optimization

**Team Information:**
* Rogelio "Anthony" Tovar
   * Email: rtovar3@angelo.edu
   * Phone Number: 325 725 8308
* Virgil Rogers
   * Email: vrogers4@angelo.edu
   * Phone Number: 817 320 4788

_**Project Repo:**_
https://github.com/tovarrog24/Emergency-Department-Volume-and-Capacity

**Project Description**:
The purpose of this project is to use the "Emergency Department Volume and Capacity" dataset found in data.gov to make groupings and classifications between hospitals in California in hopes of optimizing where resources should be distributed. Though forecasting in this dataset is limited, classification is not, and we hope to be able to predict which hospitals need what resources based on the location, traffic, and temporary classification.

**Dataset:**
Found and in data.gov by Anthony Tovar under the name of "Emergency Department Volume and Capacity," this dataset is in a csv file that has 18 features and 12,849 instances. This dataset contains information on certain hospitals in the state of California. Aside from the names of these hospitals, this dataset also contains information including the following categorical features: county the hospital is in, the system the hospital is under, the ownership of the hospital, the major health-related conditions in the hospital at the time the data was taken. Additionally, the dataset contains numerical features such as: the year the data was observed, the licensed bed size, the total number of emergency department visits, the number of emergency department stations, the location via longitude and latitude, and the visits per station. Finally, the dataset also contains some Boolean-like features like: if the hospital is in a mental health shortage area, if the hospital is in a primary care shortage area, the teaching or non-teaching designation of the hospital, and the urban or rural designation of the hospital.

**Project Details:**
1. Classifying if a hospital is a teaching designation or not based on the location, licensed bed size, and number of emergency department stations.
2. Predicting if a hospital is in a mental health or primary care health shortage area based on location and licensed bed size.
3. Classifying important hospitals in a given county to see where funding should go in the event of an emergency.
4. Predicting the traffic of a hospital based on licensed bed size and location.
5. Predicting which hospitals will need more emergency department stations based on location, traffic, and if the hospital is in a primary health care shortage area or a mental health shortage area.

**References:**
1. https://onlinelibrary.wiley.com/doi/full/10.1111/j.1553-2712.2009.00550.x
2. https://www.ppic.org/wp-content/uploads/CC_808SMCC.pdf
3. https://assets.cureus.com/uploads/original_article/pdf/286344/20240924-306474-lh46i.pdf
4. https://www.sciencedirect.com/science/article/pii/S0196064404013150?casa_token=bhW3KejrT_kAAAAA:xkfAVjDFwUvcgms2wkhTo8Ubfo0_ZPZR9SpEjoDlRHi6wnMlujX2kWGT5iVIc75xWb2Bt2zG1LU