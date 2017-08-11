# Why
To create a standard across modules of gitFlow for the project to ensure continuous integration of the product.

# How
* The main repository will be the [18F/fs-intake-module](https://github.com/18f/fs-intake-module).

* The main deployment branch will be `18f/master`.

* Vendor's will each maintain their own fork of this repository.

* Any submitted code will be merged into `18F/dev`.

* Vendor code will not be considered accepted or **Done** unless successfully upstream changes are successfully merged, all tests must pass on the [18F's Circle CI](https://circleci.com/gh/18F/fs-intake-module), and received acceptance from the Government team upon demo.
