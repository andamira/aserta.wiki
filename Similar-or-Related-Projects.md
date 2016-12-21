- [ShUnit](http://shunit.sourceforge.net/)

  ShUnit is a testing framework of the xUnit family for Bourne derived shells. It is quite feature-rich but requires a whole lot of boilerplate to write a basic test suite.

- [shUnit2](http://code.google.com/p/shunit2/)

  shUnit2 is a modern xUnit-style testing framework. It comes with a bunch of magic to remove unneccessary verbosity. It requires extra care when crafting test cases with many subprocess invocations as you have to fall back to shell features to fetch results.

- [tap-functions](https://github.com/cxreg/smartcd/blob/master/t/tap-functions)

  A Test Anything Protocol ([TAP](http://testanything.org/)) producer with an inherently natural-language- style API.

- [bats](https://github.com/sstephenson/bats)

  Another TAP producer with syntactic sugar. It depends on errexit environments (set -e) to run its tests such that "each line is an assertion of truth."

- [stub.sh](https://github.com/jimeh/stub.sh)

  Helpers to fake binaries and bash builtins. It supports mocking features such as expecting a certain number of invocations and plays well with assert.sh.
