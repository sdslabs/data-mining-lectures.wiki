I would be skipping over basic terminolgy like data, data objects, attributes and basic measures like mean, median, mode, range, quartiles, variance, standard deviation etc assuming the reader is familiar with them. For other terms, I would take them up as and where required.

We can have following classification for attributes : 

*	**Nominal**  : For such attributes, the value is simply a name or symbol. So we can _just_ distinguish between values for nominal attribute and can not define any order for such values. Examples include name, gender etc. Also nominal sounds like name.

* 	**Binary** : Consider it to be a special case of nominal attribute with only 2 values ie 1 and 0 (True and False).

*	**Ordinal** : In this case, the values have a meaningful order among them. So we can say that one value is more/less than other but  we can not say by how much is it more/less. A common example would be your rank in the class. Also ordinal sounds like order.

*	**Interval** : This is an extension of ordinal data where the diffrence between values is meaningful. So now even mean can be defined. Your score in a test would come under this category.

* 	**Ratio** : This is an extension of interval data where we can define the ratio as well as it has a natural zero point. Now this may sound confusing so we will sort it out first. Consider temperature on celcius scale. We can say 60C is 50C hotter than 10C but we can not say it is 6 times hotter (as a true zero is not defined). But in case of temperature on Kelvin scale, I can say that 60K is 6 times hotter than 10K as an absolute zero (0K) is defined in this case.

This last example shows that nature of attribute depends not only on the attribute itself but also on the unit of measure being employed.

To summarise, we can say that given the following 4 properties : 

*	Distinctness : allows check for equality ie = or != 
*	Order : allows check for greater than / less than ie > or <
*	Addition : allows addition/subtraction operation ie + or -
*	Multiplication : allows multiplication and division operations ie * or /

Different data types mentioned above can be shown to have following properties : 

*	Nominal attribute (inclduing binary attributes) : distinctness
*	Ordinal attribute : distinctness and order
*	Interval attribute : distinctness, order and addition
*	Ratio attribute : all 4 properties

**"What is the point of this classification?"** - I hear you say.

The point is that the technique we apply depends on the type of attributes. We can not define median for nominal data nor can we use mean for ordinal data. And it does not end here. As we will see more and more sophisticated measures, we need to understand the right tool for the given data. And the above classification is the first step towards **understanding your data**.

Also note that the above classification is in no way the _only_ possible classification. We will be taking up other classifications as and when reuqired.

Moving on to some similarity and dipessimilarity measures for different category of data.

**Similarity** is a quantitaive or numerical measure of how similar two data objects are. More is similarity, more alike they are. We often normalize it so that it falls in the range [0,1]. Don't worry if you do not understand normalization as of now. It will be taken up soon.

**Dissimilarity** measures how different two data objects are. More is dissimilarity, more different they are. For 2 identical data objects, dissimilarity = 0.

*Proximity refers to a similarity or dissimilarity measure.

**Nominal Data** : 

Consider 2 data objects with p1 and p2 as the value of nominal attribute for first and second object respectivly.

Then dissimilarity d is defined as :

	if p1 == p2
    	then d = 0 
    else
    	d = 1

and similarity s is defined as :

	if p1 == p2
    	then s = 1 
    else
    	s = 0

 You might have already noticed that `s + d = 1`
 
 In general
 
	 d(i, j) = (p-m)/p
 	s(i, j) = m/p
    
where i, j are the 2 data objects, m is the number of attributes for which i and j have the same value and p is the total number of attributes which describe the values of i, j.

**Binary Data** : We earlier said that these are a special case of nominal attributes themselves but they do have some special features of their own. We can further classify them as :

*	**Symmetric** : Both 1 and 0 state are equally important. So we do not have any special preference for either values.

*	**Asymmetric** : Outcomes are not equally important.

Suppose we are dealing with a dataset related to population and we assign 0 value to male and 1 to female (remember that gender is a nominal attribute). In this case, we do not have any special preference for 0 or 1 and could have assigned 0 to female and 1 to male. But if we are working on disease dataset and we decide to assign 1 if a person is infected by disease and 0 if not. In this case both the outcomes are not equally important. We usually assing 1 to the most important item, which often happens to be the rarest one as well. 

|   | 1 | 0 |
|---|---|---|
| 1 | p | q |
| 0 | r | s |


For symmetric case:

	d(i, j) = (r+s)/(q+r+s+t)
	s(i, j) = (q+t)/(q+r+s+t)

For asymmetric case:

	d(i, j) = (r+s)/(q+r+s)
	s(i, j) = (q)/(q+r+s)
    
The above measure is also know as Jaccard Coefficient

Notice that the count corresponding to (0, 0) has been dropped as it is not much _useful_
    
    
**Interval/Ratio Data** : We can define different distance measures for this category of data. Some commonly used are : 
	
*	Euclidean Distance :  This is the most common measure we use for finding distance between 2 data objects.

	Gievn 2 data objects p = (p1, p2,..., pn) and q = (q1, q2,..., qn), in the n-dimensional space, the distance d, from p to q or q to p is given as :
    ![Euclidean Distance](http://upload.wikimedia.org/math/c/3/3/c33da5ebd1b4f96785f4765e06d4f1ee.png)

*	Minkowski Distance : It generalises the Euclidean distance. It is defined as : 

       ![Minkowski Distance](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRbZ7tRYvzcT8caXu7SaWRS2KubLC7Cu7TrUEqseh3HTytvMtxO)


	where p is a user-defined paramter.

	if p = 2, then we obtain Euclidean distance.

Other measures include Manhatten distance (Minkowski distance with p = 1), Chebyshev distance (Minkowski distance with p = infinite) and Mahalanobis Distance.

For distance based measures, we should be normalising the data first as unnormalised data can lead to baised results.

**Ordinal Data : ** We first map the different possible values onto range [0,1]. Next we can apply any of the measures discussed above for interval data. To obtain the mapping we first replace the value xi by its corresponding rank ri and then further replace ri by its normalized value.

Another similarity measure which is used quite frequently is **Cosine Similarity**. Suppose we are a set of queries that were searched on google on a given day and we want to cluster the queries. We can make a list of all the words appearing across all the queries and associate a vector of these words with each query. If a given word appears in the query, we mark the corresponding entry as 1 else 0.

In this case a query is modeled by a set of words (x1, x2 ... xn) each of which can take the value 0 or 1. And for our analysis, words which do not appear in either document are of no help. So our similarity measure should take this into account. In such scenarios, cosine similarity is a good candidate. It is defined as : 

![Cosine Similarity](http://i.imgur.com/fyqLo.png)
 