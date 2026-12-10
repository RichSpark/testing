# Image strip 1 for RichScribe section

In here: 
`/Users/alex/ab/testing/.github/README.md` 
I'm working on the main README for the public RichOS repo. 

And from line 328 there is currently a section that will present/explain RichScribe. 

The goal is to explain the benefits of RichScribe **at a glance** 
i.e. we want to show the benefits without the need for the user to read much. 

The first step to achieve that is to add an image strip on line 338 
that shows the ugly/unwanted text output both iPhone and Google have produced from the audio input I used in my testing. 

So, unlike the other image strips previously created for the GitHub README, 
this image strip will just contain plain text. 
Two plain text columns where the first has **iPhone:** as the headline and the second has **Google:** as the headline. 
And a vertical separator between those 2 columns. 
Light theme for this image strip i.e. light background, dark text. 

Here's the text output that was produced by the iPhone: 

```text
OK so for our presentation let’s include the breakdown will be container shipping market specifically mouse and actually let’s also add MSC and hub glory and highlight three things. One fleet size footage to share of the global capacity and three how freight rates have moved since 1989 no make that 1956.
```

So, that exact text goes into the first image strip column under the heading "iPhone:" 
and here's how that text needs to be marked up to instantly visually communicate that there's a lot of unwanted text within that iPhone sample: 

Red-pink semi-transparent rectangles over the following text parts: 

- `OK so f`
- `will be`
- `mouse`
- `and actually let’s also add`
- `hub glory`
- `One`
- `footage`
- `to`
- the second `three`
- `1989 no make that`

So, 10 semi-transparent red-pink rectangles over those text parts to indicate that they are wrong.

And additionally, red squiggly lines under the following text parts: 

- between "presentation" and the first "let’s" to indicate that there's a comma missing
- between "market" and "specifically" to indicate that there's a comma missing
- between "mouse" and "and" to indicate that there's a comma missing
- between "glory" and "and" to indicate that there's a period missing

Here's the text output that was produced by Google (for the second text column): 

```text
Ok so for our presentation let's include the breakdown of the container shipping market specifically Mars and actually let's also add MSC and hypogloid and highlight three things one fleet size forage to share of the global capacity and three how freight rates have moved since 1989 no make that 1956
```

So, that exact text goes into the second image strip column under the heading "Google:"
and here's how that text needs to be marked up here: 

Red-pink semi-transparent rectangles over the following text parts: 

- `Ok so f`
- `Mars`
- `and actually let's also add`
- `hypogloid`
- `one`
- `forage`
- `to`
- the second `three`
- `1989 no make that`

And additionally, red squiggly lines under the following text parts: 

- between "presentation" and the first "let's" to indicate that there's a comma missing
- between "market" and "specifically" to indicate that there's a comma missing
- between "Mars" and "and" to indicate that there's a comma missing
- between "hypogloid" and "and" to indicate that there's a period missing
