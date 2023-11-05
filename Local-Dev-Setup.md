# Local dev setup WIP!

This project is served through [Github Pages](https://pages.github.com/).

## 1. Install RVM

Detailed instructions here: [RVM](https://rvm.io/).

## 2. Install Ruby 2.7.4

Github pages uses 2.7.4. Other dependencies will be installed later. Versions of all dependencies can be found here: [Github Pages Versions](https://pages.github.com/versions/). 

```
$ rvm install 2.7.4
```


## 3. Pull code from Github

Install git if not already installed. [git downloads](https://git-scm.com/downloads)

```
git clone git@github.com:igdatc/igdatc.github.io.git
```

## 4. Install project dependencies

```bash
$ gem install bundler
$ bundle install
```

## Run the project
```
$ jekyll serve
```

## 5. Troubleshooting Ruby install

If installation fails it might be a missing OpenSSL dependency.

```bash
$ rvm pkg install openssl
$ rvm remove 2.4
$ rvm install 2.4 --with-openssl-dir=$HOME/.rvm/usr
```


