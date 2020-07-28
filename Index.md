# The way of locator finding in Chrome
  The issue with the latest chrome browser is, it's not highlighting the elements if we want to find it from `Elements` tab by pressing `ctrl + f`, as chrome is being used widely for Test Automation so it is quite difficult nowadays for Test Automation developers to fetch and identify the unique and valid locators.  
So now what could be an alternative for this? The answer is `console` of `chrome dev tools`. 

So, here I will try to describe some of the useful tricks to identify locators from `Console` tab of `Chrome Dev-Tools`. 

##### 1. $x("XPath") : Most of us quite familiar with `$x('xpath')`, this returns the element reference on the console using `xpath` only.
![image](https://user-images.githubusercontent.com/52617545/88582456-5fc4cd80-d06c-11ea-9b86-4c17857330b9.png)

##### 2. document.getElementById() : This is an alternative of `By.id('id')` in Selenium, returns the element reference based on unique id of the element.
![image](https://user-images.githubusercontent.com/52617545/88621753-e2767880-d0be-11ea-92ec-7e0c194935e1.png)

##### 3. document.getElementsByClassName() : This method returns an array-like objects of all child elements which have all of the given class name(s).
![image](https://user-images.githubusercontent.com/52617545/88622141-c2938480-d0bf-11ea-9eac-a08d39d0f133.png)

##### 4. document.getElementsByTagName() : This method return an array-like objects of all child elements which have all of the given tag name(s).
![image](https://user-images.githubusercontent.com/52617545/88622545-aba16200-d0c0-11ea-9fd5-af6aefa653c6.png)

##### 5. document.querySelector() : This methods returns the first element within the document that matches the specified selector. If no matches are found, `null` is returned.
![image](https://user-images.githubusercontent.com/52617545/88623120-e9eb5100-d0c1-11ea-9e4b-e5f8118f9304.png)

* Note:  `document.querySelector()` is capable to work with any type of locators. `CssSelector` has been used in the snapshot

##### 5. document.querySelectorAll()