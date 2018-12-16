Welcome to the healthy_product wiki!


Files:
  1. cluster.py
  2. healthyIngredients.py
  3. uiClusterInfo.py
  4. website.py
  5. data (directory)
  6. templates (directory)-- these files contain the html and css files used by Flask for the web component of this solution
      a) index.html: landing page for the UI
      b) search.html: the search results are returned here
      c) styles.css: style sheet for the website
  7. requirements.txt: contains list of python package for this project


Concepts:
* **Gaussian Mixture Model:** 
GMM is similar to the K-Means clustering algorithm that we learned about in this course (select k mean points and assign the remaining points to the closest mean. Iteratively select new means by minimizing the sum of square distance measure.) GMM is a probabilistic model, and accounts for the existence of randomness by returning a probability distribution of the possible results rather than just one deterministic result. It also enable the creation of non-spherical clusters unlike K-Means. It also applies the expectation-maximization process that we learned about in this course (e-step = calculate the weights associated with the probability that the data point belongs to each of the available clusters; m-step = Obtain new parameters based on the weights in the E-step; repeat until the model converges to [local] minima.)

* **BIC Score: (Bayesian Information Criterion)** The BIC score applies the Bayesian principle and determines what is the posterior probability of the model being true? The lower the BIC score the greater the chance of it being true. The BIC score is categorized as a penalty likelihood score, meaning that it penalizes complicated models to account for overfitting.

* **Silhouette Score:** The silhouette score determines the quality of the clusters. It returns a value between -1 and 1 and higher scores are indicative of better clusters. To determine the quality of the clusters, it uses a distance measure (points close to the edges of multiple clusters have a greater chance of being mapped to the wrong cluster.)

* **TF IDF Weighting: (Term Frequency Inverse Document Frequency)** Term frequency is the count of the number of occurrence of a term. Long documents or particularly frequent words can give the wrong picture of the important words in a text. The IDF portion determines how frequent the term is across the entire corpus and gives greater weight to the less common words. 


* **Cosine Similarity:** Distance measure to determine how similar the text or product names were. Each product name can be visualized as a vector of words and each word is a different dimension. The similarity is determined by the angle between the two vectors. Two exactly same vectors will overlap and result in an angle = 0 between them (cos(0) = 1) and result in a similarity score of 1.


