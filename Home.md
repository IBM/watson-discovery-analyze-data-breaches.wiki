# Short Name

Create a cognitive search Node.js app with Watson Discovery

# Short Description

Create a cognitive Node.js web app that allows a user to search the latest news and view trending issues with Watson Discovery News.

# Offering Type

Cognitive

# Introduction

Built for developers familiar with JavaScript and Node.js that are interested in making a web UI with cognitive abilities. This journey makes use of the Watson Node.js SDK to search and view trending news via Watson Discovery. We also include tutorials on how to extend Discovery to fit other needs, such as integrating with Slack.

# Authors

By Ankur Patel and Rich Hagarty

# Code

* https://github.com/IBM/watson-discovery-news/

# Demo

* N/A

# Video

* https://github.com/IBM/watson-discovery-news/blob/master/doc/watson-discovery-video.mp4

# Overview

In this developer journey, we will build a Node.js web application that will use the Watson Discovery Service to access Watson Discovery News.

Watson Discovery News is a default data collection that is associated with the Watson Discovery Service. It is a dataset of primarily English language news sources that is updated continuously, with approximately 300,000 new articles and blogs added daily.

This journey will demonstrate two use cases for accessing Watson Discovery News:

Trending Topics in the News - Identify popular topics over the past 24 hours. Topics can be general, or for a specific industry or category.

Search - Query for the most relevant new articles about a specific topic or subject. Results will include enrichment data, such as article summary text and sentiment analysis.

When the reader has completed this journey, they will understand how to:

 * Create a web app that using Watson Discovery and Node.js
 * Learn basic Watson Discovery features, like how to search and find trending results.
 * Build a RSS News Feed generator to push Trending Topic news to your favorite RSS reader.
 * Build a SlackBot to access the Search feature from Slack.

# Flow

![](https://github.com/IBM/watson-discovery-news/blob/master/doc/source/images/architecture.png)

1. The user interacts with the Watson Discovery News Server via the app UI.
2. User input is processed and routed to the Watson Discovery News Server.
3. The Watson Discovery News Server sends user requests to the Watson Discovery Service.
4. The Watson Discovery Service queries the Watson News Collection.
5. The Watson Discovery Service seeds news articles to the RSS Reader.
6. The Watson Discovery Service responds to Slack search requests.

# Included components

* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.

# Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog(s)

 * Blog #1 (View Trending Topics via API): https://github.com/IBM/watson-discovery-news/blob/master/doc/news-feed-trending-topics.md
   * Video for Blog #1: https://github.com/IBM/watson-discovery-news/blob/master/doc/news-feed-trending-topics.mp4
 * Blog #2 (Node.js, Promises and Callbacks): https://github.com/IBM/watson-discovery-news/blob/master/doc/promises-over-callback.md
   * Video for Blog #2: https://github.com/IBM/watson-discovery-news/blob/master/doc/promises-over-callback.mp4
 * Blog #3 (Integrate with Slack): https://github.com/IBM/watson-discovery-news/blob/master/doc/slack-bot-integration.md

# Links

* [Overview of the IBM Watson Discovery service](https://www.ibm.com/watson/developercloud/discovery.html): Extract value from unstructured data by converting, normalizing, enriching it.

