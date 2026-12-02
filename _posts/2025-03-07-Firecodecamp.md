---
title: Code Campfire
layout: post
post-image: "/assets/images/covers/campfire.svg"
date: 2025-03-07 10:00:00
description: Bookface, a collaborative social media project with Code Campfire, where I built the user-activity analysis and an NLP text pipeline in Python.
tags:
- Python
- Data Analysis
- Machine Learning
- NLP
---

This project is a collaboration with Code Campfire, a team of developers in the Nashville area. Together we built a social media app called Bookface. My role was the data side: I used Python for data analysis and natural language processing (NLP) to uncover insights about how people use the platform.

**Note:** the dataset in this project is dummy data and does not reflect real user activity.

## User activity analysis

<img src="{{ '/assets/images/firecodecamp/all_plot.png' | relative_url }}" alt="Bar chart of comments, friend requests and posts per user" />

**Figure 1.0: Overall activity.** Comments, friend requests and posts per user. The y-axis shows the count and the x-axis the activity type. Users 15, 30, 45 and 60 are the most active on the site.

<img src="{{ '/assets/images/firecodecamp/total.png' | relative_url }}" alt="Bar chart of the top 20 users by number of posts" />

**Figure 1.1: Top 20 posters.** The y-axis shows the number of posts and the x-axis the user ID. Users 20, 40, 60 and 80 posted the most.

<img src="{{ '/assets/images/firecodecamp/popular_plot.png' | relative_url }}" alt="Bar chart of the most popular users" />

**Figure 1.2: Most popular users.** The y-axis shows comments received and the x-axis the user ID. User 65 received the most comments.

<img src="{{ '/assets/images/firecodecamp/leastpopular.png' | relative_url }}" alt="Bar chart of the least popular users" />

**Figure 1.3: Least popular users.** The y-axis shows comments received and the x-axis the user ID. User 1 is the least popular.

<img src="{{ '/assets/images/firecodecamp/comments.png' | relative_url }}" alt="Bar chart of users who wrote the most comments" />

**Figure 1.4: Most active commenters.** The y-axis shows the number of comments written and the x-axis the user ID.

<img src="{{ '/assets/images/firecodecamp/receiver_id.png' | relative_url }}" alt="Bar chart of users with the most accepted friend requests" />

**Figure 1.5: Most accepted friend requests.** The y-axis shows the user and the x-axis the number of accepted requests.

<img src="{{ '/assets/images/firecodecamp/sender_plot.png' | relative_url }}" alt="Bar chart of friend request statuses" />

**Figure 1.6: Friend request status.** The y-axis shows the status and the x-axis the count. "Accepted" is the most common status.

<img src="{{ '/assets/images/firecodecamp/user_usage.png' | relative_url }}" alt="Bar chart of friend requests sent versus accepted" />

**Figure 1.7: Requests sent vs. accepted.** The y-axis shows the number of requests and the x-axis compares requests sent with requests accepted.

<img src="{{ '/assets/images/firecodecamp/declined.png' | relative_url }}" alt="Bar chart of friend requests sent versus declined per user" />

**Figure 1.8: Requests sent vs. declined.** The y-axis shows the number of requests and the x-axis the user ID. User 20 sent the most requests but had relatively few accepted.

## NLP text pipeline

Natural language processing (NLP) uses computational techniques to analyze text. I built a pipeline that cleans and normalizes the text of user posts in four steps.

**1. Extract the text.** Convert the post column from the database into a single string.

<img src="{{ '/assets/images/firecodecamp/machineL2.png' | relative_url }}" alt="Code that converts the database column into a string" />

**2. Clean it.** Use Python's `re` library to remove punctuation and other symbols.

<img src="{{ '/assets/images/firecodecamp/machineL3.png' | relative_url }}" alt="Code that removes punctuation with regular expressions" />

**3. Tokenize.** NLTK's `word_tokenize` splits the text into individual words and punctuation marks (tokens).

<img src="{{ '/assets/images/firecodecamp/machineL4.png' | relative_url }}" alt="Code that tokenizes the text with word_tokenize" />

**4a. Stem.** A stemmer strips common suffixes from each token (for example, "posting" becomes "post"). It is fast, but the result is not always a real word.

<img src="{{ '/assets/images/firecodecamp/machineL5.png' | relative_url }}" alt="Code that applies a stemmer to the tokens" />

**4b. Lemmatize.** Lemmatization reduces each word to its dictionary form, called a lemma (for example, "better" becomes "good"). Unlike stemming, it always returns a valid word, which makes it more useful for search and chatbots.

<img src="{{ '/assets/images/firecodecamp/machineL6.png' | relative_url }}" alt="Code that lemmatizes the tokens" />
