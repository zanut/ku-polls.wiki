## Domain Model

![](https://cdn.discordapp.com/attachments/1152974808431214602/1152974968934629386/Untitled_Diagram.drawio-2.png)

* Each `Question` represents a poll.   
* `Choice` represent each choice in the poll question.  
* `User` represents one person.  
* The `Vote` class gathers both the user's identity and their chosen option,   
enabling us to increment the vote count and identify the individual behind the choice.  

Each question allows the user to vote for one option.
