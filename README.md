
# Project Title

Book-Recommendation-System

# Problem Description
With the rapid growth of online platforms such as e-commerce and digital content services, users are exposed to a large amount of information, making it difficult to find relevant items efficiently. Recommender systems address this challenge by analyzing user behavior and preferences to provide personalized suggestions.

The objective of the Book Recommendation System is to develop a predictive model that recommends relevant books to users based on their historical ratings and item similarity. By implementing an item-based collaborative filtering approach, the system aims to improve user experience by identifying patterns in user preferences and suggesting the most appropriate books, even for new or infrequent users.
# Data Description

We've three dataset - 

•	Book data – (ISBN, Book-Title, Book-Author,
Year-Of-Publication, Publisher, Image-URL-S, Image-URL-M, 
Image-URL-L)

•	Users data -  (User-ID, Location, Age)

•	Ratings data -  (User-ID, ISBN, Book-Rating) 

The users interaction is very vital role for recommendation.
 To successful build collaborative filtering model in 
 recommender system, data preparation is important. 
 Beginning with book data – dropping URL features 
 (i.e 'Image-URL-S', 'Image-URL-M', 'Image-URL-L'). 
 We have some extra columns which are not required for 
 our task like image URLs. And we rename the columns of 
 each file as the name of the column contains space and 
 lowercase letters so we will correct as to make it easy 
 to use. The features depict great analysis by feature 
 engineering.  

# Attribute information

•	Book data – (ISBN, Book-Title, Book-Author,
Year-Of-Publication, Publisher, Image-URL-S, Image-URL-M, 
Image-URL-L)

•	Users data -  (User-ID, Location, Age)

•	Ratings data -  (User-ID, ISBN, Book-Rating) 

# Summary of Project

A book recommendation system is designed to suggest relevant books to users based on their interests and historical interactions. The dataset used for this project consists of three main components: Book data (ISBN, title, author, publication year, publisher), User data (user ID, location, age), and Ratings data (user ID, ISBN, rating).

The primary objective was to build a predictive recommender model capable of identifying the most suitable books for each user using an item-based approach. Initially, data preprocessing steps such as cleaning missing values, resolving inconsistencies across features, and performing feature engineering were conducted. Exploratory Data Analysis (EDA) was performed on attributes such as book title, author, publication year, age, and rating distribution. User records with unrealistic age values were filtered to improve data quality.

A popularity-based recommendation model was first developed using highly rated books from explicitly rated ISBN records. Following this, collaborative filtering techniques were implemented. Memory-based collaborative filtering was applied using cosine similarity to compute both user-based and item-based similarities.

To further improve recommendation performance, a model-based approach using Singular Value Decomposition (SVD) was implemented. SVD performs matrix factorization and dimensionality reduction by representing user-item interactions in a reduced latent feature space. The model was evaluated using RMSE, where the memory-based approaches showed similar scores (~7.99), while the SVD model significantly improved performance with an RMSE of approximately 1.63.

This system demonstrates how combining data preprocessing, similarity-based methods, and latent factor models can enhance personalized recommendation accuracy.


# Machine Learning (Unsupervised) Data Pipeline

1.	Data Preparation (Data Cleaning and Feature Engineering)

2.	Exploratory Data Analysis

•	Univariate Analysis on numeric and categorical features

•	Analysis from categorical variables
                                
3. Got top ten books as per ratings

4. Collaborative Filtering 

•	Memory Based approach - Cosine Similarity

•	Model Based approach – Singular Value Decomposition (SVD)


5. Model Evaluation Metrics

•	RMSE score with each collaborative filtering approach

6.  Getting top recommendation of books and ratings


# Conclusion


* Among top 20 Authors the highest number of books has been hold by Agatha Christie. Agatha Christie is leading at top with more than 600 counts, followed by William Shakespeare.

* Harlequin has most number of books published, followed by Silhouette.

* Number of Books published in yearly are between 1950 - 2005.

* Most of the users are between 30-40 prefer more books and somewhat we can also view between 20-30.

* As per ratings "Selected Poems" has been rated most followed by "Little Women". The countplot shows users have rated 0 the most, which means they haven't rated books at all.

* The top 10 books recommendation as per ratings with top "The lovely Bones: A novel" with 707 book ratings. But this are not based on some recommendation system. They are top 10 books as per ratings. 

* As we perform by cosine similarity in recommendation system it gives 7.94 RMSE score and SVD improved score it to 1.63 RSME score by Singular Value Decomposition model (SVD).

* The evaluation metrics for SVD is best RMSE score for all dataset (i.e users_data, ratings_data and books_data).

* As model based approach was best to signify and at last we got top 10 recommended books and ratings respectively.


