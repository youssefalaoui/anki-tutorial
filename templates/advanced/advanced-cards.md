# Advanced cards from the demo

These cards live in the deck **Biology::Advanced**, which was created in the demo as a separate deck for the advanced examples.

## Cloze deletion

- Note type: **Cloze** (built in, unchanged)
- Deck: Biology::Advanced
- Text field:

```text
Enzymes lower the {{c1::activation energy}} of a reaction.
```

- Back Extra field: empty

On the front, the card shows "Enzymes lower the [...] of a reaction." The answer reveals "activation energy".

To make one yourself: click **Add**, choose the **Cloze** note type, type the sentence, select the words "activation energy", and click the cloze button (or press Ctrl+Shift+C on Windows and Linux, Cmd+Shift+C on macOS).

## Image occlusion

- Note type: **Image Occlusion** (built in, unchanged)
- Deck: Biology::Advanced
- Image: [`../../demo-files/enzyme-diagram.png`](../../demo-files/enzyme-diagram.png)
- Mode: **Hide One, Guess One** (only one label is covered at a time, and the others stay visible)
- Masks: three rectangles, one over each of the labels **Active site**, **Substrate**, and **Products**
- Header, Back Extra, and Comments fields: empty
- Result: three cards, one for each label

The masks are stored in the note's Occlusion field like this (positions are fractions of the image width and height):

```text
{{c1::image-occlusion:rect:left=.0093:top=.1802:width=.1385:height=.072}}
{{c2::image-occlusion:rect:left=.266:top=.1802:width=.1351:height=.072}}
{{c3::image-occlusion:rect:left=.8505:top=.1802:width=.1216:height=.072}}
```

You don't need to type this. In the image occlusion editor, draw a rectangle over each label and Anki writes it for you.

To make one yourself: click **Add**, choose **Image Occlusion**, load `enzyme-diagram.png`, draw a box over each of the three labels, choose **Hide One, Guess One**, and add the cards.

## Typed answer

- Note type: **Enzyme Typed** (see [`../enzyme-typed/`](../enzyme-typed/))
- Deck: Biology::Advanced
- Note: Enzyme `lipase`, Function `Breaks down fats into fatty acids and glycerol`, Location `Small intestine`, Substrate `Fats`
