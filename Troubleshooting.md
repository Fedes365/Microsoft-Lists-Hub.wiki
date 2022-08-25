<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>
<h4 align="left">In this section you can find solutions and explanations for some of the <ins>most common</ins> issues/mistakes related to Microsoft Lists JSON formatting and its advanced features. Please, keep in mind this is not a discussion board or help desk. Issues not listed in this section can be discussed in <a href="https://techcommunity.microsoft.com/t5/sharepoint/bd-p/SharePoint_General">Microsoft Community</a>. This section will be constantly updated.</h4>
<br>
Click or tap on the explanation title to expand.
<br>
<br>

| 🔴 **After adding a JSON code into the advanced formatting box, the message <b>` Please enter valid formatting JSON` </b> appeared.**|
|:-----------------|
|<details><summary>**Explanation**</summary>This message appears frequently because there is some mistake related to JSON "**grammar**". One of the cool thing about JSON is the fact it relies on writing standards about brackets, commas, quote marks etc. On the other hand, it requires **precision** when it comes to write something. For example writing <b>` "elmType": div` </b> (wrong) is not the same of writing <b> `"elmType": "div"` </b> (correct). Check your code by using the right side code navigation bar, where some red dots will appear if there are code mistakes. Alternatively, you could use a [JSON Formatter](https://jsonformatter.org/): paste your code into the left box and click on "Validate" button to check for possible mistakes shown in the right box.</details>|
||

<br>

| 🔴 **A class is not applied after adding it into a JSON code.**                            |
|:-----------------|
|<details><summary>**Explanation**</summary> There are <b>at least</b> 3 possible reasons about a class having no effect:<br>1. The class exists but isn't written correctly (check [HERE](https://zerg00s.github.io/sp-modern-classes/)) <br>2. The class simply doesn't exist (again, check [HERE](https://zerg00s.github.io/sp-modern-classes/))<br>3. A conflicting style has been already applied. In this case, it's important to remember that a style (for example <b> `"background-color": "green"` </b>) always <b>"wins"</b> against a class (for example <b> `"class": "sp-css-backgroundColor-BgBlue"` </b>).
||</details>

<br>

| 🔴 **When <b> `"txtContent": "[$Your_Column_Name]"` </b> is applied, the content of a specific column doesn't appear in a view.**     |
|:-----------------|
|<details><summary>**Explanation**</summary> This issue is pretty common when [custom views](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/view-formatting) are built through JSON and its occurrence is more frequent than you may think. As we know, a new list always comes with a default _out of the box_ view called <b> `"All items"` </b> (your native language UI has a corresponding translation). Since new columns can be added only through standard views like the default one, they could be missing in any new custom view. In this case, planning what fiels/columns will be used in a Lists solution would be a good practice... <b>but</b> things don't always go according to plan! So, have a look at your list advanced settings (gear icon at the top righ corner) to check if one or more columns are missing in your new custom view.<br>Another common mistake may occur when you copy a JSON template shared by [other people](https://github.com/Fedes365/Microsoft-Lists-Hub/wiki/Meet-the-Experts) and you forget to replace the columns' internal names with yours. For example, let's say that a JSON template code has "STATUS" column display name, which has "STATUS" as its corresponding internal name. The JSON code template you saw refers to that column with <b> `"txtContent": "[$STATUS]"` </b>. Now, if you created a new list with a column having a different (display) name, let's say "TICKET STATUS", then it would have also a different <b>internal name</b>, such as "TICKETSTATUS". Therefore, what initially was in the JSON template will have to be replaced with <b> `"txtContent": "[$TICKETSTATUS]"` </b>. In conclusion, including a column in list view to use in JSON is mandatory as well as the internal names in a JSON code. Having a look at a list's advanced settings is always a good practice and in our example, if you click on a column name you'll find out what its internal name is in your browser address bar (image below):<br><br><img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/Troubleshooting/Internal-Name.png">
||</details>

<br>

| 🔴 **(COMING SOON)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**|
|:-----------------|
|<details><summary>**Explanation**</summary><br>Heading<br> <img src="https://github.com/Fedes365/Microsoft-Lists-Hub/blob/main/Introduction-Card.svg" width="20%"> </details> |
||

<br>
<br>
<br>

***

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/Fedes365/Microsoft-Lists-Hub/wiki/Troubleshooting#in-this-section-you-can-find-solutions-and-explanations-for-some-of-the-most-common-issuesmistakes-related-to-microsoft-lists-json-formatting-and-its-advanced-features-please-keep-in-mind-this-is-not-a-discussion-board-or-help-desk-issues-not-listed-in-this-section-can-be-discussed-in-microsoft-community"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Top-Button.svg" width="15%" height="15%"></a>
</p>