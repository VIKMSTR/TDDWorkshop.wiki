## **Can we use TDD in embedded and low-level programming - like in C ?**
"Test driven development for embedded C (Pragmatic programmers)" by James W. Grenning 
Embedded C community is small - easy to find somebody who is already doing this. 

## **Is it possible to do TDD in assembler?**
All you need is the testing library - there is even one for ČOBOL. !
"Test Driven Development: By Example" by Beck Kent 
Basically IF there is test library - you can test in ANY language. And IF NOT, it is not that difficult to write test library by yourself. Some people don't even use them. All you probably need is something that runs your code and compares input and output. That's it. 

## **TDD in html**
One word - HTMLUnit.

[Lecture 1A Structure and Interpretation](https://www.youtube.com/watch?v=2Op3QLzMgSY)

## **What If I can't describe the expected value easily ? (like export to PDF)**
Try to find a step in between, where is possibility to have a testable expected value.
In this example - export to Markdown -> PDF . check the output in PDF and trust the output from markdown to pdf.
It is not perfect, but then you have covered SOME of the functionality.

## **When is TDD not effective ?**
TDD is almost always helpful. You need to discuss if the benefit is worth the investment. But it almost always is. Sometimes you can appreciate it after some of your code starts to fail.
If you dont do any design, just "plumbing" two things together - maybe TDD is not effective. But test-first approach is always helpful. Because in this case you are not interested in design feedback, but still the behavior feedback is appreciated. In another case - if you don't have the authority to change bad design and wish to use TDD - you'll just get frustrated (typically when single person is responsible for the design and won't allow anyone to change it).

## **When I need to write lots of lines just to initialize the test, does it mean, that my design sucks ?**
Probably yes. It means, that you need to create a complex testable system, which is not a good modular design.
But you fail at TDD, when you say "mocking sucks" in this case. Admit, that you have a problem in design and try to fix it ;)

## **How to handle big well-desingned project (like 40GBs of code ?**
There is no such thing. If your project is big, it is not well-designed. How agile are you ? How often you do checkins and cloning the project ? There must be a place where to break the code apart and take a part of a project to work on. 
Take a one day or such to focus on your project structure - remove circular dependencies etc. Great idea for times, when your manager is out of work.

Note: **shunit2** (testing library for unix shell).[available on GitHub](https://github.com/kward/shunit2) just unzip it and use it. Shown on example of testing redirecting URLs.

**PUSHING FROM GIT TO CLEARCASE ONCE A WEEK IS TOTALLY DOABLE. !!!!**
