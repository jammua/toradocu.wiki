## Building Toradocu
To compile Toradocu, run the command: `./gradlew shadowJar`
This will create the file `build/libs/toradocu-1.0-all.jar`.
Notice that building Toradocu requires Java JDK 1.8+.


## Faster build times
It takes a long time to compile Toradocu with the command `./gradlew
shadowJar`, largely because of the time to create the massive final
.jar file. It is much faster to run `./gradlew jar` to create file
`build/libs/toradocu-1.0.jar`.

Then, you need to slightly change the way that you run Toradocu:

```java -cp toradocu-1.0.jar:toradocu-1.0-all.jar org.toradocu.Toradocu ARGS```


## Precision/Recall test suite

Toradocu includes test suites to compute its precision and recall on several
classes from different Java libraries. In particular there are test suites
that measure Toradocu precision/recall in 5 libraries:
* `src/test/java/org/toradocu/PrecisionRecallCommonsCollections4.java`
* `src/test/java/org/toradocu/PrecisionRecallCommonsMath3.java`
* `src/test/java/org/toradocu/PrecisionRecallGuava19.java`
* `src/test/java/org/toradocu/PrecisionRecallJGraphT.java`
* `src/test/java/org/toradocu/PrecisionRecallPOI.java`

To compute precision/recall, Toradocu results are compared with the expected
output. The expected output is specified in a JSON file, one for each target
class whose comments are analyzed with Toradocu. The name of an expected output
file has a specific format: `<qualified_class_name>_expected.json`. Note that the
qualified class name is the same value you use for the option `--target-class`.

To know how to structure an expected output file, you can look at the expected
output files contained in the directory `src/test/resources/`.

To run all the precision/recall tests and print precision and recall values to
standard output, use the command:
```./gradlew test --tests PrecisionRecallTestSuite```
To run one precision/recall test:
```./gradlew test --tests org.toradocu.<test suite name>```
For example, ```./gradlew test --tests org.toradocu.PrecisionRecallGuava19```.
The precision/recall test suites are also run during `./gradlew build`.

In the newly created class, create a method for each target class. In the method
add the following line of code to execute Toradocu on the target class:
`TestCaseStats stats = test(<qualified_class_name)`. A TestCaseStats object
contains the results (e.g., precision, recall, ...) of the execution of Toradocu
on a given class. You probably want to add assertions on the precision/recall
values obtained.  The existing test suites have examples of
assertions on the precision/recall values.
