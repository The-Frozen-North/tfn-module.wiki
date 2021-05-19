Adding a quest in this module is mainly based around variables. There's two types of quests: Regular quests and bounties. Basically, quests can only be done once while bounties are repeatable and reset after some time they are completed.

### Journal Editor

For this tutorial we will begin by taking a look at the "Rescuing Balinda" quest, which you pick up from Bethany in the lower half of the city core (peninsula).

Here's a screenshot from the journal editor:

![](https://i.imgur.com/ODPp70D.png)

The most important thing to here is the quest tag and the corresponding journal entries. The stages are determined like this: `{Tag}{first two digits of the quest stage}` - this means that there are three quest stages here, which is the following: `01_q_rescue`, `02_q_rescue`, and `03_q_rescue`. Keep this formatting in mind because this will be important later.

If it is a bounty, then the tag should start with `b_`. All others should start with `q_`