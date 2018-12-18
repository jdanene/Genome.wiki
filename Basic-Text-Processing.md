# Segmenting/tokenizing words in running text
### How to group words
Either separate by lemma or by word form depending on goal????
Also need to take into account that words like `San Francisco` can be broken into two words or one word. 
> For scientific news articles w/ a bunch of defined nouns probably need to take this into account. 
## Setting standards for dealing w/ punctuation
* Grouping: Turn isn't -> is not. If need to do some negation task
* Grouping: Turn I'm -> I am. For some sentiment task
* Collapsing the period: m.p.h PhD. => ???
* `San Francisco` => 1 or 2 tokens? 
* Lowercase => lower-case, lowercase, lower case ? 
 
###
# Normalizing word formats
Once segmentation occurs we normalize. 
Normalization can mean that indexed text & query text have same for such as U.S.A and USA, so implicitly note the equiv class of terms. There is also a thing called **Case folding**:
 - Reduce case of words to lower except for upper-case words in middle of section. 
     - General Motors
     - FED vs fed
     - SAIL vs sail
         - Group sequences of consecutive upper case letter in same sentence categorize into one word; General Motors.   
> For sentiment analysis, machine translation(english => spanish), info extraction, case is pretty informative. 

A technique called **lemmatization** that reduces inflections or variants of words to the base form
* am, are, is -> be
* car, cars, car's, cars' -> car
Looking at parts of words in general is called **morphology**
* **[Def^n]** **Morphemes**: Smallest meaningful units that make up words. Two distinguishable types
    1. **[Def^n]** **stems**: core meaning-bearing unit of a word
    2. **[Def^n]** **affix**: bits and pieces that adhere to stems, usually just the inflection added to give word a bit more meaning. 
_porter Stemming_...
# Segmenting sentences in running text. 

### Definitions
_i do uh main- mainly business data processing_
* **[Def^n]** **Fragments**: main of the word mainly is a fragment
* **[Def^n]** **Filled Pause**: Words like "uh" or "like" 
    * Count these if have speech recognition, or correcting things. 
* **[Def^n]** **Lemma**: same stem, part of speech, rough word sense. 
    * `cat` and `cats` same lemma
* **[Def^n]** **Wordform**: stem + inflection
    * `cat` and `cats` different wordform