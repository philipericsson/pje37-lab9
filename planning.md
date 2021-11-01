# Form Feedback Design
> Include a sketch of your form feedback.

![Form Design 1](formdesign.png)

# Form Feedback Interactivity Critique
> Explain how your the form feedback interactivity design employs each interactivity design principle.

- Affordances

    Affordances provide strong clues for the operation of things. My affordances are the red icons and the text underneath a particular portion that is not filled in correctly.

- Visibility

    Visibility is about making important parts visible. Both the ! icon and the text will be in red. This makes it visible and clear where the user needs to edit responses.

- Feedback

    Feedback gives each action an immediate and obvious effect. My feedback is that the icons and note text only shows up once the pre-order button is clicked and there is a problem with the user's submission, hence providing feedback right away.

- Familiarity

    I feel like this is a rather typical design pattern. Highlight underneath a certain portion where something is incorrect.


# Form Feedback HTML + CSS Plan
> Provide your plan for the HTML + CSS you need for the form feedback interactivity.
> This may be a sketch or written text.

TODO

```css
TODO: display: none;
```
![Form Design 2](formcsshtmldesign.png)

# Form Feedback: Event Pseudocode Plan
> Write a pseudocode plan for handling the submit event and how to change your HTML elements using CSS classes once the event has occurred.

```
Before #button is clicked:
"alertname", "alertemail", "alerttickets", and "alertlocation" be .hidden.
After #button is clicked:
check if valid response by looking at rules like spaces in full name, at sign in email, etc.
remove the proper ids from the being .hidden if there is something incorrect with what the user entered.
For example, if name and email is wrong, do not make "alertname" and "alertemail" .hidden.
```
