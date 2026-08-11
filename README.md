# AI Internship Recommendation Engine

An AI-powered internship recommendation system that suggests suitable internships to students based on their skills, interests, domain, and previous ratings.

## Features

- Student profile management
- Internship database
- Collaborative filtering
- Content-based filtering using TF-IDF
- Hybrid recommendation system
- Cosine similarity
- Recommendation scoring
- Pandas-based data processing

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF
- Cosine Similarity

## Recommendation Methods

### 1. Collaborative Filtering
Finds students with similar internship rating patterns and recommends internships they rated highly.

### 2. Content-Based Filtering
Matches student skills and domain with internship requirements using TF-IDF and cosine similarity.

### 3. Hybrid Recommendation
Combines collaborative and content-based recommendations using weighted scoring to improve recommendation quality.

## Sample Student

Student ID: `S001`

The system generates recommendations using all three approaches:
- Collaborative Filtering
- Content-Based Filtering
- Hybrid Recommendation

## How to Run

```bash
pip install pandas numpy scikit-learn
python recommendation_engine.py

Project Objective

The goal of this project is to build a personalized internship recommendation engine that helps students discover internships matching their skills and career interests.

Internship Task

AI & Data Science Internship
Task: AI Internship Recommendation Engine
