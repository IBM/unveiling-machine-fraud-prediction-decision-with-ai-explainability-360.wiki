Welcome to the unveiling-machine-fraud-prediction-decision-with-ai-explainability-360 wiki!

# Short title

Analyze the fraud-prediction Model.

# Long title

Analyze and Explain the fraud-prediction Model using AI 360 Explainability.

# Author

> Provide names and IBM email addresses.

* Neha. <neha1221@in.ibm.com>
* Sharath Kumar R K<sharrkum@in.ibm.com>
* Manjula Hosurmath<mhosurma@in.ibm.com>

# URLs

### Github repo

* [GitHub URL](https://github.com/IBM/unveiling-machine-fraud-prediction-decision-with-ai-explainability-360/)

# Summary

Analyze and Explain the fraud-prediction Model using AI 360 Explainability Code Pattern highlights the use of the AI explainability 360 toolkits to demystify the decisions taken by the machine learning model to gain better insights and explainability which not only help the policy-makers, data scientists to develop trusted explainable AI applications but also the general public for transparency and allowing them to gain insight into the machine’s decision-making process. The understanding of behind the scenes is essential to fostering trust and confidence in AI systems. To demonstrate the use of the AI Explainability 360 Toolkit, we are using the existing Fraud Detection Code Pattern.

# Technologies

* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/)
* [Deep Learning.](https://developer.ibm.com/technologies/deep-learning/)
* [Data Science](https://developer.ibm.com/technologies/data-science/)

# Description

Imagine a scenario, you visit a bank for a loan of 1 million dollars. The Loan Officer is aided by an AI-powered system that predicts or recommends if you are eligible for a loan or not and how much. The AI system recommended that you are not eligible for a loan. Here are a couple of questions to think upon, 

- Will you as a customer be satisfied with the service?
- Won't you want a proper justification for the decision taken by AI?
- Won't the loan officer double-check the decision taken by AI and for that he or she would want to know the underlying mechanism of the AI model?
- Should the banks completely trust and rely on AI-powered systems?

After pondering upon these questions, you will agree that It’s not enough to make predictions. Sometimes, you need to generate a deep understanding. Just because you model something doesn’t mean you really know how it works. 

There are multiple reasons why we need to understand the underlying mechanism of the Machine learning Models -

- Human Readability.
- Bias Mitigation.
- Justifiability.
- Interpretability.
- to fostering trust and confidence in AI systems.

# Flow

![](https://github.com/IBM/unveiling-machine-fraud-prediction-decision-with-ai-explainability-360/blob/main/doc/source/images/AIX360_Arch.png)

1. Log in to Watson Studio powered by spark, initiate Cloud Object Storage, and create a project.
2. Upload the .csv data file to Object Storage.
3. Load the Data File in Watson Studio Notebook.
4. Install AI Explainability 360 Toolkit and Adversarial Robustness Toolbox in the Watson Studio Notebook.
5. Visualization for explainability and interpretability of the AI Model for the three different types of Users.


# Instructions
1. [Create an account with IBM Cloud](#1-create-an-account-with-ibm-cloud)
2. [Create a new Watson Studio project](#2-create-a-new-watson-studio-project)
3. [Add Data](#3-add-data)
4. [Create the notebook](#4-create-the-notebook)
5. [Insert the data as dataframe](#5-insert-the-data-as-dataframe)
6. [Run the notebook](#6-run-the-notebook)
7. [Analyze the results](#7-analyze-the-results)

# Components and services

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM AI Explainability 360 ](https://www.ibm.com/blogs/research/2019/08/ai-explainability-360/): The AI Explainability 360 toolkit is an open-source library that supports interpretability and explainability of datasets and machine learning models. The AI Explainability 360 Python package includes a comprehensive set of algorithms that cover different dimensions of explanations along with proxy explainability metrics.

* [IBM Adversarial Robustness ](https://github.com/Trusted-AI/adversarial-robustness-toolbox): Adversarial Robustness Toolbox (ART) is a Python library for Machine Learning Security. ART provides tools that enable developers and researchers to defend and evaluate Machine Learning models and applications against the adversarial threats of Evasion, Poisoning, Extraction, and Inference.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost-effective apps and services with high reliability and fast speed to market. This code pattern uses Cloud Object Storage.


> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc.

* [Fraud Detection Code Pattern](https://developer.ibm.com/patterns/fraud-prediction-using-autoai/): This code pattern discusses building a system for creating predictions that can be used in different scenarios. It focuses on predicting fraudulent transactions, which can reduce monetary loss and risk mitigation. But, you can use the same approach for predicting customer churn, demand and supply forecast, and more.



