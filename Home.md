## General documentation: 

http://mocobeta.github.io/janome/en/ (English)

http://mocobeta.github.io/janome/ (Japanese)

## For contributors: 

Steps to contribute

1. Checkout janome repository

  ```
  $ git clone https://github.com/mocobeta/janome.git
  ```

2. Build the built-in dictionary

  Download mecab-ipadic from here, and extract to janome/ipadic directory.
  http://sourceforge.net/projects/mecab/files/mecab-ipadic/2.7.0-20070801/

  ```
  $ cd janome/ipadic
  $ tar xzf mecab-ipadic-2.7.0-20070801.tar.gz
  $ ./build.sh mecab-ipadic-2.7.0-20070801
  $ ls sysdic.zip 
  ```

3. Run tests

  ```
  $ cd ..  // change directory to janome root
  $ unzip ipadic/sysdic.zip  // extract the built-in dictionary
  $ python -m unittest discover tests/
  ```

4. If all tests are OK, make a pull request. Thanks!

If you have any questions, please contact to [@moco_beta](https://twitter.com/moco_beta) . 