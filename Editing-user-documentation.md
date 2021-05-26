 [1 Introduction](#1-introduction)
  * [1.1 Scope and Purpose](#11-scope-and-purpose)
- [2 Process Overview](#2-process-overview)
  * [2.1 Software tools requirements](#21-software-tools-requirements)
  * [2.2 Running the code](#22-running-the-code)
    + [2.2.1 Running Backend code](#221-running-backend-code)
    + [2.2.2 Running Frontend Code](#222-running-frontend-code)
- [3 Workflow](#3-workflow)
  * [3.1 Choosing products from categories](#31-choosing-products-from-categories)
  * [3.2 Comparing models of a product](#32-comparing-models-of-a-product)


# 1 Synthetic File System User Documentation
                        
## 1.1 Getting Started
Carbon footprint is a research subject that is active in recent years.  The goal of this project is to furnish support to our users by providing a tool for them to visualize their solutions and to help them speed up their business while meeting global challenges such as urbanization, demographic change, climate change, and resource scarcity.

This document helps to run and navigate through the application.


# 2 Process Overview
## 2.1 Software tools requirements

Frontend Tools:
Visual Studio Code
Node.js
npm

Backend Tools:
Visual Studio


## 2.2 Running the code

Import the project code from GitHub repository:

Source:
HTTPS:
`https://github.com/amosproj/amos-ss2021-carbon-footprint.git`

SSH:
`git@github.com:amosproj/amos-ss2021-carbon-footprint.git`



### 2.2.1 Running Backend code
* Import the code into the visual studio.
* Double click on the CarbonFootPrintVisualization.sln in the backend folder to extract the backend code.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Backend%20code%20import.png]]

* Right-click on the backend project and click on Manage User secrets. Which opens Secrets.json add the following and save the file.

{
"BaseUrl": "https://apps.simapro.com/api/"
"User": "[insert SimaPro User here]"
"Password": "[insert SimaPro password here]"
}


[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/User%20secrets.png]]

* Run the code on the “IIS Express” server.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Backend%20code%20run.png]]

### 2.2.2 Running Frontend Code 
* Import the code into the visual studio code.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Frontend%20code%20import.png]]

* Open new terminal

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Frontend%20code%20running.png]]

* Navigate to the frontend folder and run the following commands.
  
npm install


npm start

This should build the code and open the project in the browser as shown below.
(The landing and login page is still under development. The website will redirect to the “My Dashboard” page of the project which is also under development at this point in time.)

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Frontend%20page%20load.png]]

Once both the frontend and backend codes are running all the functionalities of the website can be accessed.


# 3 Workflow
## 3.1 Choosing products from categories 
* Choose the category of product from the side navigation bar. The Products/Services/Solutions under the chosen category can be selected from here.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/product%20categories.png]]

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/product%20category%20page.png]]

## 3.2 Comparing models of a product

* The different models of a specific model can be compared using the Details module. The results can be visualized and can be exported as a PDF (work under progress) from here.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Product%20selection.png]]

* Click on “compare” to compare the emissions of the two models. Choose the two models that need to be compared from the drop-down.

[[https://github.com/amosproj/amos-ss2021-carbon-footprint/blob/main/wiki-images/Product%20compare.png]]