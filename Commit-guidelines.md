* **Before commiting, ensure the code is compilable**
  * It is useless to have a branch in a state with obvious bugs
  * Commit all relevant files together and not [one](https://github.com/GhentAnalysis/heavyNeutrino/commit/381960338241ed65343a8f16fb969390528e49a4) by [one](https://github.com/GhentAnalysis/heavyNeutrino/commit/892fb7f70105ff85df1174662a127534722ecd1d)

* **Do not commit very short-lived temporary tests**
  * It is not really useful to have [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/25524fd77e8ca351d09245c6755c873b95f13f91), followed by [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/5812af00f5bb3e0d5ddcb0515118ad42088ece6c) immediately followed by [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/43504a5c16f8bd96c8593881e5a008e5acea45db), followed by [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/9d2b1b0d6d8e5662f2bb8906d5800b5c06074476) and [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/0c6a73ed02287c53b794a05a5a8b1cde9e0dd2c7) and [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/a2f1cf216140dfacccd518d4fb86e02191a19795) in your git history
  * Never put [code in comments](https://github.com/GhentAnalysis/heavyNeutrino/commit/0a0f8f6f614f072f18351b9eb2349a58a6fe55c5) (both for deprecated code and temporary test code), the old code is anyway somewhere in the git history and the commented code could confuse people and yourself in the future
  * Please always use 4-space indentation as this is used in most of the framework. (Yes, also you Tom :) )

* **Write a useful commit message**
  * Make sure the message shows why you are doing this commit
  * Be specific enough, unless it is for something really trivial like a typo or additional comment
  * Bad examples: [dd](https://github.com/GhentAnalysis/heavyNeutrino/commit/41cb0dfa57bdf844475bdde077b867f358d3fafb), [bugs](https://github.com/GhentAnalysis/heavyNeutrino/commit/6142d0ed11c457f462d86807e5f4a2d727567ebe), [Update multilep.cc](https://github.com/GhentAnalysis/heavyNeutrino/commit/5efb33f401f1c2dd6eae7e60a779fce6a91a0ae3), [p](https://github.com/GhentAnalysis/heavyNeutrino/commit/d3287fe2e778c7ef61bbe27fde1374a93639379d) and [many](https://github.com/GhentAnalysis/heavyNeutrino/commit/0a0f8f6f614f072f18351b9eb2349a58a6fe55c5) [more](https://github.com/GhentAnalysis/heavyNeutrino/commit/b02386da682a5e3e1986981f34b135583786d631)
  * Good examples: [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/3bb8b5f1334123f8e0121ea23dfb964ad023c3f6), [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/0d9fef05e368abb43f02693fd28c1a0535244ecd) or [this](https://github.com/GhentAnalysis/heavyNeutrino/commit/7f91ed24c6ca4f5c57e3c7ad11ce785473a9dd66)
  * Consider using multi-line messages to add more specifications
  * Consider add the hash of an earlier commit, if it is useful to refer to it (i.e. when you fix a big introduced in that earlier commit, forgot to commit a file in an earlier commit, or re-implement/cherry-pick the same feature in another branch): [example](https://github.com/GhentAnalysis/heavyNeutrino/commit/e67e4708c65aedacc53776f0eda45231a5a5c2d4)
  * Consider adding a link to an outside pull request (e.g. CMSSW) when useful: [example](https://github.com/GhentAnalysis/heavyNeutrino/commit/b8f06f2a37a30c9f69dd076c907f7f9f28a95df9) 
  * Check some further tips and tricks on the world wide web, like [here](https://chris.beams.io/posts/git-commit/)

* **If you are unsure about the impact of your commit, run the tests**
  * It adds an additional commit with a log file in which you can see which test samples failed, and which branches were added/changed/removed
  * If the test shows that you caused unwanted changes, a segfault, or a CMSSW run-time error: fix it asap, and repeat the commit/runTests procedure before pushing
  * Code for running the tests:
    ```
    cd heavyNeutrino/multilep/test/testing
    ./runTests.py
    ```
* **When writing out arrays of variable size ALWAYS initialize the array-size to 0 in-class**
  * In cases where the array-size does not get set (say some information is not available for given sample), the unitialized array size might be very large, or might just be 0. This will cause seemingly-random and EXTREMELY HARD to debug errors.