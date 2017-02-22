_Welcome! This is a guide to help new developers set up their local development environment._

## Getting set up
### Installing ruby
Make sure you have the correct ruby version installed. We recommend using [rvm ](https://rvm.io/) to manage your ruby versions.

### Installing postgresql
Install postgresql. If you have hombrew installed, you should be able to run `brew install postgresql`. When you have installed it this way you can manually start and stop the postgresql server is using the following commands:
```
brew services start postgresql
brew services stop postgresql
```

### Installing gem dependencies
Install bundler by running `gem install bundler` from the project directory.

Install all required gems by running `bundle install`.


## Running tests
```
rspec spec
```


## Running a local instance
```
rails s
```