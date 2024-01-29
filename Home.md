```
Author: WHJang-0421
Branch: homework_5
Commit: 73a9c4f1a9eaa34387b8a7378350d0b0180f2e8d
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
      Start  2: stb_image_data_view_test.copy_move_semantics
      Start  1: stb_image_data_view_test.create_empty_view
 1/13 Test  #2: stb_image_data_view_test.copy_move_semantics .....................   Passed    0.00 sec
      Start  3: DrawerValidationTest.InitializeWithFixedSize
 2/13 Test  #1: stb_image_data_view_test.create_empty_view .......................   Passed    0.00 sec
      Start  4: DrawerValidationTest.SetFromImage
 3/13 Test  #3: DrawerValidationTest.InitializeWithFixedSize .....................   Passed    0.00 sec
      Start  5: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 4/13 Test  #4: DrawerValidationTest.SetFromImage ................................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.SetFromImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.SetFromImage
/tmp/homework_checker/pixelator_0805ff320452f152ced2e834f4b6ee6f/validation_tests/drawer_test.cpp:27: Failure
Expected equality of these values:
  drawer.ToString()
    Which is: "\x1B[39m\x1B[40m  \x1B[39m\x1B[49m"
  std::string{"\x1B[39m\x1B[40m \x1B[39m\x1B[49m"}
    Which is: "\x1B[39m\x1B[40m \x1B[39m\x1B[49m"

[  FAILED  ] DrawerValidationTest.SetFromImage (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.SetFromImage

 1 FAILED TEST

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
	  4 - DrawerValidationTest.SetFromImage (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
