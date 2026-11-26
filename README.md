# Mathieu’s Korean Grammar Deck

## Table of Contents

- [Download](#-download)
- [Korean Grammar Deck](#korean-grammar-deck)
- [User Configuration](#user-configuration)
  - [Optional Glassmorphism (CSS)](#optional-glassmorphism-css)
- [Feedback](#feedback)
- [Credits](#credits)



##  Download

### [Ankiweb](https://ankiweb.net/shared/info/367877479) - [Google Drive](https://drive.google.com/file/d/1dVl-IAjqkV1wrwWtc2UdZ7jpZtOeUA3B/view?usp=drive_link)   


The deck on AnkiWeb can be temporarily unavailable. After each update, it takes up to 24 hours for the deck to be available again. 
In the meantime, you can download it from Google Drive - it will always be the most recent version. 

If you like the deck and want to show some support, you can rate it on Ankiweb and give the GitHub repo a star, Thank you ❤️

### Updating the decks

<details>
<summary>Click here to see how to update the decks</summary>

<br>

How to update:

1. Download the latest `.apkg` versions of the decks  
2. Double-click them to import into Anki  
3. Select "Merge Note Types" when prompted  

Anki will update the card templates automatically.

Don't worry: Re-importing the decks preserves your progress and scheduling. You won't lose any reviews!

</details>


<p align="center">
  Front example
</p>

<p align="center"> <img src="korean/grammar/screenshots/altfront1.png" alt="Front Example"> </p>


<p align="center">
  Back example
</p>

<p align="center"> <img src="korean/grammar/screenshots/altback1_3.png" alt="Back Example"> </p>



### Content Sources

- Korean Grammar in Use (KGIU): Complete coverage of all grammar points from Beginner, Intermediate, and Advanced levels
- Kimchi Reader: Every grammar points from the Kimchi Reader Grammar section
- Combined sentence pool: All example sentences from both sources are included

---

### Card Features

#### Front Side
- Displays a random example sentence from the card's sentence pool
- Uses a randomly selected font for variety
- Displays the grammar point with a spoiler (removed by default on certain early cards to reduce ambiguity for beginners). Note that you can entirely customize the behavior of the grammar point shown on the front (e.g., to have it on top with no spoiler and focus the review on that). For more information, see the [User Configuration](#user-configuration) section.

#### Back Side
- Shows the same randomly selected sentence at the top
- Displays the focused grammar point and its meaning
- Lists all other available sentences in the "All examples" section

- Full Korean Grammar in Use lesson content and Kimchi Reader content included in their  respective Details section
- Additional sections: related grammar points and comparisons
- Each card has a tag indicating its KGIU book level: *Beginner*, *Intermediate*, or *Advanced*
and Frequency badge from Kimchi Reader.
- You can click on any highlighted grammar point, which will take you directly to the corresponding [Kimchi Reader grammar page](https://kimchi-reader.app/grammar) or [Korean Grammar in Use page](https://sayhikorean.blogspot.com/2018/10/korean-grammar-in-use-beginner.html) 

---

### Card Structure

#### One Card Per Meaning
- If a grammar point has three different meanings, the deck contains three separate cards
- Each card has its own specific set of example sentences

#### Three Types of Cards
1. Merged: Grammar points that exist in both KGIU and Kimchi Reader
2. Korean Grammar in Use only: Points unique to KGIU
3. Kimchi Reader only: Points unique to Kimchi Reader

> 💡 Tip: If you want to use only one source, you can hide one side on the merged cards and suspend the "Only" cards from the source you don't want (see the [User Configuration](#user-configuration) section).

---

### Deck Organization

- Primary order: Follows the Korean Grammar in Use lesson order
- Kimchi Reader–only cards: Mixed into the KGIU lesson order based on:
  - Frequency of usage
  - Relation to KGIU grammar points


### Study recommendation

My personal recommendation is to study no more than 2–3 new cards per day, alongside your normal reviews.  
At this pace, you will have seen all the cards in approximately 143–214 days (427 cards total).

If you already know the early grammar points, I recommend going through them quickly during the first few days or suspending them.

There are many more details about this deck, including tags, user configuration, structure, and how it was built.  
For full documentation, see the dedicated README:  
👉 [Deck README](https://github.com/marbaret/anki-decks/blob/main/korean/grammar/README.md)
👉 [How to add examples](https://github.com/marbaret/anki-decks/blob/main/korean/grammar/adding_examples/README.md) 


## User Configuration

The deck include a USER CONFIGURATION AREA directly inside the Front and Back JavaScript of the cards.     

This section allows you to customize the deck behavior and appearance (for example: display options, fonts, or other variables).    

Additionally, in the Styling (CSS) section, you'll find easily editable variables at the top that allow you to change the appearance of everything.

To modify it:

1. Open Anki
2. Go to Browse → select the deck
3. Click Cards…
4. Edit the values inside the USER CONFIGURATION AREA in the Front and/or Back JavaScript

### Configuration preview

<img src="korean/grammar/screenshots/config1.jpg">

### Optional Glassmorphism (CSS)

The card styling includes an optional glassmorphism effect that can be enabled or adjusted directly in the CSS.  
It can look great when used with a background image.

To configure it:

1. Open Cards… in Anki
2. Go to the Styling (CSS) section
3. Delete start and end comment in the first section <em>GLASSMORPHISM OPTION</em>

How to configure

<img src="korean/grammar/screenshots/config2.jpg">

Visual result (with external background)

<img src="korean/grammar/screenshots/glassmorphism.png">


## Credits

This deck has been created using the GitHub repo from [Kimchi Reader's](https://kimchi-reader.app/grammar) grammar section.  
And all the lesson from Korean Grammar in Use books.

- [Kimchi Reader Grammar page](https://kimchi-reader.app/grammar)   
- [Kimchi Reader Grammar GitHub repo](https://github.com/Alaanor/kimchi-grammar) 

### Disclaimer

I am not the creator of Kimchi Reader, and the Grammar page was not originally created to serve as a structured language course or a series of lessons.

## Feedback

If you have any questions, suggestions, or issues, don’t hesitate to contact me on Discord: **.mathieu_**

I welcome all suggestions and feedback, and I'll do my best to correct any errors you find.

## License

This project is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).  
See the <code>LICENSE</code> file for full details.
