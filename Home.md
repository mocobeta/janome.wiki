## General documentation: 

http://mocobeta.github.io/janome/en/ (English)

http://mocobeta.github.io/janome/ (Japanese)

## For contributors: 

Steps to contribute

1. Fork janome repository and checkout it.

2. (Optional) Build & validate the built-in dictionary

  If you do not modify dictionary building scripts, you can skip this step and just use `sysdic.zip` which is included in the repository.

  Download mecab-ipadic from here, and extract to janome/ipadic directory.
  http://sourceforge.net/projects/mecab/files/mecab-ipadic/2.7.0-20070801/

  ```
  $ cd janome/ipadic
  $ tar xzf mecab-ipadic-2.7.0-20070801.tar.gz
  $ ./build.sh mecab-ipadic-2.7.0-20070801
  $ rm -rf ../sysdic; unzip sysdic.zip -d ..    // extract the built-in dictionary to janome root
  $ ./validate.sh mecab-ipadic-2.7.0-20070801
  ```

3. Fix codes & run tests

  ```
  $ cd janome  // change directory to janome root
  $ python -m unittest discover tests/
  ```

4. Confirm that the branch passes all tests and create a pull request.

If you have any questions, please post comments to Gitter room (below). Thanks!

Japanese room: https://gitter.im/janome-python/ja

English room: https://gitter.im/janome-python/en