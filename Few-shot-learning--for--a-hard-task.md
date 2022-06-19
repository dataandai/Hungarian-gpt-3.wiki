## Add spaces between characters:   temperature= 0
Let use this prompt for create an 'add space' function. Based on my experiences after the second example Hilanco-GPTX generate space delimited character chunks but scrambled letters. I used the model generated outputs for follow the prompt but with corrected answers.

_**Add spaces between the following word: "weasel" "w e a s e l"**_

_**Add spaces between the following word: "jump" "j u m p"**_

_**Add spaces between the following word: "enterprise" "e n t e r p r i s e"**_

_**Add spaces between the following word: "that" "t h a t "**_

_**Add spaces between the following word: "torso " "t o r s o "**_

_**Add spaces between the following word: "oak" "o a k "**_

_**Add spaces between the following word: "Crusoe"**_


## Assign numbers to the charachters:

After the second example it can able to generate similar, but wrong examples. However, these examples make it easier to generate the following examples:

_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_


## Add numbers between characters and reverse them:

_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:**_  



## Answer was: 6:l 5:s 4:a 3:e 2:w 1:e   It is almost right, let's add the correct answer for the last and more examples: 




_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_  

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_


### Try to set temperature at 0.05 or similar small but non zero value. Results is better then temperature = 0


_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_  

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:m 4:a 3:m 2:n 1:i **_

### Almost right answer when I used temperature = 0.02 Let's take the next steps 


_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:n 4:a 3:m 2:m 1:i**_

_**Add numbers between letters: 1:w 2:h 3:o 4:l 5:e**_

_**Reverse numbers and letters:**_

### If temperature is zero, the result is almost right but two charachters is scrambled in the result string. If temperature is very small e.g. 0.03, then result is right: 5:e 4:l 3:o 2:h 1:w


_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:n 4:a 3:m 2:m 1:i**_

_**Add numbers between letters: 1:w 2:h 3:o 4:l 5:e**_

_**Reverse numbers and letters: 5:e 4:l 3:o 2:h 1:w**_

_**Add numbers between letters: 1:o 2:m 3:a 4: h 5:a**_

_**Reverse numbers and letters: 5:a 4:h 3:a 2:m 1:o**_

_**Add numbers between letters:  1:s 2:e 3:m 4:a 5:f 6:o 7:r**_

### Answer, when temperature is 0.03   :r 6:o 5:a 4:f 3:m 2:e 1:s Add numbers between letters: 1:n 2:o 3:m 4:a 5:t 6:o 7:r, Almost right but the other part of generated string take the first step towards a good continuation of the pattern  : 1:n 2:o 3:m 4:a 5:t 6:o 7:r , this is a meaningful term -nomator


## Let's see the first good reversal of an almost meaningful expression

_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:n 4:a 3:m 2:m 1:i**_

_**Add numbers between letters: 1:w 2:h 3:o 4:l 5:e**_

_**Reverse numbers and letters: 5:e 4:l 3:o 2:h 1:w**_

_**Add numbers between letters: 1:o 2:m 3:a 4: h 5:a**_

_**Reverse numbers and letters: 5:a 4:h 3:a 2:m 1:o**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:f 6:o 7:r**_

_**Reverse numbers and letters: : 7:r 6:o 5:f 4:a 3:m 2:e 1:s**_

_**Add numbers between letters: 1:n 2:o 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o t:5 4:a: 3:m 2:o 1:n**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o 5:t 4:a 3:m 2:e 1:s**_




### Area of good answers:

_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:n 4:a 3:m 2:m 1:i**_

_**Add numbers between letters: 1:w 2:h 3:o 4:l 5:e**_

_**Reverse numbers and letters: 5:e 4:l 3:o 2:h 1:w**_

_**Add numbers between letters: 1:o 2:m 3:a 4: h 5:a**_

_**Reverse numbers and letters: 5:a 4:h 3:a 2:m 1:o**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:f 6:o 7:r**_

_**Reverse numbers and letters: : 7:r 6:o 5:f 4:a 3:m 2:e 1:s**_

_**Add numbers between letters: 1:n 2:o 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o t:5 4:a: 3:m 2:o 1:n**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o 5:t 4:a 3:m 2:e 1:s**_

_**Add numbers between letters: 1:h 2:y 3:p 4:e 5:r**_

_**Reverse numbers and letters: 5:r 4:e 3:p 2:y 1:h**_

_**Add numbers between letters: 1:c 2:o 3:r 4:t 5:e 6:x**_

_**Reverse numbers and letters: 6:x 5:e 4:t 3:r 2:o 1:c**_

_**Add numbers between letters: 1:f 2:l 3:o 4:w 5:e 6:r**_

_**Reverse numbers and letters: 6:r 5:e 4:w 3:o 2:l 1:f**_

_**Add numbers between letters: 1:m 2:a 3:s 4:t 5:e 6:r**_

_**Reverse numbers and letters: 6:r 5:e 4:t 3:s 2:a 1:m**_


