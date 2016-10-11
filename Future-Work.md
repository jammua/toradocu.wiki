This page reports the future directions to improve Toradocu.

### New Features
* Exploit information in @return tags to extract postconditions.
  Question: how often are there predicates expressed in @return tags?
* Exploit information in @param to extract preconditions.
* Exploit information in Javadoc text blocks (above the @param, @return, and @throws clauses), for all purposes.

### New Applications
* Can automatic test case generators benefit from the knowledge that Toradocu extracts to guide their input generation? To evaluate this, integrate Toradocu with Randoop.

### Generalizability
* Extend the experimental evaluation by applying Toradocu to more (and different) classes. What are the more problematic  
  components of Toradocu? Why translations fail? Because of the subject matching, the predicate matching, or other?
* Consider doing a user study with people evaluating the output of
  Toradocu.  If we do this, we would want to state clear research questions
  that can only be answered via a user study.

### Handling more predicates
Currently the identified predicates are translated into Java code by string matching and heuristics.
We should examine predicates that are not correctly handled by Toradocu,
and then extend Toradocu to handle them.
When improving Toradocu, eliminating incorrect output (increasing precision) may be more important to users than adding more output (increasing recall).
* Add patterns that match the unhandled predicates.
* Generalize the string matching.
  Possible directions are the use of patterns instead of exact matching and NER.
  Also, consider the use of stemming and lemmatization.
  Also, consider to use different weights for different Java code elements.
  For example, this could help in case a subject matches different Java code elements.
* Push the generalization even further: is it possible to use machine learning/AI techniques to translate predicates
  into Java code? Since we have code with documentation and tests with assertions, we could try "to learn" from it.
* Better handling of partially translated conditions.
  A Safe choice would be ignore the condition altogether. Another option is
  to keep the translated part if it is a sub-condition of a disjunction.

### Candidate code elements for matching
* Currently, Toradocu considers as candidates only instance methods that can be called with no arguments other than the receiver:  `receiver.nullaryMethod()`.
  Toradocu could also consider static methods that can be called with one argument:  `staticMethod(receiver)`.
* Toradodu should not permit impure methods to be called in oracles.

### Better subject and predicate matching
* Jointly match the subject and predicate.
  The selection of the predicate depends on the subject.
  Currently, the subject is greedily chosen, and then the predicate is greedily chosen.
  Instead, Toradocu could consider all possible subject + predicate pairs, and
  choose the one with minimum overall edit distance.  (The search can be made
  efficient by using the A* heuristic to ignore subjects whose edit distance
  is worse than some known subject + predicate pair's edit distance.)
* Match against Javadoc in addition to variable names.
  Currently, Toradocu matches the English subject or predicate (extracted from Javadoc) against identifier names, using Levenshtein distance.  Toradocu could also match the subject or predicate against the Javadoc for candidate identifiers.  This could enable more sophisticated NLP matching.
* Currently, Toradocu ignores all the tags embedded in Javadoc comments. Those tags can sometimes contain useful information that can be exploited in the translation phase. For example, if a word in in a tag {@code} we can assume that it has to match a code element with the same name.

### Oracles
* Currently Toradocu modifies test cases' bytecode. This is not optimal because developers cannot read test cases with the assertions added by Toradocu. What we would like to have is source code. Ways to get this: integration with a test case generator to directly output the test case with the assertions; source to source transformation.
* Source code output also leads to a better test case classification (pass/fail). For example, currently Toradocu does not make a test case fail if a documented exception is thrown when it should not. Test case should fail because of the exception but it is not guaranteed by Toradocu.
* Integrate Toradocu with a test case generator such as Randoop and
  experimentally determine how much better the combined system is.

### Implementation
* Currently a `DocumentedMethod` can be created with inconsistent parameters (e.g., with two parameters with the same index). Also a `DocumentedMethod` can have an empty String as return type even if the `DocumentedMethod` does not represent a constructor. We should add checks (and assertions?) to ensure that a `DocumentedMethod` is built in a correct way.
