### WordEntry class
**WordEntry::WordEntry(string text, int score)**

input: the string text (word) and the intial score the word should be assigned to 
**note that numAppearances should be set to 1 here
***************************************************************
**void WordEntry::addNewAppearance(int s)**

input integer that is a new score for a word that is already in the hash table function should increase total score by s also should increase numAppearances
***************************************************************
**string WordEntry::getWord()**

getWord this accessor function is needed particularly in the HashTable code to get the word to be used for the hash value simple accessor function  
***************************************************************
**double WordEntry::getAverage()**

getAverage returns the average score of the word based on totalScore and numAppearances note that typecasting -- turning one of the integers to a double will be necessary to avoid integer division
***************************************************************

 