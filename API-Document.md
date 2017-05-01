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
### HashTable class
**HashTable::HashTable (int s)**

HashTable constructor input s is the size of the array set s to be size initialize array of lists of WordEntry
***************************************************************
**int HashTable::computeHash(string s)**

computeHash return an integer based on the input string used for index into the array in hash table be sure to use the size of the array to  ensure array index doesn't go out of bounds
***************************************************************
**void HashTable::put(string s, int score)**

put input: string word and int score to be inserted First, look to see if word already exists in hash table if so, addNewAppearence with the score to the WordEntry if not, create a new Entry and push it on the list at the appropriate array index
***************************************************************
**double HashTable::getAverage(string s)**

getAverage input: string word  output: the result of a call to getAverage() from the WordEntry Must first find the WordEntry in the hash table then return the average If not found, return the value 2.0 (neutral result)
***************************************************************
**bool HashTable::contains(string s)**

contains input: string word output: true if word is in the hash table false if word is not in the hash table
***************************************************************


 