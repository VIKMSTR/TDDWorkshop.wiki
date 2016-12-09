http://bit.ly/2gn3KLq

## **When to add guard clauses ( ifs with return - null checks etc.)**

guard clauses are not bad - it is good alernative to nested ifs. Keep in mind, that you should not get overflown by guard clauses (check rules generally)

## **What is the relationship between TDD and software development process in general**

[TDD](http://wiki.c2.com/?TestDrivenDevelopment) is usable in almost any dev environment - even in waterfall in phases from program design to testing. But the ability to have continous delivery or behavioral programming is highly reduced due to waterfall principles.

TDD is very useful in agile development - due to ability quickly react to changes
TODO: read "Managing the development of large software system" by Dr. Winston Royce ("...personal view...") ("..risky and invites failure ...") Waterfall environment description
Rapid Deveopment: "Taming Wild Software Schedules" Steve McComell

## **Is a TDD "forcable" by manager or is it freedom of choice of programmer ?**
You can force people by following steps of TDD, (you should use word "encourage"), but it will not learn people to design better.. This is more question about people and psychology than a technology. Don't push people into it by once, involve them in process to understand better the benefits of TDD. More on afternoon of day 3 .

## **In which way to proceed in creating tests?**
From the "happy path" simple tests to more complicated and hacked tests. Smaller tests are recommended. 

## **When to delete the tests**
The production code should NEVER EVER EVER depend on tests. So it should be safe to delete them when you wish to. But only the passing ones. 
What about the obsolete tests ? That are not important or there is major design change, so they lost meaning ? 
Probably the safer thing is to replace them. And make the new tests firsts, to make it even safer, that you won't forget to do them. 

## **Who owns the contract problem**
If we cooperate, who is responsible for contract ? (that the things fit together)
You need to ask that question, but it leads to pain and suffering. If we cannot agree - the client owns the contract. Client - first rule. Its easier to agree on contract when the contract is well-described. For example - semantic contract test is a good way to go. 

