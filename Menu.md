## Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.dealer|Class|Calls the Dealer Class that will be responsible for playing the game|
|self.option|int|Set to None initially, it's responsible for getting the input from the user|

# Returns: None
 
# Methods

## clean_screen:
### Description:
This function as its name stands for, its responsible for cleaning the screen it works for Unix, Windows and MAC, and it even has an urgency mode if the command does not work.

### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|success|int|it's 0 if the command was executed succesfully, else is different than 0|

### Returns: None

## dealer_draws:
### Description:
This function will generate two sets of hands whithout repeating the cards and then it will compare it.
### Attributes:
|Attributes|Type|Description|
|----------|----|-----------|
|self.hand1|string|It's a string representing a hand in Poker. E.g: "2S 4H 5D 5S 7C"|
|self.hand2|string|It's a string representing a hand in Poker. E.g: "2S 4H 5D 5S 7C"|

## manually_play
### Description:
This function ables the user to input two hands manually and then proceeds to compare them
### Attributes:
|Attributes|Type|Description|
|----------|----|-----------|
|self.hand1|str|Receives the input from the user in the string format. E.g:"2S 4H 5D 5S 7C"|
|self.hand2|str|Receives the input from the user in the string format. E.g:"2S 4H 5D 5S 7C"|

## run_tests
### Description:
This function enables the user to store all wanted hands in a file called "tests.txt" and then the program will output all hands given and check if the result was correct. Hence, Two options are available. 
1.Displays a user-friendly interface comparing the hands
2.Displays only if the result given by the program was correct or not
### Attributes
|Attributes|Type|Description|
|----------|----|-----------|
|self.option|int|Receives the input from the user (option1 or option2)|
|verbose|Bool|If true it will display a user-friendly interface, if False it will only display the result of the tests.|
|tests|File(.txt)|It's a file that contain all the hands of poker to be tested|
|sample|List|receives one line (str) from tests.txt and breaks it into a list [hand1,hand2,result]|
|self.hand1|str|It's a string representing a hand in Poker. E.g: "2S 4H 5D 5S 7C"|
|self.hand2|str|It's a string representing a hand in Poker. E.g: "2S 4H 5D 5S 7C"|
|self.trueResult|str|Either a "WIN" or a "LOSE", it's the true result comparing the hands|
|self.result|str|Either a "WIN" or a "LOSE". It's the result that the program found.|

## display_menu:
### Description:
This function is the main entry of the program, it will show the user options to choose

### Attributes:
|Attributes|Type|Description|
|----------|----|-----------|
|self.option|int|Receives the input from the user (1,2,3 or 4)|