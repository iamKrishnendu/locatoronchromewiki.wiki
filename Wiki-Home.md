# The way of finding locators in Chrome
  The major thought behind this wiki is to provide some of the tricks to find element / elements from the `Console` tab of `chrome DevTools`, as Chrome is being widely used by Developers as well as Test Developers so sometimes it is very required for them to fetch certain locators to prepare their scripts. so, here I have mentioned some of the available methods along with examples. Hope this can be helpful to its readers 👍. 

* 🥇 Credit for demo website    [ToolsQA](https://demoqa.com/webtables)
* 🥇 Credit goes to [MDN_Web_docs](https://developer.mozilla.org/en-US/docs/Web/API/Document)
##### 1. $x("XPath") : Most of us quite familiar with `$x('xpath')`, this returns the element reference on the console using `xpath` only.
![image](https://user-images.githubusercontent.com/52617545/88582456-5fc4cd80-d06c-11ea-9b86-4c17857330b9.png)

##### 2. document.getElementById() : This is an alternative of `By.id('id')` in Selenium, returns the element reference based on unique id of the element.
![image](https://user-images.githubusercontent.com/52617545/88621753-e2767880-d0be-11ea-92ec-7e0c194935e1.png)

##### 3. document.getElementsByClassName() : This method returns an array-like objects of all child elements which have all of the given class name(s).
![image](https://user-images.githubusercontent.com/52617545/88622141-c2938480-d0bf-11ea-9eac-a08d39d0f133.png)

##### 4. document.getElementsByTagName() : This method return an array-like objects of all child elements which have all of the given tag name(s).
![image](https://user-images.githubusercontent.com/52617545/88622545-aba16200-d0c0-11ea-9fd5-af6aefa653c6.png)

##### 5. document.querySelector(): This method returns the first element within the document that matches the specified selector. If no matches are found, `null` is returned.
![image](https://user-images.githubusercontent.com/52617545/88623120-e9eb5100-d0c1-11ea-9e4b-e5f8118f9304.png)

* Note:  `document.querySelector()` is capable to work with any type of locators. `CssSelector` has been used in the snapshot

##### 6. document.querySelectorAll(): This method returns the group of elements that matches the specified selector. It is also capable to work with any type of locator.
![image](https://user-images.githubusercontent.com/52617545/88623549-cd034d80-d0c2-11ea-8bc9-88802d3f861e.png)