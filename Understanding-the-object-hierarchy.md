| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set. |

The core of the library is a service that is responsible for tracking the embeds in an application, handling communication to and from their iframes, and also handling event bubbling.

The embeds that the service tracks are all implementations of the abstract `Embed` class. Concrete implementations of this class are things that you are familiar with in Power BI, such as Reports and Dashboards.

Within these top-level embed objects, there is a logical composition of other objects.  For example, reports have pages and pages have visuals; and each of these objects has different types of actions that can be performed on it.

![UML Diagram](https://user-images.githubusercontent.com/23071967/27576817-fa23cef8-5b26-11e7-8aca-68002d2c50ba.png)