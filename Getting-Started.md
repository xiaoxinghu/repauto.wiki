## Prepare the environment

### Ruby on Rails

This is a rails app, so naturally you will need a working ruby on rails environment.

### Gulp

Repauto uses [gulp](http://gulpjs.com/) to manage assets instead of rails assets pipline. So you will need node.js and gulp.
Saving you the time to Google around on Mac:

```bash
brew install node
npm install -g gulp
```

### MongoDB

[MongoDB][mongodb] is the database used by Repauto. You need to set it up before proceed. Follow the [well documented instructions][mongodb_inst].

## Setup Repauto

Install all dependencies.

```bash
bundle install
npm install
```

Build the assets

```bash
gulp build
```

Running the server

```bash
rails server
```

## Import Data

Read [Sync Data](Sync-Data) for details. Assuming you have got everything configured properly, run:

```bash
rake data:sync
```

[mongodb]: https://www.mongodb.org/
[mongodb_inst]: https://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/
