# Short Name

Use the Watson Discovery Service to analyze cyber security breaches

# Short Description

Create a cognitive Node.js web app that allows a user to extract insights about data they have uploaded and enriched to the Watson Discovery service.

# Offering Type

Cognitive

# Introduction

Built for developers familiar with JavaScript and Node.js that are interested in making a web UI with cognitive abilities. This journey makes use of the Watson Node.js SDK to search your data via Watson Discovery. We also include tutorials on how to enrich data before uploading it over to Watson Discovery.

# Authors

By [Drew Neil](https://github.com/nelstrom) and Rich Hagarty

# Code

* https://github.com/IBM/watson-discovery-analyze-data-breaches/

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=zAu9tHefdDc

# Overview

In this developer journey you will upload your own data into the Watson Discovery Service. Then you'll configure a web application so that it can query the data collection you created. The web app allows you to explore that data.

Once you are done with this journey you will know how to:

* Build and run a Node.js API server with a HTML frontend written in React
* Configure Watson Discovery to build and enrich private data collections
* Use Watson Discovery to query and analyze data

# Flow

![](https://github.com/IBM/watson-discovery-analyze-data-breaches/blob/master/doc/source/images/architecture.png)

1. The cyber breach json files are added to the Discovery collection.
2. The user interacts with the backend server via the app UI. The frontend app UI uses React to render search results and can reuse all of the views that are used by the backend for server side rendering. The frontend is using watson-react-components and is responsive.
3. User input is processed and routed to the backend server, which is responsible for server side rendering of the views to be displayed on the browser. The backend server is written using express and uses express-react-views engine to render views written using React.
4. The backend server sends user requests to the Watson Discovery Service. It acts as a proxy server, forwarding queries from the frontend to the Watson Discovery Service API while keeping sensitive API keys concealed from the user.

# Included components

* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.

# Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog(s)

* http://developer.ibm.com/code/?p=18205&preview=1&_ppp=8a6678b00c

# Links

* [Overview of the IBM Watson Discovery service](https://www.ibm.com/watson/developercloud/discovery.html): Extract value from unstructured data by converting, normalizing, enriching it.

