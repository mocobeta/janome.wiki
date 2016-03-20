## General documentation: 

http://mocobeta.github.io/janome/en/ (English)

http://mocobeta.github.io/janome/ (Japanese)

## For contributors: 

Steps to contribute

1. Fork janome repository and checkout that.

2. Build & validate the built-in dictionary

  Download mecab-ipadic from here, and extract to janome/ipadic directory.
  http://sourceforge.net/projects/mecab/files/mecab-ipadic/2.7.0-20070801/

  ```
  $ cd janome/ipadic
  $ tar xzf mecab-ipadic-2.7.0-20070801.tar.gz
  $ ./build.sh mecab-ipadic-2.7.0-20070801
  $ ./validate.sh mecab-ipadic-2.7.0-20070801
  $ cd ..  // change directory to janome root
  $ unzip ipadic/sysdic.zip  // extract the built-in dictionary to janome root
  ```

3. Fix codes & run tests

  ```
  $ python -m unittest discover tests/
  ```

4. If all tests are OK, make a pull request.

If you have any questions, please contact to [@moco_beta](https://twitter.com/moco_beta) . Thanks!