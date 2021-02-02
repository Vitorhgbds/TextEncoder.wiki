1. Count the number of words in encoded phrase, this is the number of columns needed to remount the encoded matrix.

   for example the phrase is "Adsoabo monutil iltksll llcncla laoooir irowoos oslwln niYhAd" and has 8 columns because is 8 words.

2. Count the length of the first word in sentence, this is the number of rows needed in the next step.

   for example "Adsoabo" has 7 letters, so the matrix has 7 rows.

3. Remove all spaces and special characters in the sentence.

   the example phrase must turn "AdsoabomonutililtksllllcnclalaoooirirowoososlwlnniYhAd".

4. Maybe the last row Will have empty spaces, to avoid that we need calculate (rows * columns - sentence length). The result is the number of empty spaces has that last row.

   Example: 7 * 8 = 56 spaces in matrix, but the length of the sentence is 54. So is 56 - 54 = 2 last spaces need to be avoided.

5. To remount the encoded matrix we need fill each column with sentence in order.
   
   Like this:

      _Amillion_

      _dollarsi_

      _sntcoolY_

      _ouknowwh_

      _atscoolA_

      _billiond_

      _ollars_

6. Writing the solution is easy, you only need to read the matrix in the left to right and up to down.
   example of the decoded phrase: "AmilliondollarsisntcoolYouknowwhatscoolAbilliondollars"