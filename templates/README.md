# Card templates from the demo

These are the card templates and styling of the two note types built in the demo, copied exactly from the demo collection (Anki 26.11). They use Anki's default styling, because the demo didn't change it.

## Enzyme (`enzyme/`)

Made by cloning **Basic** and renaming the copy **Enzyme**. Fields, in order: **Enzyme**, **Function**, **Location**, **Substrate**. It has two card types, so one note makes two cards.

| Card type | Front | Back |
| --- | --- | --- |
| Card 1 | `card-1-front.html`: `{{Enzyme}}` | `card-1-back.html`: `{{FrontSide}}<hr id=answer>{{Function}}<br>{{Location}}<br>{{Substrate}}` |
| Card 2 | `card-2-front.html`: `{{Function}}` | `card-2-back.html`: `{{FrontSide}}<hr id=answer>{{Enzyme}}` |

Card 1 shows the enzyme and asks for its function (plus location and substrate). Card 2 shows the function and asks for the enzyme.

## Enzyme Typed (`enzyme-typed/`)

Made by cloning **Enzyme** and renaming the copy **Enzyme Typed**, so the original Enzyme cards stayed the same. It has the same four fields. In the demo, **Card 1** was removed, which leaves only **Card 2**. That card type kept its original name, "Card 2".

| Card type | Front | Back |
| --- | --- | --- |
| Card 2 | `card-2-front.html`: `{{Function}}<br><br>{{type:Enzyme}}` | `card-2-back.html`: `{{FrontSide}}<hr id=answer>{{Enzyme}}` |

`{{type:Enzyme}}` adds a box where you type the enzyme name. After you answer, Anki compares what you typed with the Enzyme field.

## Styling

`enzyme/styling.css` and `enzyme-typed/styling.css` are identical. This is Anki's default card styling:

```css
.card {
    font-family: arial;
    font-size: 20px;
    line-height: 1.5;
    text-align: center;
    color: black;
    background-color: white;
}
```

## How to reuse these templates

1. In Anki, open **Tools > Manage Note Types**, click **Add**, choose **Clone: Basic**, click **OK**, and name the copy **Enzyme**.
2. Select **Enzyme**, click **Fields**, and rename **Front** to **Enzyme** and **Back** to **Function**. Then use **Add** to add **Location** and **Substrate**, in that order.
3. Click **Cards**. Paste the matching front, back, and styling text from `enzyme/` into the **Front Template**, **Back Template**, and **Styling** boxes. Use the **+** button at the top right of the Cards window to add **Card 2**.
4. For the typed version, click **Add** in Manage Note Types, choose **Clone: Enzyme**, name the copy **Enzyme Typed**, open **Cards**, remove **Card 1** with the options menu, and paste in the templates from `enzyme-typed/`.

If you'd rather skip these steps, import `demo-files/biology-enzymes-demo.apkg`, which already contains both note types.

## Advanced cards (`advanced/`)

See [`advanced/advanced-cards.md`](advanced/advanced-cards.md) for the cloze text and the image occlusion setup used in the demo.
