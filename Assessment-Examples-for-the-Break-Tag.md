# SSML Examples for the Break Tag

The SSML break tag is a useful tool for controlling the timing and rhythm of speech synthesis. Unlike punctuation, which only provides a limited range of pauses based on linguistic rules, the break tag allows the developer to specify the exact duration and strength of the pause. This can create more natural and expressive speech output, especially in scenarios where punctuation is not sufficient or appropriate, such as in the case of text-to-speech output for screen readers. In assessments, the accurate presentation of text-to-speech output is critical so that the focus is on the construct being measured and not on the test takers' ability to decipher content that, at the least, is poorly announced and, at most, very difficult to decipher to the point where it is a struggle to even answer a question.
Consider the following examples for the break tag in assessments based on using Amazon Polly.

## Example 1: Pausing with Various Lengths

A longer pause after “The passage is primarily concerned with” than after “Question 1” is needed. Note that the prosody volume attribute is used as well to provide emphasis.

```xml
<speak> 
The passage is primarily concerned with
<break time="1s"/>
<prosody volume="x-loud">
Question 1.
</prosody>
<break time=".5s"/>
```

## Example 2: Heading Levels

When the same track has different heading levels, longer pauses between some sections in the same track are needed. If the script looks like this:

> Test ABC.
> Information for test takers:
> 1) information 1
> 2) information 2
> 3) information 3.

A longer break between “Test ABC” and “information for test takers” than there is between “Information for test takers” and points 1, 2 and 3 is desirable.  This is achieved through the use of the `<break time="Xs"/>` tag

## Example 3: Math content

In this case, it is necessary to control how long a break is within the same content so that there is a distinction between the parts. The use of punctuation for these breaks would not suffice as the breaks would all be of the same length and might not be long enough.

```xml
the fraction with numerator 1 <break time=".5s"/> and denominator 2, end fraction, <break time="1s"/>, plus the fraction with numerator 2<break time=".5s"/> and denominator 3
```

## Example 4: Response Options

For the response options, it is often hard to differentiate between B, C, D and E.  They often sound the same.  This also changes based on the content that follows.
Here we use a combination of the volume and break tags, as well as a comma between “option” and the letter of the response option.

```xml
<prosody volume="x-loud"> Option, A.</prosody>
<break time="1s"/>
<prosody volume="x-loud"> Option, B.</prosody>
<break time="1s"/>
<prosody volume="x-loud"> Option, C.</prosody>
<break time="1s"/>
<prosody volume="x-loud"> Option, D.</prosody>
<break time="1s"/>
<prosody volume="x-loud"> Option, E.</prosody>
<break time="1s"/>
```

Occasionally, the content of that follows an option still makes it difficult to differentiate the option letters.  In those cases we would add an additional break tag around the option letter or see if the voicing could be improved by manipulating the letter (ie, “D” to “Dee” or “B” to “Bee” etc”).  We could also try adding break tags around the letter. Note that the prosody volume attribute is also used.

```xml
<prosody volume="x-loud"> Option, <break time=".5s"/> D.</prosody>
<break time="1s"/>
```

Or

```xml
<prosody volume="x-loud"> Option, D. <break time=".5s"/> </prosody>
<break time="1s"/>
```

## Example 5: Letters

If the say-as-letters option is not available, the break tag can be used. In some cases, the pause created by using punctuation is not sufficient, and the letters announce too quickly. Here we use the break tag between each letter. Note that many assessments test spelling where words need to be announced letter-by-letter.

```xml
H <break time=".5s"/>O <break time=".5s"/>R <break time=".5s"/>S <break time=".5s"/>E <break time=".5s"/>
```