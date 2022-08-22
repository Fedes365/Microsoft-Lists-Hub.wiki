<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>
<br>

### Introduction
The goal of this recap is to help users move from the Level 1 of the Learning Path towards the next step, thanks to a visual overview of JSON formatting basic structure in Microsoft Lists. Therefore, it would come ideally **after** reading the [Introduction to JSON](https://techcommunity.microsoft.com/t5/microsoft-365-pnp-blog/introduction-to-json/ba-p/2049369) article (see homepage tile) and along with [Getting started on creating SharePoint list formatting definitions with JSON](https://www.youtube.com/watch?v=QSVT4vPKLqY&list=PLR9nK3mnD-OXgMjDBdjWUTRia89oixBhx&index=54) video tutorial produced by [Chris Kent](https://thechriskent.com/About/).

***


### What is formatting?
**Everyday we apply "formatting" to a lot of things**. Whether we are setting up the dinner table for our guests or furnishing and decorate our house, we are basically making and implementing decisions regarding apppearance, layout and functionalities of something to be used. And every time we do this, we are building something that is meaningful for us or for other people involved (eg. the guests of our dinner).

<p align=center>
<img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/Man-Thinking.svg">
</p>

The more things we setup the more **rich and complex** will be our final result, having always in mind our main goals: a pleasant dinner with our friends, a comfortable house to live or helping other people **work better and in less time** with Microsoft Lists!

### Formatting in Microsoft Lists: a communication process
So if we can do all of those things in real life as mentioned in the examples above, how can we transform our decisions, tastes and user needs in a list? We'll have to use a sort of **communication** to talk with Microsoft servers and tell them what we want to do. And like any communication process, "_language_" is involved with its own **grammar**, a specific **medium** and the **allowed content** to be delivered.

<p align=center>
<img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/JSON-Process.svg">
</p>

Therefore, when we use JSON formatting in Microsoft Lists, we are basically communicating a **set of properly organized instructions**, based on some [basic rules](https://techcommunity.microsoft.com/t5/microsoft-365-pnp-blog/introduction-to-json/ba-p/2049369) JSON is composed of. In return, what we get as a "reply" by Microsoft servers is a visual implementation of those instructions: our list formatted with a layout, appearance and funcionalities we consider meaningful and necessary for our needs. The more long and complex is our set of instructions, the more visually rich will be our final result.

### JSON in Microsoft Lists formatting
Ok, let's say we have learned the fundamentals (grammar) of JSON and now we want to ask Microsoft server to add this stuff, then add this other one and so on... well, as you may have noticed [in Microsoft Docs](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/column-formatting) you cannot write any instruction you want through JSON, but only those ones allowed by Microsoft. In other words, it's like choosing from a restaurant menù: yes, we can order as much as we want but only the dishes a restaurant is available to deliver to our table, according to its menù.

<br>
<p align="center">
<i><b>Ok, but then what's the content we can add in JSON???</b></i>
</p>
<br>
Well, as described in Microsoft Docs, there are a lot of **allowed things** we can write in Microsoft Lists JSON. For example, let's take the preview showed above:

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/List-Example.png" width="65%" height="65%">
</p>

This is a pretty basic example of column formatting, where each cell of a column has the same appearance, other than the text content. Yes, of course we could get this result just by using the wizard user interface. **But**, if we switch to the advanced formatting interface, we can see the corresponding JSON, _pre-built_ for us by Microsoft Lists application. So, let's have a look at the JSON structure with a visual overview (click or tap for full scale view):
<br>
<br>
<a href="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/JSON-Structure.png"><img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/JSON-Structure-Zoom.png"></a>
<br>
<br>
### JSON main components descriptions
Taking the example image displayed above as a reference, here is a short description of each coloured part of our JSON code:
<br>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Bracket-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Schema-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/ElmType-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Style-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">
<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Attributes-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">
<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/TxtContent-Part.svg"></a>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
</p>
<br>
<p align="left">