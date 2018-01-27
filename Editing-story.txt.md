## Pages

`story.txt` defines a list of pages. Pages must be numbered, and the numbers must start at 1.

```
page 1:

end

page 2:

end
```

From there, you can fill these pages with text, choices, and so on. Keep reading to find out how!

## Indentation

I have strict indentation rules for two reasons: it makes it much easier to parse individual lines, and it keeps `story.txt` looking clean and organized.

* Page headers (ex. `page 1:`) must be in the very first tab alignment, as seen above. Same with their associated `end` line.
* All sub-lines within a page _must_ be prefixed by a single tab character, as seen below. *Absolutely no spaces.* No 4-space tabs, and _especially_ no 2 (or 3)-space tabs. I hate those.
* Line headers (ex. `text:`) must be followed by a space, and conditionals at the end of the line must be prefixed by a space.

I'll show examples below. Please note that I am forced to use spaces instead of tabs while editing this wiki page.

## Text

If you want to write something to be displayed on the page, use the `text` header.

```
page 1:
    text: Once upon a time
end
```

This will create a page with a single line of text that says "Once upon a time".

Writing `    text:Once upon a time` will fail. As mentioned above, the spacing is mandatory. Note that writing the same thing but with two spaces after `text:` will result in a page that opens with "` `Once upon a time".

Text is concatenated, so having two lines like this:

```
page 1:
    text: Once upon a time
    text:  there was a little man
end
```

will result in a page that says "Once upon a time there was a little man" on one line. If you want to add a line break, simply write "\n" where you want the break to occur. For example: `Once upon a time`
`\n`
`there was a little man`.

## Background images

Pages can have background images displayed behind the text to increase the reader's immersion. Currently, only `.png` files are supported. Use the `image` header to add a background image to the page:

`    image: path/to/img.png`

You can list multiple images, and the page will cycle through them.

```    
image: image1.png
image: image2.png
```

## Background audio

As well as images, you can also include audio files in your page. Currently, only `.wav` and `.ogg` files are supported, but using `.ogg` is preferred due to the small file sizes. When the page is loaded, it will begin playing the audio tracks you specify. To have a track play on repeat (until the next page, of course), use the `audioloop` header.

`    audio: path/to/audio.ogg`

`    audioloop: path/to/audio.ogg`

Similar to images, you can list multiple audio files. The page will play them at the same time, overlapping.

```
audioloop: sadsong.ogg
audioloop: rain.ogg
```

## Next

The `next` header is used to link to the next page.

Simply type:

```
page 1:
    next -> 2: Continue
end
```

and you'll get a nice button in the corner labelled "Continue" that takes the player to page 2 when pressed. The single spacing around the arrow operator (`->`) is mandatory. The arrow operator indicates a link to the specified page number and is used by a few other header types.

## Choices

To give the player a choice after reading a page, use the `choice` header. This header is different from `next` because you are defining a page to link to if the choice is selected, and you can list multiple choices.

Suppose on page 1 you want the player to go either left or right. Going left takes them to page 2, and going right takes them to page 3. Just write:

```
page 1:
    choice -> 2: Go left
    choice -> 3: Go right
end
```

You can give the player only one choice but there is not much of a reason to do so. You can define a next page alongside choices, but there's no reason to do that either.

### Timed choices

Some choices are time sensitive. Using the `timer` header, you can define the number of seconds given to make the choice, and what page the game defaults to if time runs out and no choice is made.

```
page 1:
    choice -> 2: Go left
    choice -> 3: Go right
    timer -> 4: 15.5
end
```

The example above gives the player 15.5 seconds to pick either left or right, or else it will default to page 4 (whatever that is). Decimal numbers must be explicit in their definitions. For example, `0.5` is allowed but `.5` is not. There is no special reason for this other than I am lazy.

## Conditionals

Sometimes you only want to show a choice or a line of dialogue if the player has (or hasn't) made a certain choice. When a choice is made (through player interaction or a timeout), it is recorded in the game. Choices are not zero-indexed, so the first (1st) choice on a page is always the one first defined.

To reference the first choice on the first page, for example, write this: `p1c1`. To ensure that a line is only added if that choice has been made, add `[p1c1]` to the end of it. For example:

`    text: You chose the first choice on the first page. [p1c1]`

You can list multiple choices within the brackets, separated by commas. This functions as an OR statement:

`    text: You chose the first choice on the first page OR the second. [p1c1, p2c1]`

You can add another set of brackets, with more choices listed in them. This functions as an AND statement:

`    text: You chose the first choice on page 1 AND 2. [p1c1] [p2c1]`

`    text: You chose either the first or second choice on page 1, AND the first choice on the second page. [p1c1, p1c2] [p2c1]`

You can also consider whether a choice has NOT been made:

`    text: You did not choose the first choice on the first page. [!p1c1]`

`    text: On both page 1 and 2, you did not choose choice 1. [!p1c1, !p2c1]`

Lastly, if no choice was made on a page, the game will store this as "choice 0" for that page. You can therefore check if no choice was made (on the first page, for example) by writing `[p1c0]`, or if ANY choice was made by writing `[!p1c0]`.

Keep in mind the spacing requirements. The opening conditional brackets _must_ be prefixed by a single space.

I do not have OR functionality implemented yet.

## Variables

You can use the `set` and `get` headers to store and retrieve global variables. `set` follows the same rules as the above headers, but `get` can be used anywhere as long as it is used within the scope of a page (you cannot write anything outside of the pages).

Setting variable `name` to `Albert`: `    set<name>: Albert`

Using `name` in a page (example): `    text: My name is get<name>!`

When page 1 is loaded, for example, the game looks for it in `story.txt`. When it finds `page 1:`, it parses each subsequent line until `end` is reached. The following snippet will set `name` to `Vince` when page 1 is loaded, and then display it on the page.

```
page 1:
    set<name>: Vince
    text: My name is get<name>!
end
```

Remember: variables are global, so other pages are able to access `name`.

### Advanced `get`

The game replaces any instance of `get` with the value of the specified variable. This means it can even be used with syntax:

```
page 1:
    set<header>: text
    get<header>: Hello!
end
```

The variable `header` is set to `text`, and `get<header>` is changed to `text` before the line is parsed. The result is a page that displays "Hello!".

You can also nest `get` functions. The game will start with the innermost `get`. For example:

```
page 1:
    set<var>: playername
    set<playername>: Albert
    text: My name is get<get<var>>!
end
```

`get<`
`get<var>`
`>` is replaced with `get<`
`playername`
`>`, which is replaced with `Albert`. The result is a page that displays "My name is Albert!".

## Input

Now that you can set and retrieve variables, it seems fitting that you will sometimes need the player to enter their own values, like when they enter their name. The `input` header addresses this problem, and it combines all of the syntax introduced above, namely `<>` brackets and the `->` operator.

When you use the `input` header, it tells the game to display a textbox for the player to type in. You can customize this in 3 ways: you can change the variable name the player input is stored as, set the page to link to when the player presses ENTER, and change the text shown in the box when nothing has been typed.

As an example, if you want to give the player a textbox to enter their name, and then send them to page 2, you might write something like this: `input<name> -> 2: Enter your name`.

`Enter your name` is the text shown when nothing is typed, and is entirely optional.