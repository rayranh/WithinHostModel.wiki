## Added Bursa, Thymus, and Spleen  
[AllOrgansModel](https://github.com/rayranh/WithinHostModel/blob/main/AllOrgans.R)

I used the paper Development of lymphocyte subpopulations in local breed chickens biy Al-Ogaili (2021) to estimate total cell populations and fractions of CD4+ T cells and Total B cell counts.  


***
We decided on modeling (baigent 1996) using a binomial distribution. I conducted that analysis in this [code](https://github.com/rayranh/WithinHostModel/blob/27dca63ac2614bfa05258110730455eb0b26b130/binomialAllOrgan.R) and trouble-shot the compartment dilemma I was having previously in which I had blood leaving to multiple compartments> I had to add three in front of the pooled blood compartment in order to account for the multiple compartments blood was leaving to. I also made the parameters super small, as I have a large population of B and T cells, normally around 500,000,000 to 400,000,000. 

I plotted these results in this [code](https://github.com/rayranh/WithinHostModel/blob/27dca63ac2614bfa05258110730455eb0b26b130/AllOrgans.R)