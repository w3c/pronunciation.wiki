When speaking content from an HTML document it is desirable to have the audible, spoken content sounds as if a human speaker is reading it. Web content itself often includes visual cues as to how it should be interpreted such as lists and tables. It is also possible for the context to infer such cues based on context. This often requires the use of short delays in the spoken content.

# Use Cases

## Visual Cues

### Lists

A list in an HTML document implies a delay just by the face that it is a list between both any possible labeling of each list entry (e.g. 1, 2, 3...) and each of the list items. For example, imagine a list such as

My favorite things are
* my family
* eating
* my pets

Speaking all of this content serially without any form of delay would substantially alter its meaning. In a sentence a comma (which translates to a pause in speaking) can significantly alter the meaning of the sentence. We have that same issue with lists. Unfortunately, SSML along does not let us use HTML list semantics, so we require some alternate methods to let it know that such delays in the spoken content are necessary.

### Tables

A table in an HTML document is intended to concisely allow a group of categorized and related values to be presented. If we were to just extract the text content of a table and speak it then we would quickly lose these relationships. It may be desirable to decorate the spoken version of a table with indicators are to what is in a row and or column via the say-as attribute. It will also be desirable to provide delays in speaking the content in each of the table's cell to provide a clear, audible separation for said content.

### Mathematical Content

When speaking mathematical content we often add extra delays to clearly disambiguate the parts of the content and to provide some time for the parts of the content to be understand by the listener. If I am speaking a linear requestions such as "4x + 3 = 19" it is desirable that the "4x" and the "3" be separated with some extra time to assist with comprehension of the values versus being spoken as quickly as possible by a speech engine. Likewise, certain mathematical symbols lend themselves to both additional verbiage as well as delays during speech such as when using fractions. "20/3" might be spoken as "20 3rds", "20 over 3", "20 divided by 3" ... etc. and a short delay after the "20" is preferable.

## Contextual Cues

In education when measuring reading comprehension, we might want to have a story read to a student and then ask them questions about the story. For example, suppose we have something like

"Jimmy and Johnny were playing hide and seek. Jimmy hid while Johhny counted. '1 2 3 4 5 6 7 8 9 10 Ready or not here I come' exclaimed Johnny."

Speaking the numbers as quickly as possible is definitely not how a person would read them. Those familiar with hide and seek one might automatically read them ensuring that only one per second is spoken (perhaps even counting a bit faster during the latter numbers just like a child might). Regardless, it's certainly implied that we're not racing through the count down as it is meant to provide an adequate delay for the hider. This also raises the point that not only do we need the facility to insert a delay in spoken content, but we also need to be able to granularly control the length of the delay. Often, a fraction of a second might be sufficient, but in this case we're going to need an entire second between the numbers.

A scary or spooky story might also require delays. Often after a chilling thought it revealed in such a story a delay might be used to allow it to have time to sink in for the listener.

NOTE: disambiguation where one group gets information the other can't get without pausing/break.
ideas from https://www.thoughtco.com/pause-speech-and-writing-1691492 ?

## Thought Groups (without punctuation)

### Disambiguation

> The British / left waffles / on the Falkland Islands.
- The British people placed breakfast foods on the shores of the Falkland Islands.

> The British left / waffles / on the Falkland Islands.
- The left-wing political party of Britain is uncertain about the Falkland Islands.

[source](https://tfcs.baruch.cuny.edu/thought-groups/)

### Clarity (Time for Processing) and "Natural" (native) Speaker Patterns

> Last night, / I went / to the grocery store / to buy milk and bread, / but I left my wallet / at my apartment.

> 1. Stonehenge	/ is a prehistoric monument / built of massive stone pillars.		
> 2. The Great Wall of China / runs east and west / through Northern China.	
> 3. The pyramids of Egypt / served as tombs / for kings and queens.
> 4. Mount Fuji, / the highest mountain	in Japan, / is an active volcano.

[Source](https://scholarblogs.emory.edu/elsp505boldt/files/2012/10/8_Thought-groups_2012.pdf)		

## Teaching Punctuation

Provided audio, student applies punctuation to convey correct meaning.

> A woman without her man is nothing

> A woman: without her, Man is nothing.

NOTE: add examples (and categorize them) from https://www.thoughtco.com/syntactic-ambiguity-grammar-1692179

NOTE: we may need to communicate with AT vendors that the presence of pronunciation info (c/sh)ould be a hint to disable heuristics. This may not be possible in a given architecture. Where heuristics and author pronunciation collide, it could have poor results for some/all AT users. However, that would need to be an opt-in (e.g., Always, Ask first, Never).

