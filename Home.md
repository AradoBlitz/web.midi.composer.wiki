## What is it?
This is simple MIDI synthesizer which allows user compose and play melody.

## Why I do that?
Some times for my is vary interesting how my favourite melody is composed. In the Internet a lot of note sheets and I need a tool which I can use to play that note sheets. Another reason is learning Java Sound API.
## How it work?
I proposed use it in such way:

1. I search note sheet with melody intresting melody.

2. Using picture I get information what this note and to which octave the note belongs: 

![](http://www.akgitara.ru/sections/guitar_play/images/pianorow.gif)

3. Using this table I find a MIDI code of note:

![](http://habrastorage.org/getpro/habr/post_images/ce4/d3d/a97/ce4d3da97b929becb8a0b011becadff1.jpg)

4. Than I set duratation for each notes. Push compile button and listening created MIDI file by clicking play link.

## Resources which helps me
* [Воспроизведение MIDI звуков на языке JAVA](http://habrahabr.ru/post/211480/) - gets me introduction to Java Sound API. I composed my first melodies using this guide. Also I use table of notes and it's codes from this resource as input notes tool.
* [Игра на гитаре](http://www.akgitara.ru/guitar_play/page2/) - page from this resource gets me understanding how read a note notation. Also I use one picture from that resourse on my page which helps convert note to MIDI code.
* [Creating a Sequence](http://www.jsresources.org/examples/CreateSequence.java.html) - shows how to construct MIDI byte array.
* [Introduction to Sequencers](https://docs.oracle.com/javase/tutorial/sound/MIDI-seq-intro.html) - part with name MidiEvents and Ticks got me understanding what is MIDI tick.
* [The 100% JavaScript MIDI Player using W3C Web Audio](http://www.midijs.net/) This is JavaScipt player which play composed MIDI files.
