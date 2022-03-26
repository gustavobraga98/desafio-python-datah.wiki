# Description
This class instantiate a poker Hand containing all cards that compose it, and a few methods like formatting in a user-friendly way, or comparing it with another hand

# Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.cards|str|Receives the string representing a Poker Hand (E.g = "AH KH QH JH TH")|

# Methods
## format_cards
### Description
This method returns a string containing the cards at hand formatted in a more "poker-ish" way, with suits in their Respective symbol and converting "T" to 10.
### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|cards|str|receives the string of cards representing a Poker Hand (E.g = "AH KH QH JH TH") and transforms it into a user-friendly way of reading it -> "A♥ K♥ Q♥ J♥ 10♥"|

## sort_hand
### Description
This method will break the string received with the cards at hand and then it will convert all values to an integer format, and sort it in descending order.E.g "AS 5H 6D 8D JS", will create a matrix (2,5)  
|14|5|6|8|11|
|---|---|---|---|---|
|S|H|D|D|D|S|

Containing in the first line all the converted values of cards and in the second line all the suits. Finally it will sort the values of cards descending  
Then:  

|14|11|8|6|5|
|---|---|---|---|---|
|S|H|D|D|D|S|

#### Trivia
It's not important to pair the suits with their respective values, they matter only for knowing if the hand is a Flush, a Straight Flush or a Royal Straight Flush.

### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.sortedCards|List of Lists (Matrix)|Split the self.cards string into two lists, one containing all the cards's values and another with all the cards's suits, finally it sort the values in descending order|

## analyse_hand
### Description
This method is responsible for analysing the hand and attributing it a categorical point  
The points follows the order of power of plays in poker:  
10 - Royal Straight Flush  
9 - Straight Flush  
8 - Four of a Kind  
7 - Full House  
6 - Flush  
5 - Straight  
4 - Three of a Kind  
3 - Two Pair  
2 - Pair  
1 - High Card  

### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.highCard|int|Receives the Highest valued card in the hand|
|self.groupCards|dict|Simplifies the hand cards by grouping them, (E.g =[14, 14, 8, 8, 2] turns into {14: 2, 8:2, 5:1} ) |
|self.points|int|Categorical points cited above in the description of this method. Ranging from 1 to 10|
|self.game|str|String describing which pattern the hand falls into. (E.g = [14, 14, 8, 8, 2] == "two pairs")|

## check_suits
### Description
Method responsible for checking if all suits in a hand are equal or not.
### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.same_suits|Bool|If true it means that all suits in the hand are equal, if False they aren't.|

## compare_with
This function altough long can be simplified as such:  
If the categorial point of hand1 is higher than hand 2 then Hand1 wins, otherwise hand1 loses. And if the categorical point of both hands are equal then the program proceeds to find the right method to define wich hand wins

### Return
|Attributes|Type|Description|
|----------|----|-----------|
|self.result|str|returns "WIN", "LOSS"|
