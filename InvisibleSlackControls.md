Slack hides the controls for browsing and creating channels until you hover your mouse over the element containing the button.

Here is what the sidebar looks like normally: no visible controls for adding a channel.

![slack channel sidebar showing the absence of an 'add' button](https://user-images.githubusercontent.com/693920/190929665-d6b18351-ef7d-4c20-801a-8d901ac9b726.png)

When you hover the cursor over the "Channels" heading, a couple controls appear:

![channel sidebar with an 'add' plus button and three dots menu](https://user-images.githubusercontent.com/693920/190929614-12aa538a-6333-4c1f-9a76-3122a8e853d9.png)

The kicker is that _there is a half-second delay_ before the controls show up. So you'd never accidentally discover them just by moving the cursor around the UI. You have to a) know they're there, and b) put your cursor in a not-clearly-demarcated region of the screen in order to get them to appear.

This is obviously terrible from a UI discoverability perspective, but it also hurts task efficiency. First you have to acquire a target of unclear size (the Channels heading) and then you have to acquire a second target, which _then_ leads to a dropdown menu enabling you to finally do what you want.

## A better design

The fix for this problem is trivial. Just show the controls all the time.

## Update, 2023-10-16

Since I originally wrote this page, Slack has ameliorated these issues. You can now click anywhere on the "Channels" heading to activate the dropdown, and there's no delay before the hover state.

Unhovered:

<img width="96" alt="Channels heading showing unhovered state" src="https://github.com/benchristel/ui-hall-of-shame/assets/693920/74cca08a-ab7b-4051-8358-85a7f2ccdc44">

Hovered:

<img width="105" alt="Channels heading showing hover state. A caret indicates that clicking will open a dropdown." src="https://github.com/benchristel/ui-hall-of-shame/assets/693920/c9fe35a0-d9ce-4e29-a8dc-c3219c44c750">
