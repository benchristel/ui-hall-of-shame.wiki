This is an extremely common antipattern. Here, I'm going to pick on iTerm2, which is usually very good, but in this case exemplifies not only the antipattern but also the absurd marketing copy that often accompanies such things.

Here's a screenshot from iTerm2's website:

<img src="https://user-images.githubusercontent.com/693920/191587514-822f48a9-56da-418b-afc4-ebaf48c21f33.png" alt="screenshot of iTerm2's website" width="700px"/>

The copy reads, in part:

> iTerm2 comes with a robust find-on-page feature. The UI stays out of the way...

The absurd part is the claim that "the UI stays out of the way". The search field is _in_ the way—covering the very content you want to search—and there is no way to move it _out_ of the way. Admittedly, this is rarely an issue in practice, since you can usually scroll so the content you want to see is not behind the search field. However, that doesn't work if the content you care about appears on the first line of output, since there's no way to scroll above that.

## How to do it right

### Visual Studio Code

Visual Studio Code gets this right. There, when the search field is shown, extra padding gets added to the top of the content so you can scroll the first line out of the way of the search field.

<img src="https://user-images.githubusercontent.com/693920/191588816-33289f84-206e-45d7-9d07-8c9e4e0e1c10.png" alt="screenshot of visual studio code" width="700px"/>

### Firefox

Firefox also gets this right, using a different design. Its search form is a full-width footer that sits below the page content.

<p><img width="420" alt="Screen Shot 2022-09-21 at 12 07 13 PM" src="https://user-images.githubusercontent.com/693920/191589663-6972e3b5-171a-44e3-8715-4d48c57be897.png"></p>