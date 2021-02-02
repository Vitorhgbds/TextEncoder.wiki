# Encode

1. Remove the spaces and special characters from the text
   For example:
      The text: "A million dollars isn't cool. You know what's cool? A billion dollars."
      must turn: "AmilliondollarsisntcoolYouknowwhatscoolAbilliondollars"
2. After Step 1, calculate √𝑙𝑒𝑛𝑔𝑡ℎ (in the example case, 54), and you will obtain a number to be used in the next step.

3. According with the result from the previous calculation, organize the string chars into a matrix. In our example, as the result of the calculation √54 
   is a number between 7 and 8, we will use a matrix with 7 rows and 8 columns.

   The text from our example would be organized like this:

   _Amillion_

   _dollarsi_

   _sntcoolY_

   _ouknowwh_

   _atscoolA_

   _billiond_

   _ollars_

4. To encode the message, present the characters of each column with a space between each column texts.
   The encoded message for our example is:
   Adsoabo monutil iltksll llcncla laoooir irowoos oslwln niYhAd

The program is capable of encoding and decoding a message written in a text file.