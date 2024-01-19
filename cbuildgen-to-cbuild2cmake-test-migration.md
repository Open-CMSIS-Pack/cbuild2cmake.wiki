# Objective:

This documentation aims to portray precisely the cbuildgen-specific tests, providing a roadmap for their seamless translation or migration into Golang integration tests designed for cbuild2cmake to avoid any regressions.

# Observations:

Upon analyzing the test cases, a central observation emerges:

* The majority of tests focus on verifying the successful generation of CMakeLists.txt and validating its content using reference comparison.
* The distinctions between various test cases stem from the utilization of diverse input projects, each configured with distinct configurations, resulting in the generation of diverse nodes within the CMakeLists.txt file.
* Presently, the reference comparison excludes lines containing paths (i.e., "/") and comments.

### Notes:

* No preliminary setup or pre-configuration is required exclusively for running tests related to cbuildgen.
* Some of the sample projects utilize [local packs](https://github.com/Open-CMSIS-Pack/devtools/tree/main/test/packs)
* CMSIS_PACK_ROOT & CMSIS_COMPILER_ROOT env variables are utilized by cbuildgen (if not set, default is used)
* Installation setup is only required when we want to validate if the generated CMakelists.txt file is buildable.

# Test Analysis

| Test Objective | Scenario | Expectations | comments | Migration to cbuild2cmake |
| :------------- | :------- | :----------- | :------- | :----------- |
| CMakelists.txt Generation/validation | AccessSequence | • Successful operation <br> • Correct generation of the CMakeLists.txt file<br> • AccSeq is resolved | Acc Seq like $BPack, $DPack, $BName, $DName etc needed to be implemented in csolution | $packroot Access Sequence should be impelemted in  cbuild2cmake and respective integration test is needed |
||AccessSequence Project with missing BoardName|• Successful operation <br> • Correct generation of the CMakeLists.txt file<br> • AccSeq is resolved | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||AccessSequence Project with unknown BoardName|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||--update (Fixed versions)|• Successful operation <br> • Correct generation of the CMakeLists.txt file | | NA |
||Branch protection|• Successful operation <br> • Correct generation of the CMakeLists.txt file with branch protection | | Integration test|
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
||Invalid AccessSequence|• Error <br> • No CMakeLists.txt file generation <br> | | NA |
| Others | [10-2020-q4-major](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) |