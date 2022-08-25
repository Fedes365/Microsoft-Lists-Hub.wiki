<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>
<p align="center">
<img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Lab-Science.svg">
</p>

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

Well, as described in Microsoft Docs, there are a lot of **allowed things** we can write in Microsoft Lists JSON. For example, let's focus again to the preview showed above:

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/List-Example.png" width="65%" height="65%">
</p>

This is a pretty basic example of column formatting, where each cell of a column has the same appearance, other than the text content. Yes, of course we could get this result just by using the wizard user interface. **But**, if we switch to the advanced formatting interface, we can see the corresponding JSON, _pre-built_ for us by Microsoft Lists application and ready to be further customized. So, let's have a look at the JSON structure with a visual overview (click or tap for a full scale view):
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

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Bracket-Part.svg"> A JSON code **always** starts with a left bracket <b> `{` </b> and always ends with a right bracket <b> `}` </b>. JSON grammar requires using different types of brackets in other parts too (see the image above).
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Schema-Part.svg">A JSON schema is not exactly intuitive for end users, given that they won't directly interact with this part in Microsoft Lists. Generally speaking, a schema is defined as "_a powerful tool for validating the structure of JSON data_" ([LINK](https://json-schema.org/understanding-json-schema/)). When it comes to Microsoft Lists, a Schema is like a document where a seller keeps note of all the things he/she can offer to customers. When a user/customer asks for something through a JSON _grammatically_ correct, Microsoft server will check the Schema to determine if it can deliver the requested content or not.
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/ElmType-Part.svg"> With an [elmType](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#elmtype) we are telling Microsoft what type of object we want to display. For example, when furnishing our living room we could say "_I want a table here, a sofa there and a bookcase near the window_". We are basically deciding what objects to place in our room, while we can add more details about funcionalities and appearance through **attributes** and **style** (see below). As you can see in the illustration above, the JSON code makes use of one **div** elmType, which contains two other **span** elmTypes. Except for the _filepreview_ one, all the elmTypes allowed by Microsoft Lists corresponds to the **HTML tags**!
</p>
<br>
<p align="left">

<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Attributes-Part.svg">Each type of element (elmType) has specific [attributes](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#attributes) to setup its appearance or its behavior. For example, we can use [classes](https://zerg00s.github.io/sp-modern-classes/) to quickly apply a desired look or the <b> `href` </b> and <b> `target` </b> to make something clickable. 
</p>
<br>
<p align="left">
<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Style-Part.svg">The style property is the kingdom of "make-up" and our tastes and fantasy can create something useful and beautiful too! Microsoft Lists allows a lot of <a href="https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference"> style instructions</a> we can choose from. According to Microsoft Docs examples, you may have noticed that it's possible to setup the appearance both with classes and styles, so what's the difference? Well, classes are like "default styles" of a painting catalogue whereas you can apply a more specific color code in case you wanted a super custom painting for your living room.
</p>
<br>
<p align="left">
<img align="left" width="140" height="64" src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/TxtContent-Part.svg">"<i>An optional property that specifies the text content of the element specified by elmType</i>" (def. <a href="https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#txtcontent">HERE</a>). In other words, you can tell Microsoft what text to display. It could correspond to the underlying data or not. But wait... text displayed through <b>txtContent</b> could be different from the underlying data! For example, if an email address is filled in a column's field, we could prefer <b>display</b> a custom text, such as <b><i>Contact this user</i></b>. This is just an example of a little more advanced use of Microsoft Lists JSON formatting and its amazing feature!
</p>
<br>

### Try it yourself!
Do you want to give a try to JSON custom formatting? You could start with a basic example like the one illustrated above. Create a single line of text column named <b> `MYCOLUMN` </b>, copy and paste this <a href="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Trial.json">JSON code sample</a> into the advanced formatting box of your column.
<br>
<br>

***

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki/JSON-in-a-Nutshell#introduction"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Top-Button.svg" width="15%" height="15%"></a>
</p>