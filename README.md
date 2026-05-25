# DecodeLabs Internship - Project 3

## Project Overview

This project was completed as part of the DecodeLabs Artificial Intelligence Internship.  
The objective of this project is to build a simple AI recommendation system that suggests suitable technology career paths based on user skills and interests.

The system follows recommendation logic by taking user preferences, comparing them with predefined career skill profiles, calculating similarity scores, and displaying the most relevant recommendations.

This project focuses on understanding the basic logic behind recommendation systems before moving to more advanced models.

## Project Files

| File Name | Format | Description |
|---|---|---|
| main.py | Python File | Main source code for the recommendation system |
| notebook.ipynb | Jupyter Notebook | Step-by-step implementation, explanation, and output results |
| requirements.txt | Text File | Required Python libraries for running the project |
| README.md | Markdown File | Project documentation |
| dataset.csv | CSV File | Career paths and related skills dataset, if used separately |

## Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- Jupyter Notebook / VS Code

## Dataset

The dataset used in this project contains different technology-related career paths and their required skills.

Each career path is represented by a group of related skills.  
For example, careers such as Data Scientist, AI Engineer, Backend Developer, DevOps Engineer, Cloud Engineer, and Cybersecurity Analyst are matched with skills commonly required for each role.

The dataset is used to compare the user's entered skills with each career profile and find the closest matches.

## Methodology

The project follows these main steps:

1. Importing the required libraries
2. Creating or loading the career skills dataset
3. Taking user input in the form of skills or interests
4. Cleaning and preparing the user input
5. Converting text data into numerical vectors using TF-IDF
6. Calculating similarity between the user profile and career profiles using cosine similarity
7. Sorting career paths based on similarity scores
8. Displaying the Top 3 recommended career paths
9. Explaining the results and recommendation logic

## Recommendation Approach

This project uses a content-based recommendation approach.

Content-based recommendation means that the system recommends items based on the similarity between the user's preferences and the available item features.

In this project:

- The user profile is created from the user's entered skills
- Each career path has a skill profile
- TF-IDF is used to convert text into numerical vectors
- Cosine similarity is used to measure how close the user profile is to each career path
- The highest-scoring career paths are recommended to the user

## Results

The system successfully recommends the Top 3 career paths based on the user's skills and interests.

For example, if the user enters:

```text
Python, Machine Learning, SQL