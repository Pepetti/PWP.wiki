# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>1.0</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: The sports tracker Web API makes possible to save and keep track of every sport activity desired in one place. With the help of this project, we can provide a simple and much easier way to see the progress made in different kind of sport activities. The API makes it possible for developers to create useful sport tracking applications. This way the user doesn't have to carry a notebook and a pen to make the markings with. Web API itself allows different kind of operations to be done such as adding, deleting or modifying different kind of activities and routines. Registration is required, so user can be authenticated and be shown the correct data. 

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text and draw the diagram*
The API permits user to add, remove and modify different routines. A routine is a sports activity that contains information dependent of the activity type. A jog routine for example might contain information about how long the jog was and what was the time the jog was performed in. A gym routine might be constructed of multiple collections for example squats (the set information, number of reps in each set etc). The routines are organized by date which in it's own is a collection that contains the routines done that day. A day does not exist for the user unless the user has marked done or planned routines for the day. A day collection can have 1 or more routines.
User itself consists of basic information such as name (first and last) and e-mail address and the user has its "day" collections. The user can have 0 or more days.
<?xml version="1.0" encoding="UTF-8"?>
<mxfile modified="2019-06-25T20:09:00.507Z" host="www.draw.io" agent="Mozilla/5.0 (X11; Linux x86_64; rv:67.0) Gecko/20100101 Firefox/67.0" etag="se3WbZ7Jn0i1NU-CB05j" version="10.8.0" type="device"><diagram id="sdpYKCxtI1v4Sg6aKiJG" name="Page-1">7Vpbd9o4EP41PJZjW76Qxy1Jtqen3fSU3bPNo4oVrGBbriwC9Nd3hOWbzMUJBJHTPoRoxpIszeWbGckDNE5Wf3OcRZ9ZSOKBY4WrAboeOI6NkA//JGddcALXLhgzTkPVqWZM6E+imJbiLmhI8lZHwVgsaNZmTlmakqlo8TDnbNnu9sDi9lszPCMdxmSK4y73fxqKqOCOPKvmfyB0FpVvti31JMFlZ8XIIxyyZYOFbgZozBkTRStZjUkshVfKpRh3u+NptTBOUtFnwKN19zVik7sfH2/FNx+NvfjD4p3tqMWJdbljEoIAFMm4iNiMpTi+qbnvOVukIZHTWkDVfT4xlgHTBuYjEWKttIkXggErEkmsnsKK+fqbGr8h7iUx9EryetV8eL1WVLFWucCdMlCsnC34lOzZuNq3wHxGxJ5+qNIUmDhhCYH1wDhOYizoU3sdWNnarOpXqwMaSiPP0Y5rVDv2xWvHcY5Ujxr6hVFYomMp2EIl+ijQsksfLqcoFqZGaUqulvFyvavtP+F4obYwcPwYBPE+pE/QnMnmJAPdSiFxPJ0TXvaAFzY6bRlXsr5znaMP1U0vjgF1pYktIyrIJMMbHS4B+NsGpFZPuCCr/abQ1VypAbetAaTIZY3BlVKiBv6OrN26PsoVkVlXbHjffcv5trtiiPNo8177tH6J+qKmUdgsbedt6MqAetwdznckbAaeWdhEfWDzv3w3VhoEPC9oy25kGvAqo/vdnMju60V2YBLkHO+Pfg4kh65J/di90OgrWwiakgsEpCrlUoDkuKYRyfa3SFSXUBr+Jat+oKYxznM61ex3RUVVeEL7vsGvTVcS66Ydd6oh+4C954KzORmzmHHgpCwlF5CV2TuysoZGvS0KLXlHZgf2FWpnB67TnqLYZyc72DKRtX+iV04zCtw/5Nn/rjPyNkotLWtDvmlHL192jKO3fK3y+qHlBw3Pt4aBt9/5gfhCOIV9Ed4BhKFljdpHJIFz6JBkQ+lTGsCCXScnZ8ICzeSuNFPqCwWur0PBmQ9q0G+ahJUe+eKYc6YkuXuSdo0FMYq3evgyX+m5HSEVwUteqoRUUGmccpL0gfEES/qiApYbmJYgOkHAqmOUo8WoKx/1y1CfeZvSCZGvGJaOLtrOE5dGbcvy0QvjkqMdX3v6RDviElgIXje6ZbJDvnu9ju+032O37gChUcx42mM2u4sXEdEBwhIbHi8LXCuCTUEf+ROSDNyBbHbCHqq+okCdBkeNHkLzFiopMMYVTrJYPsLw98hm1cRzGicMbJcAMZYTgCnLAWI6HA473phHOJPNFIYcBq3veDqfbcL23ULEcjtlksnndzCKinWRXXqnQTh3pCOc10W4YIsbVMzTQ1w3kj4b4rbn5P0r8X3JuJYKHarPTwhtpTu8LWgL9LP53tW3di7k6yZ3ImhztRrBd70zQNuoh5WfIcGvcoGqPn2Ze5zSzHvf/Xnbzfw8GT+6MqIw8x+09NeP0WsL1OtY/B+cvI3DM/3azrGM1yK9Tic/4VxibdqQ8yVJVYsxyPznH15HqreUN2RoUFp+cGnScrsVwhYbvHmXYBpfoPkFVlugtvd6AgWy/gS0SGPqD2nRzS8=</diagram></mxfile>

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.5</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>1.0</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*



## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
The API we chose for a close example of our own planned API is [Todoist API](https://todoist.com/)
([API documentation](https://developer.todoist.com/rest/v8/#overview)).
The Todoist API offers functionalities for a user to structure different projects and tasks in a meaningful way. The API provides a way to give tasks and projects priority flags to order different tasks accordingly for the day.
The API offers a way to plan tasks and projects ahead to remind the user of different tasks.
The API accepts get, post and delete requests. The API uses post requests when altering a task.

This API is similar to our Sports tracker API in the way that the sports tracker works basically the same way, but not with projects or tasks. Rather our API can be used to add done sport routines and plan ahead new routines.

The API works on CRUD basis. The API can Create, Read, Update and Delete posts.
The Todoist API is basically a more advanced to-do list API. Meaning that there are functionalities to add tasks, remove them, modify them (for example the due date or priority) and mark them complete. Just as in a to-do API.

A Windows desktop version of the client can be found [here](https://todoist.com/downloads/windows), a web based version can be used for free at the [Todoist website](https://todoist.com/tour)



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 