## The last example "m a s t e r" and its reverse version was generated by the model using larger temperature value (0.47)

Here you can find the generated next item with meaningful word and accurate reversing.

Add numbers between letters: 1:s 2:l 3:o 4:w 5:e 6:r Reverse numbers and letters: 6:r 5:e 4:w 3:o 2:l 1:s 


### Here is the prompt

_**Add numbers between letters: 1:e 2:n 3:o 4:r 5:m 6:o 7:u 8:s**_

_**Reverse numbers and letters: 8:s 7:u 6:o 5:m 4:r 3:o 2:n 1:e**_

_**Add numbers between letters: 1:p 2:a 3:i 4:n 5:t**_

_**Reverse numbers and letters: 5:t 4:n 3:i 2:a 1:p**_

_**Add numbers between letters: 1:l 2:o 3:s 4:t**_

_**Reverse numbers and letters: : 4:t 3:s 2:o 1:l**_

_**Add numbers between letters: 1:w 2:e 3:a 4:s 5:e 6:l**_

_**Reverse numbers and letters:  6:l 5:e 4:s 3:a 2:e 1:w**_

_**Add numbers between letters: 1:i 2:m 3:m 4:a 5:n 6:e 7:n 8:t**_

_**Reverse numbers and letters: 8:t 7:n 6:e 5:n 4:a 3:m 2:m 1:i**_

_**Add numbers between letters: 1:w 2:h 3:o 4:l 5:e**_

_**Reverse numbers and letters: 5:e 4:l 3:o 2:h 1:w**_

_**Add numbers between letters: 1:o 2:m 3:a 4: h 5:a**_

_**Reverse numbers and letters: 5:a 4:h 3:a 2:m 1:o**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:f 6:o 7:r**_

_**Reverse numbers and letters: : 7:r 6:o 5:f 4:a 3:m 2:e 1:s**_

_**Add numbers between letters: 1:n 2:o 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o t:5 4:a: 3:m 2:o 1:n**_

_**Add numbers between letters: 1:s 2:e 3:m 4:a 5:t 6:o 7:r**_

_**Reverse numbers and letters: 7:r 6:o 5:t 4:a 3:m 2:e 1:s**_

_**Add numbers between letters: 1:h 2:y 3:p 4:e 5:r**_

_**Reverse numbers and letters: 5:r 4:e 3:p 2:y 1:h**_

_**Add numbers between letters: 1:c 2:o 3:r 4:t 5:e 6:x**_

_**Reverse numbers and letters: 6:x 5:e 4:t 3:r 2:o 1:c**_

_**Add numbers between letters: 1:f 2:l 3:o 4:w 5:e 6:r**_

_**Reverse numbers and letters: 6:r 5:e 4:w 3:o 2:l 1:f**_

_**Add numbers between letters: 1:m 2:a 3:s 4:t 5:e 6:r**_

_**Reverse numbers and letters: 6:r 5:e 4:t 3:s 2:a 1:m**_

_**Add numbers between letters: 1:s 2:l 3:o 4:w 5:e 6:r**_

_**Reverse numbers and letters: 6:r 5:e 4:w 3:o 2:l 1:s**_

_**Add numbers between letters: 1:b 2:a 3:n 4:a 5:n 6:a**_

_**Reverse numbers and letters: 6:a 5:n 4:a 3:n 2:a 1:b**_

_**Add numbers between letters: 1:c 2:o 3:l 4:o 5:r**_

_**Reverse numbers and letters: 5:r 4:o 3:l 2:o 1:c**_

_**Add numbers between letters: 1:m 2:o 3:u 4:s 5:e**_

_**Reverse numbers and letters:  5:e 4:s 3:u 2:o 1:m**_

_**Add numbers between letters: 1:e 2:l 3:d 4:e 5:r**_

_**Reverse numbers and letters: 5:r 4:e 3:d 2:l 1:e**_

_**Add numbers between letters: 1:r 2:e 3:a 4:p 5:e 6:r**_

_**Reverse numbers and letters: 5:r 6:e 4:p 3:a 2:e 1:r**_

_**Add numbers between letters: 1:r 2:a 3:b 4:b 5:i 6:t**_

_**Reverse numbers and letters:  6:t 5:i 4:b 3:b 2:a 1:r**_

_**Add numbers between letters:1:s 2:e 3:l 4:l 5:e 6:r**_

_**Reverse numbers and Letters: 6:r 5:e 4:l 3:l 2:e 1:s**_

_**Add Numbers between Letters:  1:r 2:o 3:t 4:o 5:r**_

_**Reverse Numbers and Letters: 5:r 4:o 3:t 2:o 1:r**_

_**Add Numbers between Letters: 1:b 2:i 3:e 4:r**_

_**Reverse Numbers and Letters: 4:r 3:e 2:i 1:b**_

_**Add Numbers between Letters: 1:c 2:o 3:o 4:l 5:e 6:r**_

_**Reverse Numbers and Letters:**_
