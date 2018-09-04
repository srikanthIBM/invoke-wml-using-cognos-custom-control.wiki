Welcome to the invoke-wml-using-cognos-custom-control wiki!


# Short Name

Invoke machine learning model from cognos dashboard

# Short Desription

This code pattern demonstrates step by step details of invoking the machine learning or predictive models dynamically from cognos dashboard & captures the output of the model and displays within the cognos dashboard.

# Offering Type

Analytics

# Introduction

If there is a need to see a real time Machine Learning model output from Cognos Dashboard then we need to have an external mechanism to invoke the model & pass the parameters and finally the scores are written back to the database. Cognos reads the latest scores from the database and displays on the dashboard. This is a little tedious process of displaying the machine learning model outputs.

Predict behaviour to retain customers. You can analyse all relevant customer data and develop focused customer retention programs.

The latest version(11.0.11) of Cognos comes with Custom control feature. It gives the capability to create a real time dashboard where we can pass the inputs through a custom widget which internally invokes the model through REST API, gets the output and displays on the dashboard.

For this, one need to build a custom widget using Java Script to get inputs and to show outputs as d3 chart. Then this widget can be imported into Cognos dashboard and gets real time output.

In this pattern, we will demonstrate to build custom widget , integration of the custom widget in Cognos and to invoke the Machine learning model from the Cognos Dashboard.

# Author

By srikanth.manne@in.ibm.com, shikha.mah@in.ibm.com and jeremiah.joseph@in.ibm.com

# Code

# Demo

# Video

# Overview

# Flow

# Included Components

# Featured technologies



# Blog



# Links


