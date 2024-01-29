```
Author: WHJang-0421
Branch: homework_5
Commit: cb25d9bc3753580375bc67faf2f86251c51d7ea9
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
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/build
Test project /tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/build
      Start  1: stb_image_data_view_test.create_empty_view
      Start  2: stb_image_data_view_test.copy_move_semantics
 1/13 Test  #1: stb_image_data_view_test.create_empty_view .......................   Passed    0.00 sec
      Start  3: DrawerValidationTest.InitializeWithFixedSize
 2/13 Test  #2: stb_image_data_view_test.copy_move_semantics .....................   Passed    0.00 sec
      Start  4: DrawerValidationTest.SetFromImage
 3/13 Test  #3: DrawerValidationTest.InitializeWithFixedSize .....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.InitializeWithFixedSize
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.InitializeWithFixedSize
/tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/validation_tests/drawer_test.cpp:16: Failure
Expected equality of these values:
  drawer.size().cols
    Which is: 42
  84

/tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/validation_tests/drawer_test.cpp:18: Failure
Expected equality of these values:
  drawer.cols()
    Which is: 42
  84

[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize

 1 FAILED TEST

      Start  5: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 4/13 Test  #4: DrawerValidationTest.SetFromImage ................................   Passed    0.00 sec
      Start  6: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
 5/13 Test  #5: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start  7: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
 6/13 Test  #6: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start  8: ImageTest.AtMethodSetsAndReturnsCorrectColor
 7/13 Test  #7: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start  9: ImageTest.CanBeConstructedByCopyingAnExistingImage
 8/13 Test  #8: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start 10: ImageTest.CanBeConstructedByMovingAnExistingImage
 9/13 Test  #9: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start 11: StbImageDataViewValidationTest.Initialization
10/13 Test #10: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 12: StbImageDataViewValidationTest.MoveConstructor
11/13 Test #11: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 13: StbImageDataViewValidationTest.MoveAssignmentOperator
12/13 Test #12: StbImageDataViewValidationTest.MoveConstructor ...................   Passed    0.00 sec
13/13 Test #13: StbImageDataViewValidationTest.MoveAssignmentOperator ............   Passed    0.00 sec

92% tests passed, 1 tests failed out of 13

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  3 - DrawerValidationTest.InitializeWithFixedSize (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
