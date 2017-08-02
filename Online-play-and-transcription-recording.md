This document describes how the online-play and automated-transcription features of the IFComp web app work.

All this is implemented by the IFComp::Controller::Play and IFComp::Schema::Result::Entry modules in the source code, if you wish to dive in more deeply (or contemplate changing this behavior).

## How "play online" works

During the judging period, the ballot page (found at the URI path `/ballot`) will display a "Play Online" button for any entry that has a "play file". The value of this file is set by the app itself, based on the contents of entry's _content_ directory. The play file is always just an HTML page, and the Play Online button, if present, simply redirects to it.

In general, the app chooses a given entry's play file (or lack thereof) based on this logic:

1. If there is a file on the top of the content directory named "index.html", choose that.

1. If there is a single HTML file in the top of the content directory, choose that.

1. If none of the previous apply, give up; we won't offer a play-online function for this game.

Entries always offer a Download button from the ballot, regardless of the presence of a play file (or any other criteria).

## How transcription-recording works

The web app processes entries uploaded as either "naked" Glulx or Zcode files, or Parchment- or Glulx-using websites, so that they can use the app's automated transcription-recording service. ([Learn more about this processing.](https://github.com/iftechfoundation/ifcomp/wiki/IFComp-Game-file-management#how-entry-content-gets-processed))

For Z-Code games, this service works by loading `root/static/interpreter/transcript_reocorder/if-recorder.js` into the browser alongside the interpreter. As the comment at the top of that file shows, this is a copy of [Juhana Leinonen's if-recorder software](https://github.com/juhana/if-recorder).

For Glulx games, it passes additional configuration directives to the app's own copy of Quixe such that transcripts are activated.

In either case, with every line of Parchment or Quixe input or output, the interpreter calls `/play/$ENTRY_ID/transcribe` (where $ENTRY_ID is the database ID of the entry at hand), attaching a JSON data object describing the input-or-output. The app reacts to this call by inserting a row into the "transcripts" table in the database. The data structures that Parchment and Quixe pass in are different from one another, but the web app can read either flavor just fine.

Once an entry has collected some transcriptions, its author can read them (dynamically translated into clean and readable HTML) by visiting their own entry-management page on the app.

### Transcription FAQ

* **Why is this written to a database, and not a nice plain textfile or something? Isn't this terribly inefficient, especially since the data's never modified, and comp games get a *ton* of play and attention during judging, and authors only want to read the final text anyway?**

    I think I liked databases in 2014 more than I do in 2017. Also, this was carrying over the way it was done in the app's previoys (pre-2014) iteration, under different management.

    Yes, this too could stand to be improved (and simplified).