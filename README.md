
# **Hangman**

Hangman is a Python terminal game which runs in the Code Institute terminal on Heroku. 

Link to live site: here

## **How to Play**

This game is based on the classic pen and paper game. Lots of info can be found on [Wikipedia](https://en.wikipedia.org/wiki/Hangman_(game))
 
In this version:
* There are three options of levels to play:
    
      Easy contains words that are 4-6 letters long.
      
      Medium contains words that are 7-9 letters long.
        
      Hard contains words that are 10-14 letters long. 
* Once your difficulty is decided a  word is picked by your opponent (the computer).
* You must try to guess a given word one letter at a time.
* The word is displayed explaining how long the word is and by "_ ": an underscore with a space after to make it easier to read. 
  eg. "The word is a 5 letter word: word "Apple" = " _ _ _ _ _ "
* You have 7 body parts meaning you can only have 6 wrong answers or you will die.
* You can guess as many correct letters as needed 
* There is an option to get a clue - a "hail Mary" when you only have 2 body parts left. You can sacrifice the next body part in order to 
  reveal one letter in the word, but it means you can only answer correctly after that clue as the next wrong answer will kill you. 
* You have the option to play again one the game is over.
  

**User Stories:**

* As a user I can choose different difficulties so I can challenge myself further when I am ready.
* As a user I can see if I have answered correctly/ incorrectly by the visual display as well as the text confirmation.
* As a user I can get a hint if I am near death.
* As a user I can decide whether to read the rules or not.
* As a user I can play again immediately if I win or die.
* As a user I can follow a storyline as I play the game.

## Wireframes:

## Flowchart:

My initial game flowchart is found below. I have added some features and left others for future features as I developed the game.

[Flowchart](https://lucid.app/publicSegments/view/3f857a61-a4ae-4940-b915-0afb5bbec384)
##  **Features**

Existing Features
 - List item

Future Features

* Make it personal - add username
* Create html and css display
* Option to show either available letters or used letters
* Separate out words that have multiple instances of one letter to add into different categories (eg move from hard to medium)
* Add option to guess full word
* Add opening display, win and loose display 

## TECHNOLOGIES USED: 
## **Data Model**
Python

## **Testing**
| Feature|  Expectation | Action |  Result |
|--|--||--|--|
| Rules |  ||  |  |

|--|--|
|  |  |

|--|--|
|  |  |

Bugs


Solved Bugs

1. program was printing/returning multiple words (the ones that had 4 letters etc and Then the last one.) Properly indented te print statement to fix. 

1. variables needed to be changed to global to access and word in play needed to be changed to capitals to recognise a correct ans


1. After guessing a letter you could add in a number or symbol and get the message that you already used that letter instead of knowing it was not a letter. I added a condition to make sure it was alpha and that it was not in available letters
 
1. choose_valid_word was messed up because I had and statements instead of or. Fixed the min and max of each length word also word area is not being completed immediately.

1. word_area delay in printing - moved order in start_game around so word area would update before being

1. adding for loops to all functions with input - welcome, get_clue and end_message and choose_level??? with input to ensure they loop until they get a valid ans

1. unnumbered bug that was fixed during a big clean up - my \ neaded to be \\ in order to not break the lines in graphics.

 figuring out how to connect the words inside the base of the display was lengthy!

 if you input the and invalid y/n at rules a 2nd time it 

Remaining bugs

 - List item

Validator testing

 - List item

## **Deployment**

 - List item

## **Credits**

> Code Institute: The deployment terminal 


Using this as a base - this is how I got the list of words file and how to access words without spaces, hyphens and I added the minimum length.
Using sets and random choice of word. 

https://www.randomlists.com/data/words.json - actual random word list 


https://www.entechin.com/python-check-if-character-is-letter-in-string/#:~:text=using%20isalpha()%20method%20to,a%20letter%20otherwise%20returns%20false. - check if letter is valid

https://stackoverflow.com/questions/58960689/is-there-an-already-made-alphabet-list-in-python
printing out the aplhabet as available letters at first

https://stackoverflow.com/questions/58820927/how-to-use-sort-for-set-values-in-python converting the available letters into a more readable structure

if not use:
https://stackoverflow.com/questions/10406130/check-if-something-is-not-in-a-list-in-python

itterable code for replacing - with correct letter. I was stuck before this as I has not realised you needed to convert into itterable forms! (list and enumerate)
https://github.com/Ryan-Martin22/hangman-2022/blob/main/run.py 
https://stackoverflow.com/questions/41608600/enumerate-object-at-0x7f0211ea2360
https://realpython.com/python-enumerate/

my single \ in original drawing was causing loads of errors as well as finally breaking the picture - here I found I needed to change them to \\
https://cplusplus.com/forum/beginner/100126/

credit
https://thispointer.com/python-how-to-remove-characters-from-a-string-by-index/ getting the index of the guess letter and removing it from a str.
https://www.programiz.com/python-programming/methods/string/index finding the index of the guess 

## RESOURCES USED:

* Stack Overflow
* Google
* W3 Schools
* Mdn web docs
* Youtube
* Lucid - flowcharts

* Devtools
* Flex froggy
* Grid Garden
* Unicorn revealer.
---

***

***
