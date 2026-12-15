# Local-HTR
Testing possible local HTR solutions on Non GPU device. like a regular CPU laptop


--> I was curious to know if bad handwriting of mine or others can be read well enough using modern tools.

Goal was to aim for something light enough to work on edge devices yet efficent and reliable.

--> I worked with exclusion, searching possible candidates out there and trying them one by one and scoring them 
with standard test and against 3 test notebook handwritten images of mine.

The summary is attached to save you the time and effort waste and probably the tokens as well.

but to summarize. vision models like qwen, or baidu or gemma or LFM can read your handwritten scrap, but 
and the bigger the size of the model the less its likely to make mistakes. best I got was 90% score using qwen 4B and 2B

the difference between them was small but yet 4B was slightly better. 

quantization didnt matter the Q4 actually worked better than the Q8 which is strange. 


--> so bottom line if your handwriting is good and if your spelling is relatively good, and your photo is good, you can achive 90+% accuracy. but since most of us arent you can expect an accuracy of 70-95% depending on many factors like photo quality, and your handwriting quality and spelling. 

fine tunning for your own shtyy handwriting though might increase the accuracy issue, but I didn't test this so far (needs more tokens xD).

Good luck bruh :) 
Fine tuning f
