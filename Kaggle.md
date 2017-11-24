This wiki is where I will be posting the notes and comments on the Kaggle problems I try and solve.  
I started with Digit Recognizer problem.  

[[https://www.kaggle.com/c/digit-recognizer]]		
This is an introductory Kaggle problem.		  
I solved it using the below kernel.		
[https://www.kaggle.com/archaeocharlie/a-beginner-s-approach-to-classification]		 
The accuracy obtained without any changes to the features/pixels of images was 10%.		  
When the pixels are converted to contain either 0 or 1, the accuracy was 88%.		 
On test data, the accuracy score was 93%.	 
I found this in one of the kernel comments:		
The grey scale image has each of its 28x28 pixels taking on values in the range 0-255, while the binary image pixels take values of either 0 or 1. This reduces the complexity of the training set considerably and makes it easier to fit a model to the data. That is what I believe. I'm totally new to machine learning.  
Since the data from Kaggle contains 60000 rows which can be time taking if taken entirely, I took the first 5000 rows.  
The kernel was really helpful in getting started with this problem.  
Thanks to the author.  

24/11/2017:     
Logistic Regression gave an accuracy of 79% before scaling the pixels.  		
After scaling, it was 86%. But on test data, it was 79% accurate.  

The below plot shows the accuracy of different classification algorithms.  
![Image](https://github.com/theimgclist/PracticeGround/blob/master/Kaggle/DigitRecognizer/Data/digit.png)  
Looks like KNeighbors is the winner.


