# Extended Abstract

The W3C Speech Synthesis Markup Language (SSML) is seeing growing use in consumer oriented products such as the Amazon Alexa and Google Home, and in speech-based services such as Microsoft Cortana. A key benefit of SSML is its use to improve the quality of spoken presentation. SSML enables content authors to control speech characteristics such as prosody and rate, pronunciation via phonetic text strings, pausing, numeric value handling, and other features. We at [Pronunciation Task Force](https://www.w3.org/WAI/pronunciation/) have identified the importance of SSML for ensuring pronunciation accuracy in the context of educational assessment and learning materials, and proposed that it was now time for the assistive technology community to look at ways to enhance the quality of content spoken by Text to Speech Synthesizers (TTS). In lieu of standards-based alternatives, SSML remains the only viable technical standard.

We have worked to provide normative specifications and best practice guidance so that text-to-speech (TTS) synthesis can properly pronounce HTML content. TTS has long been used by screen readers and other assistive technologies for people with disabilities. TTS is now also widely used in popular applications such as voice assistants. Yet today there is no way for content creators to markup HTML content so it is correctly and consistently spoken by all commonly used TTS engines and operating environments. This specification is intended to fill this critical gap.

We have now published a First Public Working Draft of [Specification for Spoken Presentation in HTML](https://www.w3.org/TR/spoken-html/) following several years of [gap analysis & use cases](https://www.w3.org/TR/pronunciation-gap-analysis-and-use-cases/), [user scenarios](https://www.w3.org/TR/pronunciation-user-scenarios/), and specification development.

## Background

This document is part of W3C work to provide normative specifications and best practice guidance so that text-to-speech (TTS) synthesis can properly pronounce HTML content. TTS has long been used by screen readers and other assistive technologies for people with disabilities. TTS is now also widely used in popular applications such as voice assistants. Yet today there is no way for content creators to markup HTML content so it is correctly and consistently spoken by all commonly used TTS engines and operating environments. This specification is intended to fill this critical gap.

This [First Public Working Draft specification](https://www.w3.org/TR/spoken-html/) describes two possible technical approaches for author-controlled pronunciation of HTML content, using Speech Synthesis Markup Language (SSML). It includes an analysis of each approach:
* multi-attribute approach — uses one or more element attributes with string values to convey each SSML function and property
* single-attribute approach — uses a single element attribute with a JavaScript object notation (JSON) string to convey all SSML functions and properties

Both approaches satisfy the requirements and provide consistent results. We seek feedback from authors and implementors on which approach would be most implementable across all applications of spoken presentation. Also:
* Are there additional approaches that are not described in this document?
* Are there aspects of these approaches that are incorrect or insufficiently defined?
* Have we overlooked some aspect in our analysis that should be addressed? 

This feedback will help determine which approach will become the final standard.
