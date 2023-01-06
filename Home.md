Welcome to the grocery-scrape-compare wiki!

06.jan

Basically I have written code for scraping information about grocery store item prices from Prisma and Rimi in Estonia. The plan is to find and connect all the items that are sold in both stores in order to compare their prices. For this I have started writing code for a score system, that rates the similarity between each Rimi item and each Prisma item.

The algorithm is very basic at the moment: it simply checks whether each word in the description is the same as each word in the potential match description, with some preprocessing to bring out the similarity, for example '40%vol' is not the same as '40%', but in reality it is, so we remove the 'vol'. I am trying to make the algorithm as complex as I can to see how much overlap the two databases have and then I will try to reign it in to make it faster.

Currently I am seeing up to 20% overlap, which I believe to be too little. I would guess that it's closer to 40% out of the ~10,000 items in each store.

When I get a satisfactory algorithm i.e. I have run out of ways to make it better or I have spent too much time on it, I will make my personal ID-code system to store the identical items in different stores. Then I can make a nice Excel table to look at and analyse the results and probably a different table to track price changes through time in one store or in both. This would be the end of the project as I see it currently.



Objectives:

(1) make the project object-oriented
(2) keep refining the algorithm


