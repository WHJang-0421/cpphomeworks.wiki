```
Author: WHJang-0421
Branch: homework_4
Commit: cc4208bd8ff90e3baa8ad9338bcad51321cc16ff
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_cffcb5df00a2c75d68ec6c89fb5a36ac/build
Test project /tmp/homework_checker/no_strings_attached_cffcb5df00a2c75d68ec6c89fb5a36ac/build
      Start  2: TestTopic.checkEmptySplit
      Start  1: TestTopic.checkNumberOfChunks
 1/12 Test  #2: TestTopic.checkEmptySplit ....................   Passed    0.00 sec
      Start  4: TestTopic2.checkTrimDirection
 2/12 Test  #1: TestTopic.checkNumberOfChunks ................   Passed    0.00 sec
      Start  3: TestTopic.checkDelimiter
 3/12 Test  #4: TestTopic2.checkTrimDirection ................   Passed    0.00 sec
      Start  5: TestTopic2.checkTrimDelimiter
 4/12 Test  #3: TestTopic.checkDelimiter .....................   Passed    0.00 sec
      Start  6: SplitValidationTest.SplitDelimeterNotFound
 5/12 Test  #5: TestTopic2.checkTrimDelimiter ................   Passed    0.00 sec
      Start  7: SplitValidationTest.SplitTwoWordsOnString
 6/12 Test  #6: SplitValidationTest.SplitDelimeterNotFound ...***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_cffcb5df00a2c75d68ec6c89fb5a36ac/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = SplitValidationTest.SplitDelimeterNotFound
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from SplitValidationTest
[ RUN      ] SplitValidationTest.SplitDelimeterNotFound
/tmp/homework_checker/no_strings_attached_cffcb5df00a2c75d68ec6c89fb5a36ac/validation_tests/test_string_split.cpp:11: Failure
Value of: split_on_empty.empty()
  Actual: true
Expected: false
Failed to split: ''

[  FAILED  ] SplitValidationTest.SplitDelimeterNotFound (0 ms)
[----------] 1 test from SplitValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] SplitValidationTest.SplitDelimeterNotFound

 1 FAILED TEST

      Start  8: SplitValidationTest.SplitMoreWords
 7/12 Test  #7: SplitValidationTest.SplitTwoWordsOnString ....   Passed    0.00 sec
      Start  9: SplitValidationTest.RepeatedString
 8/12 Test  #8: SplitValidationTest.SplitMoreWords ...........   Passed    0.00 sec
      Start 10: TrimValidationTest.TrimEmpty
 9/12 Test  #9: SplitValidationTest.RepeatedString ...........   Passed    0.00 sec
      Start 11: TrimValidationTest.TrimTrivial
10/12 Test #10: TrimValidationTest.TrimEmpty .................   Passed    0.00 sec
      Start 12: TrimValidationTest.TrimCorrect
11/12 Test #11: TrimValidationTest.TrimTrivial ...............   Passed    0.00 sec
12/12 Test #12: TrimValidationTest.TrimCorrect ...............   Passed    0.00 sec

92% tests passed, 1 tests failed out of 12

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  6 - SplitValidationTest.SplitDelimeterNotFound (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
